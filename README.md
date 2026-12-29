# Kujang X — GKI 6.18 (android17-6.18) for sweet (SM6150)

Fresh foundation for **Kujang X GKI 6.18**, separate from the daily-driver
4.14 kernel (`Kujang-Kernel/Kujang_Kernel_Sweet`).

- **Base**: Google GKI `android.googlesource.com/kernel/common` @ `android17-6.18-2026-12`
  (`6.18.39`, KMI `android17-6.18`), built with `gki_defconfig`.
- **Root**: KernelSU v3.3.2 GKI LKM `lkm-aarch64-android17-6.18_kernelsu.ko` (prebuilt/).
- **Boot architecture** (reference: VORTEX `1.0-beta12`, see `docs/BOOT_ARCHITECTURE.md`):
  recovery installer + magiskboot + ROM ramdisk preserved (`/init` → `/init.vx-real`),
  vendor `.ko` injected, `boot` + `dtbo` flashed directly, automatic backup.
- **Planned Kujang features**: ROCCET TCP default, daily-safe charge clamp,
  KProfiles / Vorpal / Moonbeam / Reflex (as GKI-compatible modules where possible).

## Status
| Phase | Status |
|---|---|
| GKI 6.18.39 build (Image.gz + Module.symvers) | in progress |
| KSU v3.3.2 GKI LKM ready | done |
| Recovery installer skeleton | done |
| Vendor modules for sweet (KGSL/SDE/DSP/IPA/WiFi/audio/camera) | **BLOCKER — must be built from source** |
| On-device boot | not started |

**Not flashable yet.** Do not flash anything from this repo.
