# Phoenix OS Black Screen / Boot Hang — Fix Guide

This guide covers the most reliable steps to resolve a **black screen or boot hang** after installing Phoenix OS (common symptom: stuck with cursor `_` and text like *"waiting for a command list"*).

---

## Why It Happens

Phoenix OS (Android-x86 based) fails at a very early boot stage — before the Android UI loads. Typical causes:

- GPU/graphics driver incompatibility (most common)
- BIOS/UEFI firmware conflict
- Secure Boot blocking the Android kernel
- SATA controller mode set to IDE instead of AHCI
- Mixed Legacy + UEFI boot mode

---

## Step 1 — Try Boot Parameters (Quick Fix)

1. Reboot and open the **GRUB menu** (hold `Shift` or `Esc` during POST).
2. Highlight **Phoenix OS** and press **`e`** to edit the boot entry.
3. Find the line starting with `linux` and **add parameters at the end** (before the `quiet` flag if present).
4. Press **F10** (or `Ctrl+X`) to boot with those parameters.

Try each set one at a time:

| Try # | Parameters to add              | When to use                          |
|-------|-------------------------------|--------------------------------------|
| 1     | `nomodeset xforcevesa`         | First attempt — disables GPU KMS     |
| 2     | `nomodeset HWACCEL=0`          | If #1 still gives black screen       |
| 3     | `nomodeset acpi=off`           | Older hardware / ACPI conflicts      |
| 4     | `nomodeset noapic`             | APIC/interrupt routing issues        |
| 5     | `nomodeset acpi=off noapic`    | Combine both for stubborn systems    |

> **If it boots with any of the above**, make it permanent by editing `/etc/default/grub` and running `update-grub`, or editing the relevant line in `/boot/grub/grub.cfg`.

---

## Step 2 — BIOS/UEFI Settings to Check

Enter BIOS/UEFI (usually `Del`, `F2`, or `F10` at startup) and verify:

| Setting         | Required value                  |
|----------------|---------------------------------|
| Secure Boot     | **Disabled**                    |
| SATA Mode       | **AHCI** (not IDE/RAID)         |
| Boot Mode       | **UEFI only** (preferred)       |
| Fast Boot       | Disabled (optional, helps)      |

> ⚠️ Do **not** mix UEFI and Legacy/CSM. If Windows is installed in UEFI mode, Phoenix OS must also be installed in UEFI mode.

---

## Step 3 — Reinstall Phoenix OS (Clean Attempt)

If boot parameters and BIOS settings did not help:

1. Boot into Windows and **remove the Phoenix OS GRUB entry** (use EasyBCD or `bcdedit` if on UEFI, or manually edit `grub.cfg`).
2. Delete the Phoenix OS partition using **Disk Management** or a live Linux tool (`gparted`).
3. Re-download a **fresh Phoenix OS ISO** from the official site.
4. Reinstall, choosing:
   - **Separate dedicated partition** (not alongside another OS's partition)
   - **ext4** as the partition format
   - **Install GRUB2** during setup
   - **UEFI install** if your system uses UEFI

---

## Step 4 — Switch to a More Compatible Android-x86 Distribution

If Phoenix OS continues to fail (especially on newer Intel/NVIDIA hardware), use a more compatible alternative:

| Distribution         | Download                                      | Notes                              |
|---------------------|-----------------------------------------------|------------------------------------|
| **Bliss OS**         | https://blissos.org                           | Best hardware compatibility        |
| **PrimeOS**          | https://www.primeos.in                        | Desktop-focused, good GPU support  |
| **Android-x86**      | https://www.android-x86.org                   | Official AOSP base, most stable    |

Installation procedure for alternatives:
1. Create a bootable USB using **Rufus** (Windows) or **Etcher**.
2. Boot from USB.
3. Install to a dedicated partition, format as **ext4**, install GRUB2.
4. On first boot, edit the GRUB entry and add `nomodeset` as a temporary test.
5. If it boots, remove `nomodeset` gradually to find the best config for your GPU.

---

## Quick Diagnosis Checklist

```
[ ] GRUB boot parameters tried (nomodeset, xforcevesa, HWACCEL=0, acpi=off, noapic)
[ ] Secure Boot disabled in BIOS
[ ] SATA set to AHCI
[ ] Single boot mode (UEFI only or Legacy only — not mixed)
[ ] Clean reinstall with ext4 + GRUB2
[ ] Tried alternate distro (Bliss OS / PrimeOS / Android-x86)
```

If all boxes are checked and still failing, the hardware (GPU/firmware) is likely incompatible with the Android-x86 kernel on that machine.

---

## Troubleshooting Notes

- The blinking cursor with **"waiting for a command list"** is a kernel/init stage hang — it is **not** a password or lock screen.
- Phoenix OS is based on older Android-x86 kernels that lack drivers for many newer Intel and NVIDIA graphics chips.
- On machines with **NVIDIA Optimus** (dual GPU), the discrete GPU often causes boot hangs; `nomodeset` is mandatory until proprietary drivers are configured.
