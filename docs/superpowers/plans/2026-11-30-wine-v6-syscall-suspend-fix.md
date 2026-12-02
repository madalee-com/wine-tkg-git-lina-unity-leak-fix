# Wine v6 x86_64 syscall-suspend fix (SIGUSR1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use subagent-driven-development (recommended) or executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Port the Wine 10+ SIGUSR1-based syscall-suspend race fix (already working in the v5 build) to the newer `experimental-wine-bleeding-edge-11.0` base in `_pristine_v6`, so Mono/Unity (Warudo) no longer corrupts thread context under the same RSP window.

**Architecture:** Wine intercepts the `syscall` instruction on x86_64 via `__wine_syscall_dispatcher`; thread suspension is done by sending SIGUSR1 and letting `usr1_handler` catch it. `usr1_handler` decides "syscall vs user" from `is_inside_syscall(RSP)` — a stack-pointer range test. During the syscall return path the RSP is switched back to the user stack before the registers are restored, so the RSP test can misfire and capture a half-restored context (the bug). The fix adds (1) a RIP-range check in addition to the RSP-range check, (2) a retryable/idempotent return path that saves the caller's return value and re-runs the syscall when interrupted mid-return, and (3) a block flag that defers SIGUSR1 while `NtGetContextThread`/`NtSetContextThread` are in flight.

**Tech Stack:** x86_64 AT&T assembly + C in `dlls/ntdll`, GNU assembler, GCC, Wine build (`wine-tkg-git` wrapper), Wine unit tests (`threadctx.c`) and a standalone repro (`bug59333.c`).

**Spec:** [docs/lina-fix-mechanism/README.md](../../lina-fix-mechanism/README.md) (authoritative mechanism explanation) and [custom-proton/lina-fix-v5-proton.mypatch](../../../custom-proton/lina-fix-v5-proton.mypatch) (the reference patch already working against the v5 base). This plan argues from both and adapts them to v6.

## Global Constraints

- **Never edit `_pristine_v6` or `_pristine_v5` on disk.** Inspection, `diff`, `git`, `sed`/`read` for analysis are fine; all fix content lives in a `.mypatch` file and is applied to a fresh checkout / build tree by the wrapper.
- Target source is `dlls/ntdll/unix/signal_x86_64.c` and `dlls/ntdll/tests/`. Do not touch other `dlls/ntdll` files unless the port forces it (see v6 divergences).
- The v6 fix must not regress the v6-specific `PR_SET_SYSCALL_USER_DISPATCH` gating (`syscall_dispatch`), the `trace_syscall` mechanism (`thread_data->syscall_trace` at offset `0x380`), or `handle_syscall_opcode`. Leave those intact.
- All new global symbols must be unique (`__wine_syscall_dispatcher_return_end_ptr`, `__wine_syscall_dispatcher_return_ptr`, `__wine_syscall_dispatcher_save_end_ptr`) to avoid collisions with any symbol the wrapper injects.
- The test `threadctx.c` and repro `bug59333.c` must be byte-identical (or a clean port) to the v5 versions, since they encode the same race.

## Review Focus

The five failure modes the reviewer must gate on:
1. **Field-layout regression** — the v5 patch used offsets `0x340`/`0x341` for `sigusr1_blocked`/`sigusr1_pending`, but **v6 already occupies `0x340` with `char syscall_dispatch`**. New fields must be relocated (e.g. `0x341`/`0x342`), all `C_ASSERT( offsetof( TEB, GdiTebBatch ) + offsetof( struct amd64_thread_data, … ))` lines updated, and the struct must still satisfy `sizeof(struct amd64_thread_data) <= sizeof(cpu_data)`. A wrong offset silently corrupts `syscall_dispatch` or the TEB.
2. **RIP-range boundary correctness** — the entry/return/save_end boundaries must point at real instruction boundaries inside `__wine_syscall_dispatcher`/`__wine_syscall_dispatcher_return`, not at a label or the middle of an instruction. A mid-instruction RIP range causes false "syscall" detection and breaks every syscall.
3. **Context-op guard integrity** — `NtGetContextThread`/`NtSetContextThread` in `usr1_handler` and the caller must be wrapped with block/unblock; a torn guard (missing unblock on an early-return path) deadlocks the target thread.
4. **Idempotent return-path correctness** — `frame->retval` save (`0xb8`) and `frame->r10` idempotency must preserve the original syscall return value across a retry; corrupting this changes syscall results.
5. **No divergence with v6 machinery** — the patch must not clobber `syscall_dispatch` toggling, `trace_syscall`, `handle_syscall_opcode`, or the new `prolog_end_ptr`/`gs_load_ptr` symbols introduced between v5 and v6.

## File Structure

| File | Responsibility |
|------|----------------|
| `_pristine_v6/dlls/ntdll/unix/signal_x86_64.c` | The fix: struct fields + helpers + `NtGetContextThread`/`NtSetContextThread` guards; `usr1_handler` RIP-range rewrite; dispatcher return-path `frame->retval`/`r10`/`return_end`; boundary symbols. |
| `_pristine_v6/dlls/ntdll/tests/threadctx.c` | New Wine unit test encoding the race (identical to v5). |
| `_pristine_v6/dlls/ntdll/tests/Makefile.in` | Wire `threadctx.c` into the test build. |
| `custom-proton/lina-fix-v6-proton.mypatch` | **Deliverable** — the ported diff, applied by the wine-tkg wrapper. |
| `docs/lina-fix-mechanism/v6-port-plan.md` | Documentation of the v6 adaptations and their rationale. |

## Tasks

### Task 1 — Baseline: confirm the bug reproduces on pristine v6

Build a wine from a **fresh checkout of `_pristine_v6`** (no patches), compile the v5 test (`threadctx.c`) + repro (`bug59333.c`) against it, and run them.

- [ ] Build wine v6 from pristine (`wine-tkg` wrapper, no `.mypatch`).
- [ ] Compile `bug59333.c` (THREADS=20, LOOPS=200000) and `threadctx.c` against the pristine wine.
- [ ] Run `bug59333.c` → observe a non-clean exit / crash / hang; run `threadctx.c` → observe the assertion failure. This is the red baseline the fix must turn green.

> Checkable result: the test/repro fail on pristine v6, proving the bug is present in v6's current code.

### Task 2 — Port the test and repro into v6

- [ ] Add `_pristine_v6/dlls/ntdll/tests/threadctx.c` (copy v5's 193-line test; it does not exist in either pristine dir).
- [ ] Add `threadctx` to `_pristine_v6/dlls/ntdll/tests/Makefile.in` (v5/v6 Makefile.in are identical, so the v5 hunks apply as-is).
- [ ] Add the standalone `bug59333.c` repro to the build (same as v5).
- [ ] Verify it compiles and still fails against pristine v6 (no fix applied yet) — the red baseline for tasks 3–5.

> Checkable result: `threadctx.c` builds and the test suite runs; the test is red against the pre-fix binary.

### Task 3 — Port data-structure + context-op guards

The v5 fix added block/pending flags to `struct amd64_thread_data`, helper `block_sigusr1()`/`unblock_sigusr1()`/`deferred_sigusr1()`, and wrapped `NtGetContextThread`/`NtSetContextThread`. In v6, `0x340` is taken by `char syscall_dispatch`, so **the field layout must be adapted**.

- [ ] Verify the v6 `struct amd64_thread_data`: `mxcsr` at `0x33c`, `syscall_dispatch` (char) at `0x340`. Confirm free bytes after `0x340` (≤ `cpu_data`) and pick offsets for the two new `long` flags (e.g. `0x341`/`0x342`), or reuse existing padding.
- [ ] Add the two flags (e.g. `sigusr1_blocked`, `sigusr1_pending`) at the chosen offsets; update every `C_ASSERT( offsetof( TEB, GdiTebBatch ) + offsetof( struct amd64_thread_data, … ) == 0x… )` line; keep `sizeof(struct amd64_thread_data) <= sizeof(cpu_data)` valid.
- [ ] Add `static void block_sigusr1(void); static void unblock_sigusr1(void); static void deferred_sigusr1(void);` and a `sigusr1_blocked`/`sigusr1_pending` counter (mirrors v5).
- [ ] Wrap `NtGetContextThread`/`NtSetContextThread` calls inside `usr1_handler` with block/unblock, and set the pending/deferred flag around the suspend window (see v5 hunks).
- [ ] Initialise the flags in `init_syscall_frame()` (zero them), matching v5.

> Checkable result: v6 compiles; the new helpers and fields exist and are referenced correctly; struct offsets verified against the C_ASSERTs.

### Task 4 — Rewrite `usr1_handler` with RIP-range detection

`usr1_handler` at v6:2801 is **structurally identical to v5's before-state** (`if (is_inside_syscall(RSP_sig(ucontext)))` frame-path; else `save_context`/`wait_suspend`/`restore_context`), so the v5 rewrite ports with minimal changes — the body of the frame-path is the same.

- [ ] Keep the `else` (user-mode) branch as-is (it is already correct).
- [ ] In the frame-path, replace the single `is_inside_syscall(RSP_sig(ucontext))` predicate with the v5 cascade:
  1. RIP ∈ `[__wine_syscall_dispatcher, __wine_syscall_dispatcher_return)` → **defer SIGUSR1** (enter wait loop).
  2. RIP ∈ `[__wine_syscall_dispatcher_return, __wine_syscall_dispatcher_return_end)` → **rewind the frame** (`frame->rip`, `frame->rcx`) and retry.
  3. RIP ∈ `__wine_syscall_dispatcher_instrumentation` region → same defer/retry treatment.
  4. `sigusr1_blocked` set → **enter wait loop**.
  5. fallthrough → proceed with the existing `NtGetContextThread`/`wait_suspend`/`NtSetContextThread` sequence (now guarded by Task 3).
- [ ] Ensure the new boundary globals (`__wine_syscall_dispatcher_return_ptr`, `__wine_syscall_dispatcher_return_end_ptr`, `__wine_syscall_dispatcher_save_end_ptr`) are declared/defined (Task 5).

> Checkable result: v6 compiles; `usr1_handler` uses the RIP-range cascade; the frame-path body is unchanged except the predicate.

### Task 5 — Port dispatcher return-path + boundaries

The v6 `__wine_syscall_dispatcher_return` (v6:3582) is a separate global func that checks `thread_data->syscall_trace` (`0x380`) and jumps to the shared `__wine_syscall_dispatcher_return:` label (v6:3582). Its restore path has v6-specific `syscall_dispatch` toggling and the `trace_syscall` branch — preserve both.

- [ ] Save the caller's return value: `movq %rax,0xb8(%rcx)` into `frame->retval` at the return-path entry (`0xb8` is still `DWORD align[2]` padding in v6 — confirmed).
- [ ] Make the return idempotent/restartable: save/restore `frame->r10` (`0x40(%rcx)`) around the register restore, and emit a `return_end` boundary after the **last** instruction of the restore path (after the `trace_syscall_ret`/`bad_syscall`/final `iretq` paths resolve), i.e. after v6:3542. Define `__wine_syscall_dispatcher_return_end` and its global pointer.
- [ ] Define `__wine_syscall_dispatcher_return_ptr` at `__wine_syscall_dispatcher_return` and `__wine_syscall_dispatcher_save_end_ptr` at the instrumentation-entry boundary (v6 already has `__wine_syscall_dispatcher_instrumentation` jumping to `prolog_end` — hook the save-end boundary there).
- [ ] Preserve v6's `syscall_dispatch` toggling (`movb $0/1,0x340(%r13)`) and the `trace_syscall`/`trace_syscall_ret` branches untouched.

> Checkable result: v6 compiles; the three boundary globals are defined at real instruction boundaries; the return value and `r10` are preserved across a retry; v6 machinery intact.

### Task 6 — Verify: build patched v6, run the test + repro

- [ ] Assemble the ported diff as `custom-proton/lina-fix-v6-proton.mypatch` (verify it applies cleanly to a fresh `_pristine_v6` checkout — `git apply --check`).
- [ ] Build wine v6 **with the patch** via the wrapper.
- [ ] Re-run `threadctx.c` → assert it passes (green).
- [ ] Re-run `bug59333.c` → assert it exits cleanly (no crash/hang). Optionally run a stress variant (higher THREADS/LOOPS) to confirm stability.

> Checkable result: both the unit test and the standalone repro pass on the patched binary.

### Task 7 — Documentation + patch assembly

- [ ] Write `docs/lina-fix-mechanism/v6-port-plan.md` explaining (a) why the fix is needed in v6, (b) the v6 divergences that forced adaptation (`syscall_dispatch@0x340`, `trace_syscall@0x380`, `handle_syscall_opcode`, separate `__wine_syscall_dispatcher_return`), (c) the exact adaptation decisions (field relocation offsets, `return_end` placement), and (d) how this maps to the v5 patch hunks.
- [ ] Finalize `custom-proton/lina-fix-v6-proton.mypatch`; confirm it applies cleanly and the build/test still pass (idempotency re-check).

> Checkable result: docs present and accurate; patch applies cleanly to pristine v6.

## Execution method

**For this plan I recommend: Native — implement every task in this session, then one fresh reviewer checks the whole branch.**

The fix (Tasks 3–5) is one coherent change to a single file (`signal_x86_64.c`) where every part shares mutable global state — the relocated field offsets, the helper names, the three boundary symbol names, and the `0xb8`/`0x40` frame layout must be consistent across all three tasks. A single implementer keeps that invariant intact, and one final review on the most capable model catches anything a local review misses. Every task is done inline in this session — no sub-agents.

**Does the plan capture what you want?**
