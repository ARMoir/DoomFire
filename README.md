# DoomFire

A native C# / Windows Forms recreation of the classic PlayStation Doom / Doom 64 fire effect, originally written in 2019 as a programming exercise.

![Screenshot](DoomFire.gif)

## Origins

This project is a direct, largely line-by-line C# translation by Alex Moir of [PSX Doom / Doom 64 Firesky](https://codepen.io/svkaiser/pen/xXmOvY), published by Samuel Villarreal (Kaiser / svkaiser) on CodePen on October 17, 2017. It is not an independently invented fire algorithm.

The port retains the original fire propagation logic, indexed pixel buffer and 37-color palette, while adapting the browser-specific drawing and animation code to Windows Forms.

| JavaScript original | C# port |
| --- | --- |
| `drawPixel()` | `DrawPixel()` using `Bitmap.SetPixel` |
| `spreadFire()` | `SpreadFire()` |
| `doFire()` | `DoFire()` |
| `start()` | Form constructor and initialization |
| CreateJS ticker / `tick()` | Windows Forms timer / `Ticker_Tick()` |
| HTML canvas | Bitmap displayed in a PictureBox |
| 64 × 128 simulation | 256 × 128 simulation |

Further technical background: [How DOOM fire was done](https://fabiensanglard.net/doom_fire_psx/) by Fabien Sanglard.

## Downloads

The original C# implementation was preserved during the December 2026 migration from .NET Framework 4.7.2 to .NET 10. The application remains Windows Forms.

Download a self-contained Windows x64, x86 or ARM64 build from the [rolling release](https://github.com/ARMoir/DoomFire/releases/tag/rolling), extract the entire archive and run `DoomFire.exe`. No separate .NET installation is necessary.

To build from source on Windows with the .NET 10 SDK:

```sh
dotnet build DoomFire/DoomFire.csproj -c Release
```

The [pre-ai branch](https://github.com/ARMoir/DoomFire/tree/pre-ai) preserves the original project before modernization.

## License and attribution

The public CodePen source is MIT-licensed under [CodePen's licensing policy](https://blog.codepen.io/docs/pens/licensing/). The C# translation and original project contributions are distributed under the MIT license, preserving the upstream attribution. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

DOOM and Doom 64 are third-party game names. This independent demonstration is not affiliated with or endorsed by their rights holders and does not grant rights to their trademarks or other third-party intellectual property.
