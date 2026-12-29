# PariCPU

English · [Русский](README.ru.md) · [עברית](README.he.md)

**CPU and GPU temperatures beside the Windows clock.** Hover for the model and current reading. Right-click either icon to change the refresh interval, switch to a thinner frame, choose a GPU or hide its indicator.

![Enlarged tray icons at 45, 68 and 86 degrees Celsius](docs/tray.svg)

The **CPU** has a solid frame. The **GPU** has three color bands. The dominant color changes with temperature. The colors are display preferences, not hardware safety limits.

## [Download 3.0 Alpha 1 for Windows x64](https://github.com/PariPariKai/PariCPU/releases/tag/v3.0.0-alpha.1)

1. In **Assets**, download `PariCPU-3.0-alpha1-x64-Setup.exe` (3.45 MiB). Exit PariCPU 2 first. The versions install side by side.
2. Run the installer as an administrator. It includes [PawnIO 2.2.0](https://github.com/namazso/PawnIO.Setup/releases/tag/2.2.0) for CPU sensors and installs or updates it when needed. No separate download or .NET runtime is required.
3. Optionally enable start at sign-in for the administrator account. A manual launch can prompt for administrator rights.
4. Check the hidden icons next to the clock if the readings are missing. A pair of dashes means no data. Right-click to see CPU diagnostics.

**Test build.** The PariCPU installer is unsigned. Windows may show an unknown publisher. The bundled PawnIO installer has its own signature. The tray and a GeForce RTX 4070 Ti SUPER reading have been tested. Clean installation and elevated CPU readings still need verification.

## Compatibility

- Windows 10 and 11 x64. The interface follows the Windows display language in English, Russian or Hebrew.
- CPU support targets AMD Ryzen and Intel processors with a package temperature sensor. Hardware support varies.
- GPU temperature requires a display driver that reports it through Windows.
- Remove PariCPU in **Settings → Apps**. The shared PawnIO driver stays installed. Remove it separately only if other software no longer needs it.

Built by **PariPariKai** in Rust. This repository hosts documentation and binary releases. The automatic source archives contain this documentation. PariCPU is closed source. Third-party components retain their own licenses. See the installed `Licenses` folder for notices and third-party sources.
