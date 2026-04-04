# Phoenix OS Boot Troubleshooting Guide

## Problem: Black Screen with Blinking Cursor After Phoenix OS Boot

The black screen with a blinking `_` cursor after selecting Phoenix OS in GRUB means the OS is **stuck very early in the boot process** (kernel or graphics initialization failure). This is **not** a password or lock screen issue.

---

## Step 1: Fix via GRUB Boot Parameters (Try First)

1. Reboot your PC and open the **GRUB menu**.
2. Highlight **Phoenix OS** and press **`e`** to edit the boot entry.
3. Find the line starting with `linux` and add parameters at the **end of that line**.
4. Press **F10** or **Ctrl+X** to boot with the new parameters.

Try each set of parameters **one at a time**:

| Try # | Parameters to Add          | Use Case                              |
|--------|----------------------------|---------------------------------------|
| 1      | `nomodeset xforcevesa`     | Most common fix for graphics issues   |
| 2      | `nomodeset HWACCEL=0`      | For hardware acceleration problems    |
| 3      | `acpi=off`                 | For ACPI/power management conflicts   |
| 4      | `noapic`                   | For interrupt controller issues       |
| 5      | `nomodeset acpi=off noapic`| Combined fix for stubborn systems     |

If one of these successfully boots Phoenix OS, you can **make it permanent** by editing `/etc/default/grub` and running `update-grub`.

---

## Step 2: BIOS/UEFI Settings

If GRUB parameter changes do not help, check and adjust your BIOS/UEFI settings:

- **Disable Secure Boot** — Phoenix OS kernels are not signed for Secure Boot.
- **Set SATA mode to AHCI** — IDE/RAID mode can cause storage detection failures.
- **Consistent boot mode** — If Windows is installed in **UEFI** mode, install Phoenix OS in UEFI mode too. Do **not** mix Legacy BIOS and UEFI.
- **Disable Fast Boot** in BIOS (can interfere with dual-boot).

---

## Step 3: Reinstall Phoenix OS

If GRUB parameters and BIOS settings do not resolve the issue:

1. Boot into Windows and **remove the existing Phoenix OS entry** from the boot manager (use `bcdedit` or `EasyBCD`).
2. Download the latest Phoenix OS installer.
3. During installation:
   - Choose a **dedicated partition**.
   - Format it as **ext4** (not NTFS or FAT32).
   - Install the **GRUB2** bootloader.
   - Use **UEFI installation** if your system uses UEFI.
4. After installation, test with `nomodeset` boot parameter first.

---

## Step 4: Switch to a More Compatible Android-x86 Distribution

If Phoenix OS consistently fails on your hardware, try a more compatible alternative:

| OS             | Download                            | Notes                                      |
|----------------|-------------------------------------|--------------------------------------------|
| **Bliss OS**   | https://blissos.org                 | Best hardware support, active development  |
| **PrimeOS**    | https://primeos.in                  | Gaming-focused, good compatibility         |
| **Android-x86**| https://www.android-x86.org        | Official Android-x86 project, most stable |

### Installation Steps for Alternative OS

1. Download the ISO for the alternative OS.
2. Create a bootable USB using **Rufus** (Windows) or **balenaEtcher**.
3. Boot from USB and choose **Install to hard disk**.
4. Select a partition, format as **ext4**, and install **GRUB**.
5. On first boot, temporarily add `nomodeset` to the boot entry (press `e` in GRUB).
6. If it boots successfully, make `nomodeset` permanent in the GRUB configuration.

---

## Diagnostic: Why Does This Happen?

| Cause                         | Symptom                                      |
|-------------------------------|----------------------------------------------|
| Incompatible GPU driver       | Black screen immediately after GRUB          |
| Secure Boot enabled           | Boot stops at GRUB or immediately after      |
| UEFI/Legacy mode mismatch     | OS not found or boot loop                    |
| Corrupted installation files  | Random boot failures, filesystem errors      |
| Unsupported hardware (GPU/CPU)| Permanent black screen regardless of params  |

---

## Quick Reference: GRUB Edit Commands

```
# In GRUB edit mode (press 'e' on the entry):
# Find the linux line, go to end of line, add parameters:

linux /boot/vmlinuz ... quiet nomodeset xforcevesa

# Press F10 or Ctrl+X to boot
# Press Escape to cancel and return to GRUB menu
```

---

## Still Not Working?

If **all** boot parameters fail and the alternative OS also has issues, the most likely cause is that your **GPU or firmware actively blocks Android-x86 kernel initialization** on your specific machine model. In this case:

- Check if your GPU model has known Android-x86 compatibility issues.
- Consider running Android in a **virtual machine** (e.g., using VirtualBox or BlueStacks) as an alternative.
- Report the issue with your exact hardware specs to the Phoenix OS or Android-x86 community forums.
