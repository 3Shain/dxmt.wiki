# Sytem


The minimum requirement of OS version is **macOS 14 Sonoma**, and it's really recommended to use **macOS 15 Sequoia** for best experience.

# Device

All **Apple Silicon Macs** are supported.

**Intel Macs** with following GPUs are supported _experimentally_ <sup>1</sup> since v0.72:
- AMD 5000-series
- AMD 6000-series
- Intel UHD Graphics 630 <sup>2</sup>

<sup>1</sup> <sub>It won't be actively maintained （unless there are dedicated contributors) and is planned be dropped from upstream once macOS 28 is released.</sub>

<sup>2</sup> <sub>Metal driver of Intel iGPU is known to be glitchy, don't expect it to provide good gaming experience.</sub>

For unlisted GPUs, DXMT may work but it's still considered unsupported.

Hackintosh is not supported.

# Runtime

**Wine 8+** is required.

DXMT requires access to [certain APIs](https://github.com/3Shain/dxmt/blob/main/include/winemacdrv.h) from `winemac.so` (A Wine component for macOS driver). However, the symbols might be not visible if the compiler hide them by default. So you may have to patch Wine (by adding `__attribute__((visibility("default")))`) or avoid compiling with `-fvisibility=hidden`.

CrossOver that based on Wine 8+ and compiled from the source should work with DXMT as well.

Currently both 32-bit and 64-bit programs are supported.

