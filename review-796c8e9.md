---
model: GPT-6.3 Astra
model_id: gpt-6.3-astra
reasoning_effort: high
reasoning_effort_value: null
generated: 2026-12-22
reviewed_commit: 796c8e9
source_review: null
---

# Review of 796c8e9 — Use native ZBM EFI names and static rEFInd boot entries

What this change does: Commit `796c8e9` gives release and recovery images fixed filenames, keeps one previous version of each, and replaces automatic rEFInd discovery with a static boot menu. It also detects Windows installations and restores the release configuration after recovery builds.

I assumed one administrator maintaining a single machine, potentially with multiple disks and Windows installed.

## Must fix

1. **The boot menu can be written to the wrong filesystem** ([Taskfile.yml:73–75](Taskfile.yml#L73-L75))
   - **What this is:** The task writes directly into `/boot/efi`.
   - **Problem:** When the EFI system partition is unmounted, `mkdir -p` creates directories on the root filesystem instead. This can happen during `full:install-release` because [generate-zbm unmounts partitions it mounted itself](https://docs.zfsbootmenu.org/en/v3.0.x/man/generate-zbm.5.html).
   - **Fix:** Check that `/boot/efi` is mounted before changing anything. Mount it if necessary and verify the release image exists.
   - **If we skip it:** Installation reports success while the actual boot menu remains unchanged.

2. **A failed disk scan silently removes Windows from the menu** ([Taskfile.yml:83–106](Taskfile.yml#L83-L106))
   - **What this is:** The task searches FAT partitions for Windows before replacing the boot menu.
   - **Problem:** I reproduced a failing `lsblk` command. The task returned success and wrote a manual-only menu without Windows. Failed mounts are also silently skipped.
   - **Fix:** Check that disk enumeration succeeds before processing its output. Stop on incomplete discovery and preserve the existing configuration until validation succeeds.
   - **If we skip it:** A temporary disk error can remove a working Windows boot option.

3. **Windows detection accepts files that the menu cannot boot** ([Taskfile.yml:96–100](Taskfile.yml#L96-L100))
   - **What this is:** The task searches four directory levels for any file named `bootmgfw.efi`.
   - **Problem:** I placed a copy at `/old/bootmgfw.efi`. The task accepted it and generated an entry pointing to `/EFI/Microsoft/Boot/bootmgfw.efi`, which did not exist.
   - **Fix:** Replace the recursive search with `[ -f "${mnt}/EFI/Microsoft/Boot/bootmgfw.efi" ]`. Validate the explicit partition override too.
   - **If we skip it:** Backups can produce broken entries or make a valid Windows installation appear ambiguous.

4. **Recovery can report success after losing the release configuration** ([Taskfile.yml:189–194](Taskfile.yml#L189-L194))
   - **What this is:** The recovery task temporarily replaces the system-wide build configuration, then restores it using `defer`.
   - **Problem:** I simulated a failed copy during restoration using Task 3.53.1. The task exited successfully with an empty dracut configuration directory and missing hooks.
   - **Fix:** Keep the release configuration installed and pass the recovery configuration directory directly through [generate-zbm’s `--confd` option](https://docs.zfsbootmenu.org/en/v3.0.x/man/generate-zbm.8.html), excluding any container-generated configuration.
   - **If we skip it:** The next release build can silently lose its FIDO2 module and unlock hook.

5. **The documented container recovery build lacks its SSH dependencies** ([README.md:235–243](README.md#L235-L243))
   - **What this is:** The new example switches to the recovery configuration and builds the recovery image.
   - **Problem:** The [builder configuration](zfsbootmenu/zbm-builder.conf#L12-L22) leaves Dropbear installation commented out. It also lacks the SSH module, host keys, authorized keys and network configuration required by [recovery.conf](zfsbootmenu/recovery.conf.d/recovery.conf#L17-L25).
   - **Fix:** Document the required packages and mounts before presenting the recovery command, or remove that example until supported.
   - **If we skip it:** Following the instructions cannot reliably produce the advertised SSH recovery image.

## Should fix

6. **The first container command breaks configuration selection on a fresh checkout** ([README.md:17–27](README.md#L17-L27))
   - **What this is:** The example runs the builder before creating the configuration symlink.
   - **Problem:** I reproduced this with a simulated container runtime. The [builder](zfsbootmenu/zbm-builder.sh#L262-L264) creates a real `dracut.conf.d` directory, so the subsequent `ln -sfn` creates a link inside it.
   - **Fix:** Delete the first build command. Select the configuration before running either builder image.
   - **If we skip it:** The build can omit the configuration that enables FIDO2.

7. **Boot configuration changes have no committed regression tests** ([Taskfile.yml:69–150](Taskfile.yml#L69-L150))
   - **What this is:** The change adds disk discovery, configuration replacement and recovery cleanup.
   - **Problem:** The repository contains no automated tests for these paths. Several failure cases above were reproducible without privileged access.
   - **Fix:** Add one shell test using temporary directories and simulated disk commands. Cover zero, one and multiple Windows installations, failed discovery and failed recovery builds.
   - **If we skip it:** Future changes can break boot configuration without warning.

## Nice to have

8. **The Windows icon is loaded from the wrong partition** ([Taskfile.yml:122–125](Taskfile.yml#L122-L125))
   - **What this is:** The Windows menu entry specifies a partition followed by an icon path.
   - **Problem:** [rEFInd applies `volume` to subsequent file references](https://sources.debian.org/data/main/r/refind/0.13.2-1/docs/refind/configfile.html). On a separate Windows disk, the rEFInd icon directory will normally be absent.
   - **Fix:** Move the `icon` line above `volume`.
   - **If we skip it:** Windows may display a fallback icon.

## Verification

The native EFI filenames and backup naming match upstream ZFSBootMenu behavior. Both successful and failed recovery builds restored the release configuration when the restoration itself succeeded.

I ran the Taskfile against isolated temporary directories with simulated system commands. The working tree remained clean during the review.

**Verdict: Fix 1–5 first.**

**Lean: −1 line possible** by removing the premature container build command, with further simplification available through `--confd`.

**Not checked:** Actual EFI generation, Secure Boot signatures, physical firmware booting and SSH recovery on real hardware.
