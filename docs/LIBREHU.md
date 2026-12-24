# KernelSU Next, 32-bit build for LibreHU

The official KernelSU Next app only exists for 64-bit processors (`arm64-v8a`, `x86_64`). This fork builds the same app
and the same `ksud` for `armeabi-v7a`, for the head units LibreHU supports with a 32-bit kernel.

| | |
|---|---|
| For | JCAC10003 (Autochips AC8227L, 32-bit, kernel 3.18) |
| Not for | UJC201 (AC8257, 64-bit): use the official KernelSU Next app |
| Package | `org.librehu.ksunext` (the official one is `com.rifsxd.ksunext`) |
| Needs | a LibreHU kernel for the AC8227L that carries the KernelSU driver; without it the app opens and says that KernelSU is not installed |
| Download | release `latest-dev` of this repository, or LibreHU Apps |

## What differs from upstream

- `userspace/ksud`: 32-bit ARM support (embedded files in `bin/arm`, `SIGSYS` handler, `timespec`).
- `bin/arm/busybox`: the file KernelSU Next itself shipped when it still built for `armeabi-v7a`
  (commit [`a081fc87`](https://github.com/KernelSU-Next/KernelSU-Next/commit/a081fc87), same git blob `aded8cfa`).
- `waitsys` and `bootctl` are not shipped for 32 bits. The emulated soft reboot therefore does not wait for the
  Android services to be gone; a real reboot is the safe choice.
- No LKM and no boot image patching on 32 bits: the driver is built into the kernel.
- The app looks for its updates in this repository, because the official releases have no 32-bit APK.
- `.github/workflows/librehu.yml` builds, checks and publishes the APK.

## Signature

The kernel recognises the manager app by its package name and by the certificate of its APK signature. The APK is signed
with the LibreHU apps key, **APK signature scheme v2 only**: the driver refuses an APK that also has a v3 block.
Someone who builds this fork with another key must also change `KSU_EXPECTED_SIZE` and `KSU_EXPECTED_HASH` in the kernel.

## Following upstream

`dev` follows the `dev` branch of [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next). Before merging, compare
`KERNEL_SU_UAPI_VERSION` in `uapi/supercall.h` with the kernel driver: both sides must have the same number (7 today).

## Credits

[KernelSU](https://github.com/tiann/KernelSU) (tiann and contributors),
[KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next) (rifsxd and contributors),
[rsuntk](https://github.com/rsuntk/KernelSU) and backslashxx for the 32-bit and old-kernel work this port learned from.
Licences unchanged: GPL-3.0, and GPL-2.0 for `kernel/`.
