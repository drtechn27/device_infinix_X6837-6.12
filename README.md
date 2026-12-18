# device_infinix_X6837-6.12 (LineageOS 24.0 / Android 17 — Linux 6.12)

Fork/turunan dari `drtechn27/device_infinix_X6837@lineage-24.0` (`875c2939a3`) yang
diadaptasi untuk kernel **Linux 6.12** dan **`drtechn27/hardware_transsion`**.

## Perubahan Utama dibanding Baseline 5.10
- `init.mt6789.power.rc`: `reflex` -> `schedutil`, hapus `sched_pelt_multiplier` & `sched_*_ns` (EEVDF 6.12).
- `init.mt6789.rc`: hapus `sched_lib_name` & `sched_lib_mask_force`.
- `init.project.rc` & `sepolicy/vendor/file_contexts`: adaptasi `regulator-vibrator` (`/sys/devices/platform/soc/regulator_vibrator/leds/vibrator`) dengan `trigger transient` + regex `hal_sensors_default_exec` untuk `sensors-service.transsion`.
- `device.mk`: integrasi `hardware/transsion` (`android.hardware.lights-service.transsion` & `android.hardware.sensors-service.transsion`), tetap memakai `android.hardware.vibrator-service.mediatek`, tanpa `DSPVolumeSynchronizer`.
- `configs/vintf/framework_compatibility_matrix.xml`: hapus duplikasi `vendor.dolby.hardware.dms`.
- `configs/properties/vendor.prop`: `persist.vendor.kernel.version=6`.
- `BoardConfig.mk`: tetap memakai `KERNEL_PATH := $(DEVICE_PATH)-kernel` (dipetakan oleh `local_manifests-6.12` ke `drtechn27/device_infinix_X6837-kernel-6.12`).

> Lihat panduan lengkap di `https://github.com/drtechn27/local_manifests-6.12`.
