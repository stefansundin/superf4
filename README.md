# SuperF4

Kill programs instantly with `Ctrl+Alt+F4` on Windows. SuperF4 is a small
Win32 utility that terminates the process owning the foreground window, and
also provides an "xkill" style mode to click a window and kill it.

## Usage

- `Ctrl+Alt+F4` kills the foreground window's process.
- `Win+F4` (or middle-clicking the tray icon) enters xkill mode: the next
  left click kills the window under the cursor; right click or `Esc` cancels.
- Left-click or double-click the tray icon toggles SuperF4 on/off.
- Right-click the tray icon to open the options menu (elevate, autostart,
  TimerCheck, open ini, website, exit).

## Configuration

`SuperF4.ini` lives next to `SuperF4.exe`.

- `[General] TimerCheck`: when enabled, also checks `Ctrl+Alt+F4` with a
  timer, for applications that block low-level keyboard hooks.
- `[General] ProcessDenylist`: comma-separated, case-insensitive list of
  process image names that must never be killed (defaults to `explorer.exe`).
- `[Advanced] AlwaysElevate`: set to `1` to always request elevation.

## Building

Requires a mingw-w64 toolchain (`i686-w64-mingw32-*` and
`x86_64-w64-mingw32-*`) and NSIS:

```bash
bash build.sh release
```

This produces `bin/32/SuperF4.exe`, `bin/64/SuperF4.exe` and the installer
`bin/SuperF4-1.4.1.exe`. For a silent install run the installer with `/S`.

## License

GPL-3.0. See `LICENSE`.
