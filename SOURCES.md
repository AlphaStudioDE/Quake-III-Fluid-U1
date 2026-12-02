# Engine and compatibility sources

| Component | Build input |
| --- | --- |
| vitaQuake III | [libretro/vitaquake3 at `61374f650f42`](https://github.com/libretro/vitaquake3/tree/61374f650f42c4f25c215ea1f8db992af162ada6) with the included U1 changes |
| GL4ES | [ptitSeb/gl4es at `8b1a3da5d233`](https://github.com/ptitSeb/gl4es/tree/8b1a3da5d2331d0f88b70be25963182d46eed857) |
| ioquake3 demo compatibility QVMs | [ioquake/ioq3 at `52088b9eae24`](https://github.com/ioquake/ioq3/tree/52088b9eae247d8e321c8dc1fb49a879652854f9) |

The LAB release ships these source trees and the U1 patch as a separate archive. License notices for the engine, graphics wrapper and demo accompany the USB build.

- Compile GL4ES and vitaQuake III for Linux AArch64, glibc 2.38 and Cortex-A53. The LAB build used Zig 0.15.2. Configure GL4ES with `NOX11=ON`, `NOEGL=ON`, `NO_LOADER=ON`, `NO_INIT_CONSTRUCTOR=ON`, `NO_GBM=ON` and `DEFAULT_ES=2`. Fluid provides the EGL context and GLES entry points.
- Apply `vitaquake3-u1.patch`, use the Unix target, set `COMPILE_ARCH=aarch64`, add the GL4ES include directory, and link against the resulting `libGL.so.1`, `libm`, and `libdl`.
- Use ioquake3’s CMake targets `cgameqvm_baseq3` and `qagameqvm_baseq3` to build the portable QVMs. The separate `demoq3/pak9-fluid-demo.pk3` contains those QVMs and ioquake3’s `code/game/inv.h` at `botfiles/inv.h`. The original demo `pak0.pk3` is unchanged.

The original demo content is © id Software. The unmodified demo archive comes from the original Linux demo installer. It carries the demo’s own terms in the USB release. [Original demo archive mirror](https://mirrors.lug.mtu.edu/idgames/idstuff/quake3/linux/)
