# Adapting the Lina Unity Leak Patch to a New Valve Wine Version

This document guides a future AI agent through the process of producing a new
`lina-fix` patch against a newer Valve Wine commit and updating the GitHub
Action that builds it. It is documentation only — it does **not** modify any
`_pristine_*` or `_target` directory, and it does **not** modify the GH action
by itself (the GH action is edited by a human/agent in a separate step).

The v6 patch (`custom-proton/lina-fix-v6-bleeding-edge.mypatch`) is the reference
implementation. The process below is the same one that produced it.

---

## TL;DR

1. Find the newest Valve Wine commit that Proton bleeding edge (`experimental_11.0`)
   uses — the submodule commit of the `wine` submodule on the `experimental_11.0`
   branch of `ValveSoftware/Proton`. **When working on a new patch version, select
   the newest bleeding edge version (the current submodule commit), not the older
   pinned commit.**
2. Pin that newest bleeding edge commit via `_custom_wine_source` in the GH action
   **until the new patch version is completed and verified**. Do not let the GH
   action float to the bleeding edge submodule mid-work; the pinned commit is the
   fixed base the patch is regenerated against. Once the new version is complete
   and the build is verified, the pin can be left as the new commit (or updated
   to the next bleeding edge submodule in a follow-up).
3. Regenerate the patch from a clean `_target` tree against the new base commit
   (`git diff` from `_pristine_<v>` to `_target`), verify it has no buggy
   `(ULONG_PTR).__wine_syscall` casts (byte-count), and copy it into
   `wine-tkg-git/wine-tkg-userpatches/`.
4. Update the GH action: the `_custom_wine_source` commit, the `cp` of the patch
   filename, the `proton-warudo-v6-w11.diff` reference if it changes, the
   `_PROTON_NAME_ADDON`, the artifact/release names, and the draft release name.
5. Verify the build succeeds (`yes | ./proton-tkg.sh` in `_local-build/proton-tkg/`)
   and that the patch is applied cleanly.

---

## 1. Getting the newest Valve Wine commit used by Proton bleeding edge

Proton bleeding edge is the `experimental_11.0` branch of
`ValveSoftware/Proton`. `proton-tkg.sh` selects it via
`_proton_branch="experimental_11.0"` in
`proton-tkg-profiles/advanced-customization.cfg` (line 12).

The Valve Wine commit that Proton bleeding edge uses is the **`wine` submodule
commit** on that branch. To find it:

```bash
# 1. Find the wine submodule commit on experimental_11.0
curl -s "https://api.github.com/repos/ValveSoftware/Proton/contents/wine?ref=experimental_11.0" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['sha'])"
# → 4c5e47d409a8012da3c678f09650acef4a7a27a1  (as of 2026-11-25)

# 2. Find the latest "update wine" commit on the branch (the commit that bumped the submodule)
curl -s "https://api.github.com/repos/ValveSoftware/Proton/commits?sha=experimental_11.0&per_page=5" \
  | python3 -c "import sys,json; [print(c['sha'], c['commit']['author']['date'], c['commit']['message']) for c in json.load(sys.stdin)]"
# → 7d2df865ff88ea89171d1fe4cd02ec98d4099ef5  2026-11-25  "update wine"
```

The wine submodule commit is the authoritative "newest Valve Wine" for bleeding edge.

### 1a. Important: the GH action pins a different, older commit

The GH action (`.github/workflows/proton-valvexbe-sniper-mod-v6.yml`, "Compile" step)
**overrides** the wine source with:

```bash
sed -i 's/_custom_wine_source=""/_custom_wine_source="https:\/\/github.com\/ValveSoftware\/wine.git#commit=181a7f8f6fa9ad6e615bd0a243c6d0dfc5297802"/' proton-tkg-profiles/advanced-customization.cfg
```

So the wine source used by the GH action is **`181a7f8f6fa9ad6e615bd0a243c6d0dfc5297802`**
(2026-11-13, "Revert 'ntdll: Introduce user_xstate_config.'"), **not** the bleeding-edge
submodule commit (`4c5e47d...`). The two are related: `181a7f8` is an **ancestor** of
`4c5e47d` (30 commits behind, per the GitHub compare API).

When you adapt the patch to a new Valve Wine version, **select the newest bleeding edge
version** (the current submodule commit of `experimental_11.0`) as the base. Pin that
commit via `_custom_wine_source` in the GH action **until the new patch version is
completed and verified** — do not let the GH action float to the bleeding edge submodule
mid-work. The pinned commit is the fixed base the patch is regenerated against. Once the
new version is complete and the build is verified, the pin can be left as the new commit
(or updated to the next bleeding edge submodule in a follow-up).

- **Option A — pin the bleeding-edge submodule commit** (`4c5e47d...`): update the
  `_custom_wine_source` sed in the GH action to the new commit. This is the "newest
  Valve Wine" the task asks for. The patch must then be regenerated against that commit.
- **Option B — keep the older pinned commit** (`181a7f8...`): the patch does **not**
  need to be regenerated (the base commit is unchanged). Only the GH action's patch
  filename reference needs to change if the patch version changes.

The v6 patch was produced against `181a7f8...` (the pinned commit), not the bleeding-edge
submodule. If you want the patch to track the bleeding edge submodule, you must regenerate
it against `4c5e47d...`.

### 1b. How `_custom_wine_source` and `_plain_version` are consumed

In `wine-tkg-git/non-makepkg-build.sh` (lines 102-104, 153-154):

```bash
if [ -n "$_custom_wine_source" ]; then
    _winesrcdir=$(sed 's|/|-|g' <<<$(sed 's|.*://.[^/]*/||g' <<<${_custom_wine_source//./}))
    _winesrctarget="$_custom_wine_source"
fi
...
if [ -n "$_plain_version" ] && [ "$_use_staging" != "true" ] || [[ "$_custom_wine_source" = *"ValveSoftware"* ]]; then
    git -c advice.detachedHead=false checkout "${_plain_version}"
    ...
fi
```

- `_custom_wine_source` is the URL+commit pin (e.g. `https://github.com/ValveSoftware/wine.git#commit=<sha>`).
- `_plain_version` is the commit/tag to check out (empty in the GH action). When
  `_custom_wine_source` contains "ValveSoftware", the `git checkout "${_plain_version}"`
  line runs with an **empty** `_plain_version`, which is a no-op; the actual checkout
  is driven by the `#commit=` in the URL.
- `_bleeding_tag` is empty in the GH action (not set); it is only used when
  `_LOCAL_PRESET="valve-exp-bleeding"`.
- `_proton_branch="experimental_11.0"` selects the Proton bleeding edge branch.

---

## 2. Regenerating the patch against a new Valve Wine commit

### 2a. Set up the base and target trees

```bash
# 1. Clone/checkout the new Valve Wine commit into a scratch dir
git clone https://github.com/ValveSoftware/wine.git _pristine_v7  # or reuse an existing clone
cd _pristine_v7
git checkout <new-commit-sha>          # e.g. 4c5e47d409a8012da3c678f09650acef4a7a27a1

# 2. Copy the pristine tree to _target and apply the fix
cp -r _pristine_v7 _target
cd _target
# edit dlls/ntdll/unix/signal_x86_64.c, Makefile.in, tests/threadctx.c
```

The v6 patch touches three files:
- `dlls/ntdll/unix/signal_x86_64.c` (the main fix — 437 lines of changes)
- `tests/Makefile.in` (new test target)
- `tests/threadctx.c` (new test file)

### 2b. Verify the fix is correct (byte-count, not grep)

The buggy cast `(ULONG_PTR).__wine_syscall` (with a literal `.`) was the root cause
of the v5 build failure. Verify the fixed source with **literal byte counting**,
not grep (ERE `)` is a group-closing delimiter and `.` is "any char"):

```bash
python3 -c "
import sys
data = open('_target/dlls/ntdll/unix/signal_x86_64.c','rb').read()
print('buggy (ULONG_PTR).__wine_syscall:', data.count(b'(ULONG_PTR).' + b'__wine_syscall'))
print('clean (ULONG_PTR)__wine_syscall :', data.count(b'(ULONG_PTR)' + b'__wine_syscall'))
"
# Expected: buggy=0, clean=8
```

### 2c. Generate the patch

```bash
cd <repo-root>
git diff --no-index _pristine_v7/dlls/ntdll/unix/signal_x86_64.c _target/dlls/ntdll/unix/signal_x86_64.c \
  > custom-proton/lina-fix-v7-bleeding-edge.mypatch
# or, if the trees are in a git repo, use git diff with the right paths
```

The patch must use the `-p1` header (`--- _pristine_v7/...` / `+++ _target/...`) so
`patch -p1` applies cleanly to the base commit. The v6 patch uses exactly this format.

### 2d. Install the patch into the userpatches dir

```bash
cp custom-proton/lina-fix-v7-bleeding-edge.mypatch _local-build/wine-tkg-git/wine-tkg-userpatches/
# The file must be byte-identical to the source (diff -q must report no difference)
```

The userpatches dir is `_local-build/wine-tkg-git/wine-tkg-userpatches/`. The GH action
copies the patch there at CI time (`cp ../custom-proton/lina-fix-v6-bleeding-edge.mypatch ../wine-tkg-git/wine-tkg-userpatches/`).

### 2e. Verify the build

```bash
cd _local-build/proton-tkg
yes | ./proton-tkg.sh > build-lina-fix-v7.log 2>&1
# Expected: exit 0, "Wine build complete." at lines ~220761 (64-bit) and ~253087 (32-bit)
# Expected: signal_x86_64.c compiled cleanly for all four targets
```

Do **not** commit the build log or the userpatches copy — they are gitignored
(`/_*`) and the GH action re-copies the patch at CI time.

---

## 3. Adapting the GH action

The GH action is the single source of truth for the build. When producing a new
patch version, update **all** of the following in
`.github/workflows/proton-valvexbe-sniper-mod-v6.yml`:

| Item | Current (v6) | New (v7) |
|------|--------------|----------|
| `_custom_wine_source` commit | `181a7f8f6fa9ad6e615bd0a243c6d0dfc5297802` | `<new-commit>` (e.g. `4c5e47d...`) |
| Patch filename (`cp`) | `lina-fix-v6-bleeding-edge.mypatch` | `lina-fix-v7-bleeding-edge.mypatch` |
| `_PROTON_NAME_ADDON` | `lina-unity-leak-patch-v6` | `lina-unity-leak-patch-v7` |
| Artifact/release names | `Proton-Lina-Unity-Leak-Patch-v6-XBE` | `Proton-Lina-Unity-Leak-Patch-v7-XBE` |
| Draft release name | `TKG Proton - Lina Unity Leak Patch v6 - XBE` | `TKG Proton - Lina Unity Leak Patch v7 - XBE` |
| `proton-warudo-v6-w11.diff` reference | `proton-warudo-v6-w11.diff` | `proton-warudo-v7-w11.diff` (if it changes) |

The exact sed/cp commands to change:

```bash
# 1. Wine source pin (Option A: bleeding-edge submodule commit)
sed -i 's/_custom_wine_source=""/_custom_wine_source="https:\/\/github.com\/ValveSoftware\/wine.git#commit=<NEW-COMMIT>"/' proton-tkg-profiles/advanced-customization.cfg

# 2. Patch filename (in the cp line)
cp ../custom-proton/lina-fix-v7-bleeding-edge.mypatch ../wine-tkg-git/wine-tkg-userpatches/

# 3. Name addon
sed -i 's/_PROTON_NAME_ADDON=""/_PROTON_NAME_ADDON="lina-unity-leak-patch-v7"/' proton-tkg-profiles/advanced-customization.cfg

# 4. Artifact/release names (all occurrences of "v6" in the file)
sed -i 's/v6/v7/g' .github/workflows/proton-valvexbe-sniper-mod-v6.yml
```

### 3a. The `proton-warudo-v6-w11.diff` reference

The GH action applies `custom-proton/proton-warudo-v6-w11.diff` to the built Proton
after the build (`patch < ../../../custom-proton/proton-warudo-v6-w11.diff`). This diff
adds Warudo (appid `2079120`) to the `disablenvapi` and `hidenvgpu` lists in the
`proton` script. It is **not** part of the lina-fix patch — it is a separate,
game-specific tweak. If the Proton bleeding edge version changes, the diff may need
to be re-generated against the new `proton` script (the line numbers will shift).

### 3b. The "Display Analysis" step

The step "Display Analysis" echoes `${{ steps.cleanup.outputs.space-analysis }}`,
but the step is named "Free Disk Space" (not "cleanup"), so the echo is a no-op.
This is a pre-existing bug, not something to fix during patch adaptation — but
note it when you touch the file.

---

## 4. Checklist for a new patch version

- [ ] Find the new Valve Wine commit — **select the newest bleeding edge version**
      (the current submodule commit of `experimental_11.0`) as the base.
- [ ] Pin that newest bleeding edge commit via `_custom_wine_source` in the GH action
      **until the new patch version is completed and verified** — do not let the GH
      action float to the bleeding edge submodule mid-work. The pinned commit is the
      fixed base the patch is regenerated against. Once the new version is complete
      and the build is verified, the pin can be left as the new commit (or updated to
      the next bleeding edge submodule in a follow-up).
- [ ] Regenerate the patch against the new base commit.
- [ ] Byte-count the fixed source: buggy=0, clean=8 (or the expected count for the new
      version — verify against the actual source, not the old number).
- [ ] Copy the patch into `_local-build/wine-tkg-git/wine-tkg-userpatches/` (byte-identical).
- [ ] Update the GH action: `_custom_wine_source` commit, patch filename, name addon,
      artifact/release names, draft release name.
- [ ] Re-check `proton-warudo-v6-w11.diff` against the new Proton script (line numbers).
- [ ] Run the build (`yes | ./proton-tkg.sh`) and confirm exit 0 + "Wine build complete.".
- [ ] Commit and push the new patch + GH action changes (only after user confirmation).

---

## 5. Reference: the v6 patch (as of 2026-11-25)

- Base commit: `181a7f8f6fa9ad6e615bd0a243c6d0dfc5297802` (pinned by the GH action)
- Bleeding-edge submodule commit (if Option A): `4c5e47d409a8012da3c678f09650acef4a7a27a1`
- Patch file: `custom-proton/lina-fix-v6-bleeding-edge.mypatch` (573 lines, 22881 bytes)
- Fixed source byte-count: buggy=0, clean=8
- Build log: `_local-build/proton-tkg/build-lina-fix-v6.log` (267974 lines)
- Proton bleeding edge branch: `experimental_11.0` (head `7d2df865ff88ea89171d1fe4cd02ec98d4099ef5`, 2026-11-25)
- Proton 11.0 changelog: https://github.com/ValveSoftware/Proton/wiki/Changelog
