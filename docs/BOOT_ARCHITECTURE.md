# Boot architecture (reference: VORTEX 1.0-beta12, read-only analysis)

- Installer: recovery (OrangeFox/TWRP), `update-binary` + `magiskboot`.
  Writes `boot` and `dtbo` via `dd`; **no vbmeta/AVB patch** on sweet.
- `parchear.sh` unpacks the ROM's `boot.img`, renames ROM `/init` → `/init.vx-real`,
  injects `vortex/` (vendor `.ko`, firmware, `busybox`, `rt/` scripts), replaces
  `kernel`, `dtb`, `cmdline`, compresses ramdisk to gzip when needed, enforces
  ramdisk ≤ 31 MB, repacks.
- Custom `/init` (busybox sh) waits for 6 UFS LUNs, reads pstore/ramoops,
  insmods vendor drivers, copies `rt/` to `/dev/.vxrt` (devtmpfs), then
  `exec /init.vx-real`.
- Kernel executes `vortex/rt/run.sh` as root (`CONFIG_KSU_VORTEX_RT`) at
  post-fs-data / services with cgroup escape (`setsid -w`).
- Auto backup: `/sdcard/VORTEX-618/respaldo/{boot-original.img,dtbo-original.img}`.
- Kernel: `6.18.68-android17-6-VORTEX-1.0-beta12`, Android clang 22.0.2 (r596125),
  `CONFIG_MODVERSIONS=y`; 30 vendor `.ko` with matching vermagic.
- HyperOS 4.0.100.1 needs `androidboot.selinux=permissive` (kept if ROM asks).
- SIM 2 audio: DT `voicemmode2-dai-link`, `VoiceMMode2` (pcm 13),
  `dts/sweet-voz-sim2.dtso`.
