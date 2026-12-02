# Why the v5 patch changes what it changes

This document explains, in detail, **why** each change in the v5 patch
(`custom-proton/lina-fix-v5-proton.mypatch`) is needed and **how** it fixes the
bug reproduced by `../../lina-test/bug59333.c`.

It is documentation only. It does **not** modify `_pristine_v5` (which is the
unpatched "before" state of `dlls/ntdll/unix/signal_x86_64.c`) and it does not
touch any `_pristine_*` or `_target` directory.

Target of the patch: Valve `wine` commit
`7e906e4f746c7516b7b359415c93847953f3e3b4` (which built to **Wine version 11.0**
in this project). The pristine source it is applied against lives in
`_pristine_v5/`.

---

## TL;DR

Wine suspends a thread by delivering **`SIGUSR1`** to it and having a handler in
the same thread stop the thread and hand its CPU context to the caller
(`SuspendThread`/`GetThreadContext`/the Mono GC). The handler decides whether the
thread was interrupted **inside a syscall** or **in user code** by looking at
`RSP`. There is a narrow window in the *return* path of every syscall where
`RSP` has already been switched back to the user stack but the CPU registers have
**not** been fully restored yet. In that window the `RSP` test gives the wrong
answer: the handler treats the thread as if it were running normal user code and
captures a *half-restored* context. That context is written back with an invalid
`RSP`, and the thread resumes onto a garbage stack.

`bug59333.c` drives this window hard: 20 threads spin, then get suspended and
context-read 200 000 times in a tight loop, asserting that `Rsp` is always inside
the thread's stack limits. It fails on the pristine code and passes once the
patch is applied.

The patch fixes the bug three ways, all of which are required:

1. **Detect the interrupt by instruction pointer (RIP), not stack pointer (RSP).**
   The dispatcher's *entry* and *return* code regions are now marked with global
   symbol boundaries, and the handler checks whether `RIP` falls inside them. This
   is unambiguous — unlike the `RSP` test, which has the window described above.
2. **Make the syscall return path interruptible and restartable.** The return
   value is saved into a dedicated `frame->retval` slot, the return address is
   saved into `frame->r10`, and the return code is laid out so that if it is
   interrupted mid-way it can be rewound and re-run correctly.
3. **Defer a `SIGUSR1` that arrives while the thread is busy building or restoring
   a context.** `NtGetContextThread`/`NtSetContextThread` (and the dispatcher)
   bump a `sigusr1_blocked` counter; a `SIGUSR1` that arrives while the counter is
   non-zero is deferred and replayed when the critical section ends.

Together these guarantee that a thread is never resumed with a context that was
captured half-way through a syscall.

---

## 1. Background: how Wine delivers a syscall and suspends a thread

### 1.1 The syscall dispatcher

On x86_64 Wine, a `syscall` instruction does not jump straight to the syscall
handler. It lands on `__wine_syscall_dispatcher`, which is written in assembly in
`signal_x86_64.c`. Roughly:

```
__wine_syscall_dispatcher:                       /* entry, signal_x86_64.c ~3348 */
    movq %gs:0x378,%rcx        /* rcx = thread_data->syscall_frame (frame) */
    popq 0x70(%rcx)            /* frame->rip = return address (0x70) */
    ... save rbx,rsi,rdi,r12,r13,r14,r15,rsp,rbp into frame ...
    movq %rcx,%rsp             /* SWITCH TO KERNEL STACK */
    syscall                    /* actually enter the kernel */
    leaq 0x70(%rcx),%rsp       /* switch RSP back: now RSP > frame -> "not inside syscall" */
    leaq -0x98(%rbp),%rcx
    ... restore registers, iretq ...
    __wine_syscall_dispatcher_return:              /* ~3492 */
        leaq 0x70(%rcx),%rsp
        ... restore xmm/xsave, rax, iretq ...
```

The `frame` is a `struct syscall_frame` (0x300 bytes) that lives at the **top of
the thread's kernel stack**. Its relevant layout (from the pristine struct,
`signal_x86_64.c ~473`):

| offset | field | meaning |
|-------|-------|---------|
| `0x00` | `rax` | syscall return value / integer regs |
| `0x40` | `rsp` | saved RSP |
| `0x70` | `rip` | saved return address (where the app resumes) |
| `0xa0` | `prev_frame` | previous frame pointer |
| `0xa8` | `syscall_cfa` | canonical RSP at kernel-stack entry |
| `0xb0` | `rbp` | saved RBP (used by the return path) |
| `0xb8` | `align[2]` *(pristine)* → **`retval`** *(patch)* | padding → new save slot |
| `0xc0` | `xsave` | AVX/XSAVE area |

When the thread runs the syscall handler, its stack pointer is **on the kernel
stack** (between `kernel_stack` and the `frame`). When it runs the app, the stack
pointer is **on the user stack**, which is at higher addresses than the `frame`.

### 1.2 `is_inside_syscall`

The single function the whole suspend mechanism hinges on is in
`dlls/ntdll/unix/unix_private.h:469`:

```c
static inline BOOL is_inside_syscall( ULONG_PTR sp )
{
    return ((char *)sp >= (char *)ntdll_get_thread_data()->kernel_stack &&
            (char *)sp <= (char *)get_syscall_frame());
}
```

`is_inside_syscall(sp)` is true **iff `sp` is inside the kernel-stack region
[`kernel_stack`, `syscall_frame`]**. In other words: while the thread is physically
executing on its kernel stack (between `movq %rcx,%rsp` and the
`leaq 0x70(%rcx),%rsp` that switches back), it is "inside a syscall". Once `RSP`
is switched back to the user stack, `RSP > syscall_frame`, so the test flips to
false.

### 1.3 The `SIGUSR1` suspend path

`SuspendThread(hThread)` works like this:

1. The caller (via the server) delivers `SIGUSR1` to the target thread.
2. The target thread's `usr1_handler` (signal_x86_64.c ~2927) runs.
3. Depending on where the signal landed, it either uses the saved `frame`
   (inside-syscall case) or the signal's saved registers (user-mode case), then:
   - `wait_suspend()` blocks until the caller is done reading the context, and
   - `restore_context()` / `NtSetContextThread()` writes the context back so the
     thread can continue.

The pristine `usr1_handler` makes exactly **one** decision — the `is_inside_syscall`
test on `RSP` — and branches into one of two code paths. See below for why that
branching is the source of the bug.

---

## 2. The bug (Wine bug 59333): the RSP test is unreliable

### 2.1 The window

Look again at the return path:

```
    leaq 0x70(%rcx),%rsp      /* <-- RSP is now on the USER stack */
    leaq -0x98(%rbp),%rcx
    ... restore xmm/xsave, then rax, then iretq ...
```

Between the `leaq 0x70(%rcx),%rsp` and the final `iretq`, the thread is **not**
back in the app yet — it is still executing dispatcher return code, restoring
registers one by one. But `RSP` has *already* been switched to the user stack, so
`is_inside_syscall(RSP)` now returns **false**.

So there is a window in which:

- `RSP` says "I'm in the app" (`is_inside_syscall` = false), but
- the actual instruction pointer (`RIP`) says "I'm in the syscall return code", and
- the registers are *half-restored* (e.g. `rax`/the syscall return value and the
  `xmm` registers have not been restored yet).

If `SIGUSR1` fires during that window, the pristine handler takes the **user-mode
branch**:

```c
} else {
    struct xcontext context;
    save_context( &context, ucontext );   // capture whatever is in the sigcontext
    ...
    wait_suspend( &context.c );
    restore_context( &context, ucontext ); // write the half-restored context back
}
```

`save_context` reads the signal's `sigcontext`, which captured the thread in the
middle of the return path. The resulting context has an **`RSP` that does not lie
within the thread's stack**, and/or a torn set of registers. When that context is
written back, the thread resumes onto a garbage stack.

### 2.2 The symmetric window at entry

The same problem exists at the *start* of a syscall, before
`movq %rcx,%rsp` runs: `RSP` is still on the user stack (so `is_inside_syscall` is
false) but the thread is about to switch to the kernel stack and the dispatcher
prolog has already started saving registers. A `SIGUSR1` there is handled the same
wrong way.

### 2.3 The symptom: invalid `RSP`

The observable, testable symptom is precisely what `bug59333.c` checks:

```c
assert(t[i].ctx.Rsp > t[i].stack_lo && t[i].ctx.Rsp <= t[i].stack_hi);
```

After a corrupt suspend/resume cycle, `Rsp` is outside `[stack_lo, stack_hi]` and
the assertion fires. (The test also guards with `if (ctx.Rip > 0x6fffffffffff)` so
it only inspects the app-mode RIP, matching the scenario.)

### 2.4 Downstream: the Mono / Unity GC memory leak

The README for this project attributes the practical impact to an **"extreme
memory leak in some versions of Mono's garbage collector"** used by some Unity
builds (e.g. Warudo).

The causal chain: Mono's GC stops the world by calling `SuspendThread` /
`GetThreadContext` on every managed thread. That path runs through exactly the
code above. If a thread's context is captured half-way through a syscall, the
thread is left with an inconsistent stack / instruction pointer. Under the stress
of a live GC — where the GC then relies on those threads resuming cleanly and on
the ability to suspend/resume them repeatedly — a thread that was handed a bad
context either:

- resumes into a corrupted stack and aborts the GC, or
- is left in a state where the GC's stop-the-world bookkeeping no longer matches
  reality.

Repeated over many GC passes this surfaces as the leak. The patch does not touch
Mono or Unity; it fixes the underlying **invalid-`RSP`-on-resume race** in Wine's
own thread-suspend path, which is what makes the GC's suspend/resume reliable.
(The README frames the leak as the user-visible motivation; the code-level fix is
the suspend/resume race, which is what `bug59333.c` reproduces directly.)

---

## 3. The reproduction: `bug59333.c` / `../../lina-test/`

```c
#define THREADS 20
#define STACK_SIZE 0x400000
#define LOOPS 200000
```

- Spawns **20** threads, each with a large (4 MiB) stack, each recording its own
  stack limits via `GetCurrentThreadStackLimits`.
- Each thread spins in `Sleep(0)`, so it is frequently interrupted by many
  different signals — maximizing the chance that a `SIGUSR1` lands inside the
  dispatcher return/entry window.
- The main loop suspends **all 20** threads and reads their context **200 000**
  times. Whenever it observes a thread in app-mode (`Rip > 0x6fffffffffff`), it
  asserts that `Rsp` is within that thread's stack limits.

This is a *fuzzer* for the race: it cannot force the window, but doing 20 × 200 000
suspend/resume cycles makes hitting the window essentially inevitable if the code
is still racy. It passes once the patch is applied and fails on the pristine
source.

---

## 4. The v5 fix, change by change

The patch touches `dlls/ntdll/unix/signal_x86_64.c` (plus a tests harness). The
changes group into five logical pieces.

### 4.1 A slot for the syscall return value: `frame->retval` (offset `0xb8`)

**Pristine:**

```c
0x0a8   /* 0xa8 */ syscall_cfa
0x0b0   /* 0xb0 */ rbp
0x0b8   /* 0xb8 */ align[2]      /* 8 bytes of unused padding */
0x0c0   /* 0xc0 */ xsave
```

**Patch:**

```c
0x0b0   /* 0xb0 */ rbp
0x0b8   /* 0xb8 */ ULONG64 retval  /* reuses the old padding slot */
```

The patch frees the 8 bytes of padding at `0xb8` and turns it into a real field,
`retval`, with a `C_ASSERT` that the struct is still exactly `0x300` bytes.

**Why it is needed:** when the syscall *return* path is interrupted by `SIGUSR1`
and then rewound/restarted (see §4.6), the syscall's return value (in `rax`) must
survive the interruption. `frame->retval` gives the dispatcher a safe place to
stash it, so the restart can restore the correct value instead of returning
garbage. It is the companion to the return-path changes in §4.6 — without it there
is nowhere to save the value.

### 4.2 Two flags on the thread: `sigusr1_blocked` / `sigusr1_pending` (offsets `0x340`/`0x341`)

**Pristine** (`struct amd64_thread_data`):

```c
0x330 instrumentation_callback
0x338 fs
0x33c mxcsr
```

**Patch:**

```c
0x33c mxcsr
0x340 volatile char sigusr1_blocked;  /* new */
0x341 volatile char sigusr1_pending;  /* new */
```

These two adjacent bytes ride in the small gap that follows `mxcsr` (`0x33c` + 4 =
`0x340`), so no new structure layout is required and existing layout `C_ASSERT`s
continue to hold.

**Why they are needed:** they implement the *deferred-handler* mechanism
(§4.4). `sigusr1_blocked` is a re-entrancy counter that says "the thread is inside
a critical section; do not run the `SIGUSR1` handler now." `sigusr1_pending` says
"a `SIGUSR1` arrived while the handler was blocked; remember to run it later."

### 4.3 Helpers: `block_sigusr1` / `unblock_sigusr1` / `deferred_sigusr1` / `usr1_inside_syscall`

```c
static inline void block_sigusr1(void) { amd64_thread_data()->sigusr1_blocked++; }

static inline void unblock_sigusr1(void)
{
    if (!--(amd64_thread_data()->sigusr1_blocked) &&
        amd64_thread_data()->sigusr1_pending)
        deferred_sigusr1();   /* replay the signal we deferred */
}
```

```c
void deferred_sigusr1(void)   /* called from the dispatcher, on the kernel stack */
{
    struct xcontext context;
    do {
        amd64_thread_data()->sigusr1_pending = 0;
        amd64_thread_data()->sigusr1_blocked++;   /* re-block: a new USR1 may arrive immediately */
        usr1_inside_syscall(&context);
        amd64_thread_data()->sigusr1_blocked--;
    } while (amd64_thread_data()->sigusr1_pending);
}
```

`usr1_inside_syscall(context)` is the extracted body of the old
"is-a-syscall" branch of `usr1_handler` (the `NtGetContextThread` /
`wait_suspend` / `NtSetContextThread` sequence), now callable from both the
handler and the deferred path.

**Why they are needed:** they let the handler *coexist* with a syscall that is
itself in the middle of building or restoring a context. The counter makes the
handler idempotent with respect to re-entrancy, and the pending flag ensures the
deferred signal is actually processed rather than lost.

### 4.4 Guard every context operation with block/unblock

`NtSetContextThread` (self-call) now does:

```c
block_sigusr1();
... build/restore the context (debug registers, xmm, xsave, frame->rip/rsp) ...
if ((frame->restore_flags & RESTORE_FLAGS_INSTRUMENTATION) &&
    !(frame->restore_flags & CONTEXT_INTEGER))
    frame->r10 = context->Rip;          /* §4.5 */
frame->restore_flags |= flags & ~CONTEXT_INTEGER;
unblock_sigusr1();
```

`NtGetContextThread` now does:

```c
block_sigusr1();
... read the context ...
unblock_sigusr1();
set_context_exception_reporting_flags(&context->ContextFlags, CONTEXT_SERVICE_ACTIVE);
return STATUS_SUCCESS;
```

and, importantly, **every early-return / error path inside `NtGetContextThread`
also calls `unblock_sigusr1()`** before returning (the `STATUS_INVALID_PARAMETER`
and `STATUS_BUFFER_OVERFLOW` branches). If it returned without unblocking, the
counter would never drop back to zero and future `SIGUSR1`s would be permanently
deferred — a subtle leak of the signal itself.

**Why they are needed:** `NtGetContextThread` / `NtSetContextThread` are the exact
functions the `SIGUSR1` handler calls to capture and restore the thread's context.
If a second `SIGUSR1` were to arrive while one of them is executing (building or
writing the context), the handler would read/write a half-updated context and
produce exactly the corrupt state the bug is about. While `sigusr1_blocked > 0`,
`usr1_handler` takes the new `else if (amd64_thread_data()->sigusr1_blocked)`
branch and **defers** the signal (sets `sigusr1_pending`, returns) instead of
touching the context. When the critical section ends, `unblock_sigusr1` replays it.

This is the *second* line of defense: the first is RIP-range detection (§4.6),
which handles interruption *inside the dispatcher code itself*. This one handles
interruption *inside the context operations* that the dispatcher and handler call.

### 4.5 The return address is saved into `frame->r10`

At every site that arms the instrumentation / incomplete-frame restore, the patch
adds:

```c
if (instrumentation_callback) {
    frame->r10 = frame->rip;           /* save the real return address in frame->r10 */
    frame->restore_flags |= RESTORE_FLAGS_INSTRUMENTATION;
}
```

The four sites are `sigsys_handler`, `handle_syscall_trap`,
`call_user_apc_dispatcher`, and `call_user_exception_dispatcher` (plus the
corresponding spot in `NtSetContextThread`). In the pristine code these only set
`frame->restore_flags`; the patch additionally records `frame->rip` into
`frame->r10`.

**Why it is needed:** `frame->r10` (offset `0x40`) becomes the **canonical saved
return address**. The patched return path (§4.6) reads it back with
`movq 0x40(%rcx),%r10` and puts it on the stack for `iretq`. Recording it here,
rather than relying on whatever happened to be in `r10`, is what makes the return
address correct after a rewind-and-restart.

### 4.6 `usr1_handler` rewritten: detect by RIP range, not by RSP

This is the central change. The single

```c
if (is_inside_syscall( RSP_sig(ucontext) )) { ... } else { ... }
```

is replaced by a cascade of **instruction-pointer range checks**, using three new
global symbol boundaries:

```c
extern const void *__wine_syscall_dispatcher_save_end_ptr;   /* end of the entry path */
extern const void *__wine_syscall_dispatcher_return_ptr;     /* start of the return path */
extern const void *__wine_syscall_dispatcher_return_end_ptr; /* end of the return path */

if (RIP_sig(ucontext) >= (ULONG_PTR).__wine_syscall_dispatcher_instrumentation &&
    RIP_sig(ucontext) < (ULONG_PTR).__wine_syscall_dispatcher_save_end_ptr)
{
    /* Interrupted during syscall ENTRY. Defer the USR1. */
    amd64_thread_data()->sigusr1_pending = 1;
    return;
}
else if (RIP_sig(ucontext) >= (ULONG_PTR).__wine_syscall_dispatcher_return_ptr &&
         RIP_sig(ucontext) < (ULONG_PTR).__wine_syscall_dispatcher_return_end_ptr)
{
    /* Interrupted during syscall EXIT. Rewind and treat as inside-syscall. */
    RAX_sig(ucontext) = (ULONG_PTR)frame->retval;   /* restore return value */
    R13_sig(ucontext) = (ULONG_PTR)NtCurrentTeb();
    RBP_sig(ucontext) = (ULONG_PTR)&frame->rbp;
    RIP_sig(ucontext) = (ULONG_PTR).__wine_syscall_dispatcher_return_ptr;
    RCX_sig(ucontext) = (ULONG_PTR)frame;
    RSP_sig(ucontext) = (ULONG_PTR)frame;
    /* fall through to usr1_inside_syscall */
}
else if (!is_inside_syscall( RSP_sig(ucontext) ))
{
    /* Interrupted OUTSIDE a syscall (normal user-mode suspend). */
    save_context( &context, ucontext );
    wait_suspend( &context.c );
    restore_context( &context, ucontext );
    return;
}
else if (amd64_thread_data()->sigusr1_blocked)
{
    /* Interrupted during a critical section (context build/restore). Defer. */
    amd64_thread_data()->sigusr1_pending = 1;
    return;
}

/* Otherwise: interrupted inside a syscall with a consistent context. */
context = (struct xcontext *)(((ULONG_PTR)RSP_sig(ucontext) - 128 - sizeof(*context)) & ~15);
if ((char *)context < (char *)ntdll_get_thread_data()->kernel_stack) { ERR kernel stack overflow; return; }
if (frame->restore_flags & RESTORE_FLAGS_INCOMPLETE_FRAME_CONTEXT) { ... fixup ... }
usr1_inside_syscall(context);
```

**Why RIP and not RSP:** an instruction pointer is unambiguous. At the instant a
signal is delivered, `RIP` is exactly one specific instruction. If that instruction
is between `__wine_syscall_dispatcher_return` and
`__wine_syscall_dispatcher_return_end`, the thread *is* in the syscall return path —
no matter what `RSP` happens to be pointing at. The `RSP` test, by contrast, depends
on the stack pointer having already been switched, which is precisely the thing that
is *mid-switch* in the buggy window. Checking `RIP` removes the window entirely.

**The entry-range case** (`instrumentation` … `save_end`): the thread is still
entering the syscall (has not done `movq %rcx,%rsp` yet, so `RSP` is on the user
stack and the old test would wrongly say "user mode"). The handler simply
**defers** the signal — the syscall is not finished entering, so there is nothing to
suspend yet; the signal is replayed later.

**The return-range case** (`__wine_syscall_dispatcher_return` … `return_end`): this
is exactly the window described in §2.1. Instead of taking the user-mode branch,
the handler **rewinds** the return path — it restores the saved return value into
`RAX` from `frame->retval`, points `RIP` back at `__wine_syscall_dispatcher_return`,
sets `RCX = frame`, `RSP = frame`, `RBP = &frame->rbp`, and falls through to
`usr1_inside_syscall`. Because `RSP` is now set to `frame` (inside the kernel-stack
region), `is_inside_syscall` is true and the fall-through correctly uses the
frame-based path. The thread is suspended and resumed with a *complete, consistent*
context, and it continues from the rewound return address.

**The `sigusr1_blocked` case:** if neither range matches but the thread is currently
inside a guarded context operation (§4.4), the signal is deferred.

**The fall-through:** if the interrupt is genuinely inside a syscall (on the kernel
stack, normal case) and nothing else matched, `usr1_inside_syscall` runs exactly as
before.

### 4.7 The instrumentation entry point is moved to the *front* of the dispatcher

**Pristine:** `__wine_syscall_dispatcher_instrumentation` was a *separate* global
function defined *after* the main dispatcher (signal_x86_64.c ~3658).

**Patch:** it is inlined as the **first** thing the dispatcher does, and the range
from `__wine_syscall_dispatcher_instrumentation` to
`__wine_syscall_dispatcher_save_end` is what the handler treats as "entry".

```asm
__wine_syscall_dispatcher_instrumentation:
    movq %gs:0x378,%rcx        /* frame */
    popq 0x70(%rcx)            /* frame->rip */
    ...
    movl $0x10000,0xb4(%rcx)   /* frame->restore_flags <- INSTRUMENTATION */
    pushq 0x70(%rcx)           /* frame->rip */
    popq 0x40(%rcx)            /* frame->r10 = frame->rip */
    jmp prolog_end
```

The end boundary `__wine_syscall_dispatcher_save_end` is defined immediately after
the dispatcher's `save_*` work:

```asm
__wine_syscall_dispatcher_save_end:
    testb $1,0x341(%r13)       /* sigusr1_pending */
    jz 1f
    pushq %r8; pushq %r9; pushq %r10
    sub $8,%rsp
    call deferred_sigusr1
    add $8,%rsp
    popq %r10; popq %r9; popq %r8
    leaq -0x98(%rbp),%rcx
```

**Why:** the handler's entry-range check needs a real, addressable "end of entry"
point. By making the instrumentation entry the first instruction of the dispatcher
and defining `__wine_syscall_dispatcher_save_end` right after the save work, the
range `instrumentation … save_end` precisely covers "the syscall is entering". This
is what lets the handler defer a `SIGUSR1` that lands during entry.

### 4.8 The return path is made idempotent and gets a `return_end` boundary

Two edits in the return path:

**(a) Save the return value before the return label.** Just before
`__wine_syscall_dispatcher_return` the patch adds:

```asm
movq %rax,0xb8(%rcx)          /* frame->retval */
```

The in-patch comment says it plainly:

> If the handler is interrupted between this point and
> `__wine_syscall_dispatcher_return_end` below, the syscall return will be
> restarted. Therefore, this code should be idempotent. Save the return value
> first, so it can be restored.

**(b) Restore the return address explicitly** (the patched `2:` instrumentation
branch of the return path):

```asm
xchgq %r10,(%rsp)
movq %r10,(%rsp)              /* frame->rip */
movq 0x40(%rcx),%r10          /* frame->r10 (original rip) */
pushq %r11
andq $~0x4000,(%rsp)
popfq
iretq
__wine_syscall_dispatcher_return_end:
```

**(c) `frame->r10` is armed with the return address** (see §4.5) and
`frame->retval` holds the return value (see §4.1).

**Why:** the return path is now part of the "restartable" region that the handler
can rewind (§4.6). For a rewind-and-restart to be correct, the path must not have
side effects that depend on prior state: the return value is stashed in
`frame->retval` and the return address is stashed in `frame->r10`, so restarting
the path reproduces the exact same `rax` and return address. Without these, a
restarted return would emit a garbage return value and/or a garbage return
address — i.e. the very corruption the bug is about.

### 4.9 Global pointer symbols

```c
__ASM_GLOBAL_POINTER( "__wine_syscall_dispatcher_save_end_ptr",
                      __wine_syscall_dispatcher_save_end )
__ASM_GLOBAL_POINTER( "__wine_syscall_dispatcher_return_ptr",
                      __wine_syscall_dispatcher_return )
__ASM_GLOBAL_POINTER( "__wine_syscall_dispatcher_return_end_ptr",
                      __wine_syscall_dispatcher_return_end )
```

**Why:** the handler (§4.6) compares `RIP_sig(ucontext)` against these boundaries.
They must be exported as global symbols so the C code can `extern` them and read
their addresses. `__wine_syscall_dispatcher_return_ptr` is the rewind target; the
other two bound the entry and return ranges.

### 4.10 `init_syscall_frame` initializes the new flags

```c
thread_data->sigusr1_blocked = 0;
thread_data->sigusr1_pending = 0;
```

**Why:** the two new bytes are otherwise uninitialized at thread start. They must
begin at zero or the first `unblock_sigusr1()` could spuriously replay a pending
signal, and `sigusr1_blocked` must start at zero so the counter semantics hold.

### 4.11 The test harness: `dlls/ntdll/tests/threadctx.c` + `Makefile.in`

```c
#define THREADS 50
#define STACK_SIZE 0x100000
#define LOOPS 500000
```

`threadctx.c` is a Wine test (like `bug59333.c`, but structured as an upstream
Wine test). It:

- spawns **50** threads, each recording its stack limits,
- spins them in a tight loop,
- suspends each thread, captures its context, and asserts — exactly as
  `bug59333.c` does — that `Rsp` stays within `[stack_lo, stack_hi]`,
- does this **500 000** times per thread.

`Makefile.in` is patched to add `threadctx.c` (and its dependency files) so the
test is built and run as part of the usual `ntdll` test suite:

```make
THREADS = threadctx.c
...
TESTS_32 = ... threadctx.c
...
```

**Why:** this is the *regression test* that pins the fix. It cannot be run in
isolation against the patch easily; it runs under the Wine test runner. The point
of adding it is that the fix is now covered by an automated test, so a future
regression in the suspend/resume path is caught before it ships.

---

## 5. End-to-end: how a syscall-return interruption is handled after the patch

Consider a thread that is suspended by `SIGUSR1` while its `RIP` is sitting inside
the syscall return path (the old bug window):

1. `SIGUSR1` fires. `usr1_handler` runs.
2. `RIP_sig(ucontext)` is compared against the boundaries. It falls in
   `[__wine_syscall_dispatcher_return, __wine_syscall_dispatcher_return_end)`.
3. The handler rewinds: `RAX <- frame->retval`, `RIP <- __wine_syscall_dispatcher_return`,
   `RCX <- frame`, `RSP <- frame`, `RBP <- &frame->rbp`.
4. It falls through to `usr1_inside_syscall(context)`:
   - `NtGetContextThread(self)` — `block_sigusr1()` is active inside it, so any
     nested `SIGUSR1` is deferred.
   - `wait_suspend()` — the caller finishes reading the (now complete) context.
   - `NtSetContextThread(self)` — `block_sigusr1()` is active inside it too.
5. Later, the caller resumes the thread. It re-enters
   `__wine_syscall_dispatcher_return` from the rewound `RIP`, runs the idempotent
   return path, restores `rax` from `frame->retval` and the return address from
   `frame->r10`, and returns to the app with a **consistent** context.

No matter how many times this is stressed (50 threads × 500 000 iterations in the
regression test), the context captured on suspend is always complete, and the
context written back on resume always has a valid `RSP`.

---

## 6. Change → why → how mapping

| Change | Why the pristine approach fails | How the change fixes it |
|---|---|---|
| `frame->retval` at `0xb8` (§4.1) | No place to save the return value if the return path is interrupted | Return value survives a rewind-and-restart |
| `sigusr1_blocked`/`sigusr1_pending` at `0x340`/`0x341` (§4.2) | A `SIGUSR1` during a context op would corrupt the context | Counter defers the handler; flag replays it later |
| `block`/`unblock`/`deferred`/`usr1_inside_syscall` (§4.3) | Handler could re-enter a syscall that is building a context | Idempotent, deferred handler |
| Guard `NtGetContextThread`/`NtSetContextThread` incl. early returns (§4.4) | Interruption inside the context read/write produces a torn context | Signal deferred while `sigusr1_blocked > 0` |
| `frame->r10 = frame->rip` at 5 sites (§4.5) | Return address not reliably saved for a restart | Canonical return address available to the return path |
| `usr1_handler` RIP-range cascade (§4.6) | `is_inside_syscall(RSP)` is wrong in the return/entry window | RIP ranges detect the window unambiguously; entry defers, return rewinds |
| Instrumentation entry moved to front + `save_end` (§4.7) | No addressable "end of entry" range for the handler | `instrumentation … save_end` = "entering" |
| Idempotent return path + `return_end` (§4.8) | A restarted return emits garbage value/address | Return value + address stashed and restored on restart |
| Global pointer symbols (§4.9) | Handler had no symbol to compare `RIP` against | Boundaries exported for the comparison |
| `init_syscall_frame` zeroing (§4.10) | New flags uninitialized at thread start | Flags start at zero; counter semantics hold |
| `threadctx.c` + `Makefile.in` (§4.11) | No automated regression coverage | 50 threads × 500 000 iterations assert valid `RSP` |

---

## 7. How to build and verify

The patch is a `wine-tkg-git`/Proton `.mypatch`. To exercise it:

1. Apply `custom-proton/lina-fix-v5-proton.mypatch` to the target (Valve `wine`
   `7e906e4`) — this is what the project already does.
2. Build `ntdll` (the changes are in `dlls/ntdll/unix/signal_x86_64.c`) and the
   `ntdll` tests (which now includes `threadctx.c`).
3. Run the Wine test runner for `ntdll`; `threadctx` is the new test. It should
   pass on the patched build and fail on the pristine one.
4. Independently, build and run
   `../../lina-test/bug59333.c`:

   ```bash
   winegcc -o bug59333.exe bug59333.c
   wine ./bug59333.exe        # aborts (assertion) on the racy code
   ```

   It exits cleanly on the patched build.

---

## 8. Notes and caveats

- This write-up describes **why** the v5 patch is structured the way it is, not
  why the patch is *correct* in all cases. Correctness is established by the
  passing `threadctx` test and `bug59333.c`.
- The pristine `_pristine_v5` tree is the *before* state and is left untouched.
  The patch is the *after* state.
- `frame->rbp` (`0xb0`) and the `RBP_sig(ucontext) = &frame->rbp` wiring in
  `usr1_handler` are part of making the rewound return path's stack pointer
  consistent for the unwinder / CFI; they travel with the return-path changes.
- The upstream intent behind these ranges (entry defers, return rewinds, context
  ops block) is the general shape of the fix; the exact offsets and field names
  here are taken from the pristine `_pristine_v5` source and the v5 patch verbatim.
