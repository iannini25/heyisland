# HeyIsland for Windows: plan

Status: **plan, waiting for approval.** Tracking issue: #15. Branch: `windows`.

Goal: every feature HeyIsland has on Linux works on Windows 10 and 11 (64-bit), with the same privacy rules, and Linux keeps working exactly as it does today. One codebase, one repo.

## 1. What carries over unchanged

These parts are plain Python. Every dependency has a Windows wheel for Python 3.12; this was checked by resolving `requirements.txt` and openWakeWord for `win_amd64`.

- Wake word (openWakeWord, ONNX), speech detection (Silero VAD), speech-to-text (faster-whisper on the CPU), microphone and sounds (sounddevice).
- Triggers, the command parser, the catalog, Groq answers and web search, page reading, the phone link (Telegram), reminders, notes, the file search logic, yt-dlp.

## 2. Feature by feature

Every catalog feature, what it uses on Linux, what replaces it on Windows, and whether it ships in Windows v1.

| # | Feature | Linux today | Windows | v1 |
|---|---|---|---|---|
| 1 | Music and video | `playerctl` | Windows media session API (SMTC, `winrt`): explicit play, pause, next, previous, seek. The media key alone is a toggle, so it is not used for "pause". | yes |
| 1b | Volume and mute | `pactl` | Core Audio (`pycaw`) | yes |
| 2 | Browser and YouTube | `xdotool` keys, `xdg-open` | `SendInput` keys, default browser | yes |
| 3 | Apps and windows | `gtk-launch`, `xdg-open`, `wmctrl` | Start-menu shortcuts and `os.startfile` to open; window list (`EnumWindows`) to switch, with a workaround for Windows' focus lock; `WM_CLOSE` to close | yes |
| 4 | Questions and live answers | Python only | same | yes |
| 5 | Selected text | Ctrl+C with `xdotool`, `xclip` | Ctrl+C with `SendInput`, Windows clipboard, original clipboard restored | yes |
| 6 | Questions about your screen | `scrot` | `mss`; active window from `GetForegroundWindow`, DPI-aware | yes |
| 7 | Read a web page | keys and clipboard | same, through the Windows backend | yes |
| 8 | Find and open files | `xdg-open` | `os.startfile`; folders found through Windows' known folders (works when OneDrive moves Documents) | yes |
| 9 | Clipboard history | `xclip` watcher | Windows clipboard, watched cheaply with `GetClipboardSequenceNumber` | yes |
| 10 | Routines | open and close apps; do-not-disturb with `xfconf-query` | open and close apps. Windows has no public API for Focus/Do not disturb, so that one step says "not available on Windows" instead of failing | yes, minus do-not-disturb |
| 11 | Build and test | `bash -lc` | `cmd /c` (and `mvnw.cmd`, `npm.cmd`); timeout stops the whole process tree (`psutil`) | yes |
| 12 | App helper (ports) | `ss`, `kill` | `psutil` connections and process tree. Processes of other users or run as administrator may not be visible; the answer says so | yes |
| 13 | Git helper | `git` | Git for Windows (checked at start; a clear message if missing) | yes |
| 14 | Reminders and timers | threads, `notify-send` | threads, Windows notifications from the tray | yes |
| 15 | Notes | files, `xdg-open` | files, `os.startfile` | yes |
| 16 | Send to your phone | Thunar or Nautilus selection, screenshot folder, compose box (GTK) | File Explorer selection (Shell COM), Windows screenshots (Win+Shift+S clipboard image and `Pictures\Screenshots`), compose box (Qt) | yes |
| 17 | Receive from your phone | Telegram, `xclip`, `xdg-open` | Telegram, Windows clipboard, `os.startfile` | yes |
| 18 | HeyIsland itself | `start.sh`, `stop.sh`, `toggle.py` | the same commands in Python, started with `pythonw` (no console window) | yes |

The catalog gets a per-feature platform field, so the Windows app never shows something that doesn't work there.

## 3. The desktop parts

| Part | Linux today | Windows |
|---|---|---|
| Island | GTK + cairo, transparent window above the panel clock | Qt (PySide6): frameless, per-pixel transparent, always on top, no taskbar button, click-through, **never takes focus** (Ctrl+C features depend on that). Placed above the clock using the taskbar position (`SHAppBarMessage`); handles taskbar on any edge, auto-hide, several monitors and 125–150 % scaling. Same drawing, sizes and spring as `island.py`. |
| App window, settings, compose box | GTK | Qt, same pages, same keyboard shortcuts, accessible names on every control |
| Tray icon | `XApp.StatusIcon` | `QSystemTrayIcon` |
| On/off shortcut | Super+J through Xfce | `RegisterHotKey`. Most Win+letter keys are taken by Windows, so the default is **Ctrl+Alt+J**, configurable; if Windows refuses the key, the app says so |
| Messages between engine, island and app | Unix datagram socket | Windows doesn't support those; one small helper that uses a localhost-only socket on Windows and keeps the Unix socket on Linux |
| Settings and secrets | `~/.config/heyisland`, `chmod 600` | `%APPDATA%\HeyIsland`; secrets file readable only by the user (Windows file permissions) |
| Start at login | autostart file | shortcut in the Startup folder |
| Install | `install.sh` | `install.ps1`, user-level (no administrator), with how to run it under the default PowerShell policy |
| Python | system Python for GTK, a venv for the engine | one venv, `sys.executable` everywhere (no hard-coded `/usr/bin/python3`) |

## 4. Windows traps to fix first (on Linux, before any Windows code)

- **Text encoding.** About 40 file reads and writes use the system default encoding, which is not UTF-8 on Windows. `Messages.md` (✅), spoken text and file names would crash or garble. Every one gets `encoding="utf-8"`, and ruff's unspecified-encoding rule makes new ones fail CI.
- **Process control.** `os.killpg`, `start_new_session` and signals are Unix-only. One helper starts and stops process trees on both systems.
- **File names from the phone.** Windows refuses names like `CON`, `NUL`, `COM1`, and trailing dots or spaces. `safe_name` handles them on both systems (cheap, tested).
- **Paths.** One function for the settings folder; no `/tmp` or `/proc` outside Linux-only code.
- **No module named `platform`** (it would hide Python's own). The new package is `desktop/` with `linux.py` and `windows.py`.

## 5. How we know it works

I build on Linux and can't run Windows myself, so there are three levels of checking:

1. **Dependencies:** every package resolves to a Windows wheel for Python 3.12 (done).
2. **CI on `windows-latest`:** all tests, an import check of every module, and the Windows backend against fakes. This catches crashes, encoding and path mistakes. It can't test the microphone, the taskbar, focus or the tray.
3. **A checklist on a real Windows PC:** every feature in section 2, said out loud, on Windows 10 or 11, at 100 % and 150 % scaling. Only this level lets us say "it works on Windows."

## 6. Phases

Each phase ends with all tests green and Linux checked on a real laptop.

0. Plan and approval (this file).
1. **Refactor on Linux:** every system call behind `desktop/linux.py`, the encoding fixes, process helper, settings-folder function, message helper, `sys.executable`, catalog platform field. Nothing changes for Linux users. Merged to `main` early, so the branches don't drift.
2. **Windows CI job** and the import check.
3. **Windows engine backend:** media, volume, keys, clipboard, apps and windows, screenshots, ports and processes, notifications, file manager selection.
4. **Windows island, tray and shortcut.**
5. **Windows app, settings and compose box.**
6. **`install.ps1`**, a Windows section in the README and docs, `app-guide.md` notes.
7. **Real-PC checklist**, fixes, then a pull request to `main`, release 0.4.0, and update the film, the LinkedIn post and #15.

## 7. Known limits on Windows (said in the README, not hidden)

- Keys can't be sent to windows running as administrator (Windows blocks this).
- Do-not-disturb in routines is Linux-only.
- The Qt runtime adds about 100 MB to the install.
