---
model: Claude Opus 5.5
model_id: claude-opus-5-5
reasoning_effort: high
reasoning_effort_value: 15
generated: 2026-12-22
reviewed_commit: 796c8e9
source_review: review-796c8e9.md
---

# Revised review of 796c8e9 — critical assessment of `review-796c8e9.md`

Scope: every finding in [review-796c8e9.md](review-796c8e9.md) was checked against the code at `9631505` and against the upstream documentation or source. The original file is unchanged.

## How the findings were verified

| Claim | Evidence |
|---|---|
| A failing `defer` does not fail the task | Reproduced with Task 3.48.0: a deferred `task:` call that runs `false` → the task exits 0. Task source `runDeferred`: `"task: ignored error in deferred cmd"` (the error is only logged). |
| A failure inside `< <(lsblk …)` is ignored under `set -eu` | Reproduced in Task's built-in shell: the loop completes and the task exits 0. With `out="$(cmd)"` the task aborts with the command's exit status. Here-strings (`<<<`) work. |
| `preconditions` stop a task before its `cmds` run | Reproduced: the message is printed and the task exits non-zero. |
| generate-zbm mounts `BootMountPoint` when needed and unmounts it only if it mounted it | [generate-zbm(5)](https://docs.zfsbootmenu.org/en/v3.0.x/man/generate-zbm.5.html): "if generate-zbm does the mounting, will unmount this filesystem on exit". |
| `EFI.Versions: false` creates `<prefix>.EFI` plus a single `<prefix>-backup.EFI`, and each build overwrites the backup | generate-zbm(5) says it "will keep exactly one backup copy"; v3.0.1 source: `rename($efi_target, $efi_backup)`. |
| `--confd` replaces `DracutConfDir` for one run | [generate-zbm(8)](https://docs.zfsbootmenu.org/en/v3.0.x/man/generate-zbm.8.html): "`--confd\|-C` … supersedes *Global.DracutConfDir*". |
| The host hook root defaults to `/etc/zfsbootmenu/hooks` | [zfsbootmenu(7)](https://docs.zfsbootmenu.org/en/v3.0.x/man/zfsbootmenu.7.html): "When unspecified, a default of /etc/zfsbootmenu/hooks is assumed." |
| rEFInd `volume` accepts a partition GUID and changes where later `icon`/`loader` paths are read from | [rEFInd configfile](https://www.rodsbooks.com/refind/configfile.html): "Sets the volume that's used for subsequent file accesses (by icon and loader…" |
| README: running the builder before `ln -sfn` creates the link inside a real directory | Reproduced in the scratch directory: `dracut.conf.d/` became a real directory holding `user_hooks.conf` and a `release.conf.d` symlink. |
| Container builds never write to the real ESP | [zbm-builder.conf:7](zfsbootmenu/zbm-builder.conf#L7) binds `./output-efi` to the image directory. |

**Most important context the original review missed:** container builds write to `./output-efi`, not to the ESP. A broken container build therefore cannot break booting. This is why findings 5 and 6 drop in severity.

---

## Verdicts on the original findings

### 1. The boot menu can be written to an unmounted `/boot/efi`: **Revise** (High → **Low**)

- **Valid:** the mechanism is real. If generate-zbm mounted the ESP itself, it unmounts it on exit, and `initial-setup:configure-refind` then writes to `/boot/efi` on the root filesystem without reporting an error.
- **Overstated:**
  - On the documented setup, `/boot/efi` is an fstab mount that is always mounted, so this path is unusual.
  - `refind-install`, which runs first, already needs the ESP to be mounted.
- **Reject "mount it if necessary":** that duplicates generate-zbm's own logic (YAGNI).
- **Reject "verify the release image exists":** the README runs `configure-refind` before the first build ([README.md:201–233](README.md#L201-L233)), so this check would break the documented order.
- **Simplest fix:** use Task's built-in precondition. It needs no shell code:
  ```yaml
  preconditions:
    - sh: mountpoint -q /boot/efi
      msg: /boot/efi is not mounted
  ```

### 2. A failed disk scan silently removes Windows from the menu: **Revise** (High → **Low**)

- **Valid:**
  - Reproduced: a failure inside `< <(lsblk …)` is ignored.
  - A failed `mount` is silently skipped (`continue`).
- **Overstated:** `lsblk` hardly ever fails on a running system. The mount path is the more plausible trigger (for example a corrupt or unsupported vfat partition).
- **Reject "preserve the existing configuration until validation succeeds":** the script already writes `refind.conf` as its very last step. Once errors propagate, an aborted run leaves the old file untouched. A temp file plus `mv` adds nothing.
- **Simplest fix (net −3 lines):**
  - Read `lsblk` into a variable first: `devices="$(lsblk -nrpo PATH,FSTYPE,PARTUUID)"` … `done <<< "${devices}"`. This was verified to abort in Task's shell.
  - Remove the `if ! mount …; then rmdir; continue; fi` wrapper, so that a failed mount stops the task under `set -e`. `WINDOWS_ESP_PARTUUID` remains the documented bypass.

### 3. Windows detection accepts files the menu cannot boot: **Accept fix, Revise scope** (High → **Low**)

- **Overstated:** a `bootmgfw.efi` stored outside `EFI/Microsoft/Boot` is an artificial case.
- **Worth doing anyway:** the fix is *simpler* than the current code and makes the detection match exactly the path that the generated entry boots.
- **Fix:** `if [ -f "${mnt}/EFI/Microsoft/Boot/bootmgfw.efi" ]; then`. Name lookups on vfat ignore case, so `-iname` is not needed.
- **Reject "validate the explicit partition override":** `WINDOWS_ESP_PARTUUID` is a deliberate choice by the administrator. Checking it means mounting by PARTUUID, which adds more code than the risk justifies.

### 4. Recovery can report success after losing the release configuration: **Accept, Revise severity** (High → **Medium**)

- **Valid, reproduced:** an error during the deferred restore is ignored and the task exits 0.
- **Overstated:** the trigger is a `cp` from the repository into `/etc` failing after `rm -rf`, which is rare. In addition, the documented release flow (`task copy-release-config` → `task generate-zbm`, and `full:install-release`) copies the configuration again anyway.
- **Why it still matters:** the consequence is a boot image without FIDO2 unlock. The proposed fix also *removes* code.
- **Simplest fix (net −8 lines):**
  - The release configuration stays installed in `/etc`. This is the right default, because it is the configuration any later plain `generate-zbm` run will use.
  - Recovery overrides it for one run only:
    ```yaml
    generate-zbm-recovery:
      desc: Generate ZFSBootMenu recovery EFI (release config in /etc stays untouched)
      cmds:
        - rm -f zfsbootmenu/recovery.conf.d/user_hooks.conf   # see N1
        - generate-zbm --debug --prefix vmlinuz-recovery --confd zfsbootmenu/recovery.conf.d
    ```
  - Delete `copy-recovery-config` and the `defer`; nothing else references them.
  - `config.yaml` and the hooks are identical for both variants, and the hook root defaults to `/etc/zfsbootmenu/hooks`, so nothing else needs to be swapped.
  - Update the README comment at [README.md:231](README.md#L231) ("Restores the release dracut configuration…").

### 5. The documented container recovery build lacks its SSH dependencies: **Accept, Revise** (High → **Low**)

- **Valid:**
  - [zbm-builder.conf](zfsbootmenu/zbm-builder.conf#L13-L14) does not install Dropbear.
  - The configuration does not mount `60crypt-ssh`, the keys or `/etc/cmdline.d`.
  - Commit `d9574a6` already says "dropbear not tested!".
- **Overstated as "Must fix":** this is documentation only. The output goes to `./output-efi`, so there is no boot risk.
- **Reject "document the required packages and mounts":** that is new, untested feature work.
- **Simplest fix:** delete the two recovery lines at [README.md:241–243](README.md#L241-L243). The existing note at [README.md:26](README.md#L26) already says recovery needs extra mounts.

### 6. The first container command breaks configuration selection on a fresh checkout: **Accept** (Medium → **Low**)

- **Valid, reproduced:** [zbm-builder.sh:262](zfsbootmenu/zbm-builder.sh#L262) runs `mkdir -p dracut.conf.d`, and the later `ln -sfn` then creates the link inside that directory.
- **Context:** the issue predates this commit, but the commit edited this block. The impact is limited to `./output-efi`.
- **Fix:** delete [README.md:17](README.md#L17), so that `ln -sfn` runs before the only build command. Optionally drop the obsolete `-H` comment lines 18–23.

### 7. No committed regression tests: **Reject**

- This is a personal Taskfile for one machine. A harness of mocked `lsblk`/`findmnt`/`mount` shell scripts would be more code than the logic it tests, and it would itself need maintenance (YAGNI).
- The real risks (firmware, Secure Boot, ESP layout) cannot be simulated anyway.
- The fixes above make every failure loud, which is the cheaper safeguard. Use a manual check instead: `cat /boot/efi/EFI/refind/refind.conf` after running the task, plus one test boot.

### 8. The Windows icon is loaded from the wrong partition: **Accept** (Low)

- **Confirmed:** rEFInd documents that `volume` applies to the `icon` and `loader` lines that follow it.
- **Why it is real:** `os_win.png` is installed by `refind-install` into the rEFInd ESP, not the Windows ESP.
- **Fix:** move the `icon` line above `volume` (0 lines changed in net).

---

## Issues the original review missed

### N1. A stale container `user_hooks.conf` can leak into host builds: **Low** (pre-existing)

- **Mechanism:**
  - `zbm-builder.sh` writes `zfsbootmenu_hook_root=/build/hooks` into `zfsbootmenu/dracut.conf.d/user_hooks.conf`. That path is a symlink to the tracked `release.conf.d` or `recovery.conf.d`, and the file is gitignored, so it stays invisible.
  - `clean-old-configs` removes it only through whichever symlink is current ([Taskfile.yml:166](Taskfile.yml#L166)).
  - A leftover file in the *other* directory is copied to `/etc`, or passed through `--confd` after finding 4's fix. The host build then searches `/build/hooks`, which does not exist, and silently produces an image without the FIDO2 unlock hook.
- **Fix:**
  - Point the existing `rm -f` at the real directory: `rm -f zfsbootmenu/release.conf.d/user_hooks.conf`.
  - Add the matching line to the recovery task (shown in finding 4).
  - No new mechanism is needed.

### N2. The README Dropbear key names do not match `recovery.conf`: **Low** (pre-existing; affects the newly promoted `task generate-zbm-recovery`)

- **Mismatch:**
  - [README.md:217](README.md#L217) creates `dropbear_${keytype}_host_zbm_key` with `dropbearkey`, which writes no `.pub` file.
  - [recovery.conf:21–23](zfsbootmenu/recovery.conf.d/recovery.conf#L21-L23) expects `dropbear_${keytype}_host_key`.
  - [60crypt-ssh/module-setup.sh](60crypt-ssh/module-setup.sh) copies both `${key}` and `${key}.pub`.
- **Effect:** following the README makes the recovery build fail with "Cannot locate a system SSH … host key".
- **DRY fix:** replace the manual block with `task initial-setup:configure-dropbear`, which already uses the right names and creates the `.pub` files.

### N3. Only one backup is kept: **Informational** (intended design)

- With `Versions: false`, two builds in a row replace the last known-good image. For example, a build that boots badly followed by another rebuild leaves no good release image.
- The separate recovery image and the firmware menu (`showtools … firmware`) remain as fallbacks.
- **No code change.** Habit: boot-test a new release before rebuilding it.

### Considered and rejected: let rEFInd find Windows on its own (`scanfor manual,internal`)

- This would delete all the mount and scan code, but:
  - rEFInd skips only its *own* directory on its *own* volume. On ESPs mirrored by `syncbootpart` (which this repository ships), the extra copies of rEFInd and the ZBM images would appear as menu entries.
  - Removing them needs per-system `dont_scan_*` tuning, which can only be checked on the real hardware.
- The commit deliberately chose a static menu. Keep it.

### Nit (optional)

- `zbm-builder.conf` already passes `-- --debug`, so the README commands pass `--debug` twice. This is harmless. `-- --prefix vmlinuz-release` is enough.

---

## Summary

| # | Original | Revised | Verdict |
|---|---|---|---|
| 4 | Must fix | Medium | Accept (use `--confd`, delete the copy/defer logic) |
| 1 | Must fix | Low | Revise (`preconditions` only) |
| 2 | Must fix | Low | Revise (capture `lsblk` output; let a failed mount abort) |
| 3 | Must fix | Low | Accept fix / reject override validation |
| 5 | Must fix | Low | Revise (delete the README lines) |
| 6 | Should fix | Low | Accept |
| 8 | Nice to have | Low | Accept |
| 7 | Should fix | — | Reject |
| N1 | — | Low | New |
| N2 | — | Low | New |
| N3 | — | Info | No change |

**None of the findings is High or Critical.** Every confirmed failure needs an unusual precondition, and the "Previous release" and recovery entries remain as boot fallbacks.

## Implementation plan (only justified changes)

1. **Recovery build through `--confd`** (findings 4 and N1) in `Taskfile.yml`:
   - Replace the body of `generate-zbm-recovery` with the two commands shown in finding 4.
   - Delete `copy-recovery-config`.
   - In `clean-old-configs`, change the `rm -f` to `zfsbootmenu/release.conf.d/user_hooks.conf`.
   - Update the README comment at line 231.
2. **Harden `initial-setup:configure-refind`** (findings 1, 2, 3 and 8) in `Taskfile.yml`:
   - Add the `mountpoint -q /boot/efi` precondition.
   - Read `lsblk` into a variable and use a here-string.
   - Drop the mount `continue` wrapper.
   - Use an exact `[ -f …/EFI/Microsoft/Boot/bootmgfw.efi ]` test.
   - Move `icon` above `volume`.
3. **README fixes** (findings 5, 6 and N2):
   - Delete line 17.
   - Delete the container recovery lines 241–243.
   - Replace the manual Dropbear block with `task initial-setup:configure-dropbear`.
4. **Verify:**
   - Run `task --dry generate-zbm-recovery initial-setup:configure-refind`.
   - On the machine itself: run `task initial-setup:configure-refind`, read the generated `refind.conf`, then run `task generate-zbm-recovery` and check `lsinitrd /boot/efi/EFI/zbm/vmlinuz-recovery.EFI | grep -E 'luks-unlock|dropbear'`.
   - Do one test boot of each menu entry.

The net effect is fewer lines than today. No new files, tests or abstractions are added.
