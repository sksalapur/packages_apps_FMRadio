# `packages/apps/FMRadio` — VoltageOS 17 Fork (`camellia`)

Forked from [VoltageOS/packages_apps_FMRadio](https://github.com/VoltageOS/packages_apps_FMRadio) (`17`) for Xiaomi `camellia` (MT6833 / MT6631/6635 FM).

## Changes on `voltage-17`

- `4b52870` — `camellia: apply fmradio_rds_lp64_struct`: Applies [cristidclxvi/android_device_xiaomi_camellia](https://github.com/cristidclxvi/android_device_xiaomi_camellia) `patches/fmradio_rds_lp64_struct.patch`, fixing the LP64 `sizeof(RDSData_Struct)` mismatch in `jni/fmr/fm.h` (`unsigned long` vs kernel `unsigned int`, 824 vs 688 bytes) so RDS reads succeed on 64-bit builds.

## Credits

- **[LineageOS](https://github.com/LineageOS)** & **[VoltageOS](https://github.com/VoltageOS)** — FMRadio app and JNI.
- **[cristidclxvi](https://github.com/cristidclxvi)** — `fmradio_rds_lp64_struct.patch` kernel/userspace ABI diagnosis and fix.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 (`voltage-17`) integration.
