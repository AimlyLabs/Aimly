# Aimly

A lightweight, customizable crosshair overlay for Windows.

Aimly lets you create and edit custom crosshairs, choose colors and sizes, save multiple profiles, and display a crosshair overlay on your screen.

## Features

- Custom crosshair editor with pixel-level drawing
- Adjustable size, thickness, gap, dot, color, outline, and glow
- Multiple crosshair profiles and presets
- Keyboard shortcuts for toggling and switching crosshairs
- Import support for Aimly codes and Valorant crosshair codes
- Optional behavior to hide the overlay while the right mouse button is held

## Run

On Windows, run `Aimly.exe`.

> The executable in this repository is the prebuilt file supplied with the project. Review files before running software from the internet.

## Build from source

Requirements:

- Windows
- .NET 8 SDK

Build with:

```powershell
dotnet build Aimly.csproj -c Release
```

The application uses Windows Forms and Windows APIs, so it is intended for Windows and is not cross-platform.

## Keyboard shortcuts

- `F7` — switch to the next crosshair
- `F8` — show or hide the overlay
- `F9` — open or minimize the Aimly window

## Data and privacy

The source currently stores profiles locally in the user's `%AppData%\Aimly` folder. The supplied source file does not show network requests or online account functionality.

## License

No license has been specified yet. All rights remain with the author unless a license is added.
