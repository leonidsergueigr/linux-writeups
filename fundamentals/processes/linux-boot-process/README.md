# Linux Boot Process: From Firmware to systemd (PID 1)
![Linux Boot Process](diagram.svg)

## Context

This write-up explores how a Linux system boots from hardware power-on
to the initialization of user space via systemd.

The goal is to understand the full execution chain, not just memorize steps.

---

## 1. Overview

Linux boot is a sequence of staged transitions:

Hardware → Firmware → Bootloader → Kernel → User space

---

## 2. Firmware (BIOS / UEFI)

When the machine powers on, the firmware starts first.

It performs:
- Hardware initialization
- Power-On Self Test (POST)
- Detection of CPU, RAM, and storage devices

Then it loads the bootloader:

- BIOS: loads from MBR (Master Boot Record)
- UEFI: loads `.efi` file from EFI System Partition (ESP)

---

## 3. Bootloader (GRUB)

GRUB is responsible for:
- Presenting boot options
- Loading the Linux kernel (`vmlinuz`)
- Loading the initramfs
- Passing control to the kernel

At this point, the CPU execution is handed to Linux.

---

## 4. Kernel + initramfs

The Linux kernel decompresses into memory and takes control of the system.

However, it cannot immediately access the root filesystem because storage drivers may not yet be available.

To solve this, initramfs is used:
- Temporary root filesystem in RAM
- Contains essential drivers and scripts

It allows the kernel to:
- Detect storage devices
- Mount the real root filesystem
- Switch from initramfs to real system root

---

## 5. User space and systemd (PID 1)

Once the root filesystem is mounted, the kernel starts the first user-space process:

`/sbin/init`

systemd is responsible for:
- Starting system services
- Managing dependencies
- Controlling system states (targets)

Examples of targets:
- multi-user.target (text mode system)
- graphical.target (desktop environment)

systemd remains the parent of all processes in user space.

---

## 6. Boot completion

Once systemd has started all required services:
- login manager is launched
- system is ready for user interaction

This marks the transition from kernel initialization to operational system.

---

## Common failure points

- GRUB misconfiguration → system does not boot
- Kernel panic → hardware or driver issue
- Broken initramfs → root filesystem not found
- systemd service failure → system boots but no login

---

## Why this matters

Understanding the boot process is essential for:
- debugging boot failures
- diagnosing systemd service issues
- understanding kernel vs user space responsibilities
- working with servers and cloud systems

---

## Key takeaway

Linux boot is not a single event, but a layered chain of responsibility:

Each stage prepares the environment for the next one.

## References

- https://wiki.archlinux.org/title/Boot_process
- https://www.gnu.org/software/grub/manual/grub/grub.html
- https://www.freedesktop.org/wiki/Software/systemd/
