# GemHotkey

Hands-free voice dictation and read-aloud keyboard and mouse shortcuts for Google Gemini on Windows. Works in both the Gemini Windows desktop app and browser tabs (`gemini.google.com`).

GemHotkey runs quietly in your Windows system tray with a dark-themed menu, letting you trigger Gemini's microphone or listen to the latest response with a single key or mouse button.

## Features

- **Works in Both the Gemini App and Web:** Active whenever the current window title contains "Gemini" (covers the Gemini desktop app as well as Chrome, Edge, Brave, or Firefox tabs).
- **Read Aloud (`F8` default):** Scrolls to Gemini's newest response, opens its action menu, and starts **Listen** playback.
- **Toggle Mic Dictation (`F9` default):** Starts or stops Gemini's microphone input from anywhere in the active Gemini window.
- **Enter-to-Send During Dictation:** Pressing `Enter` while dictating stops the microphone first, waits for Gemini to finish transcribing, and then sends `Enter` once to submit your prompt.
- **Custom Key and Mouse Bindings:** Rebind Listen and Mic triggers to `F1`-`F12`, `Insert`, `Home`, `End`, `PgUp`, `PgDn`, `Pause`, or mouse buttons (`XButton1`, `XButton2`, `MButton`).
- **Dark Tray Menu and Startup Option:** Includes a dark `#0F1423` settings window, silent GitHub update check, Pause/Resume toggle, one-click Reset to Defaults, and a **Start GemHotkey with Windows** checkbox.

## Quick Start

1. Download `GemHotkey.exe` from the [Releases](https://github.com/HShadowKI/GemHotkey/releases) page.
2. Double-click `GemHotkey.exe` to launch it (look for the GemHotkey icon in your system tray).
3. Open the Google Gemini app or `gemini.google.com` in your browser and use the default shortcuts:
   - `F9`: Start or stop microphone dictation
   - `Enter` (while recording): Stop dictation and submit your prompt once transcription finishes
   - `F8`: Read the newest Gemini response aloud

**Note on Windows SmartScreen:** Because GemHotkey is an independent open-source build without a paid code-signing certificate, Windows may show *"Windows protected your PC"* on first launch. Click **More info > Run anyway** to start the app.

## Customizing Hotkeys and Startup

Right-click (or left-click) the GemHotkey icon in the system tray:

- **Change Hotkeys...**: Pick custom keyboard keys or mouse buttons, and toggle **Start GemHotkey with Windows**.
- **Pause / Resume Hotkeys**: Temporarily disable shortcuts without closing the app.
- **Reset to Defaults (F8 / F9)**: Restore default bindings immediately.
- **Reload / Exit**: Restart or close GemHotkey.

Settings are saved next to the executable in `gemhotkey.ini`.

## Bug Reports

Gemini occasionally updates its web/app layout. If a shortcut stops finding a button or you run into an issue, open **Change Hotkeys... -> View Log** to copy the in-memory diagnostic log, then open a report on [GitHub Issues](https://github.com/HShadowKI/GemHotkey/issues) and mention whether you were using the desktop app or a browser.

## Support

GemHotkey is free and open-source. If it saves you time, you can support development here:

- Ko-fi: https://ko-fi.com/hshadowki
- UPI (Razorpay): https://rzp.io/l/gemhotkey

## License

MIT License (c) 2026 [HShadowKI](https://github.com/HShadowKI). See [LICENSE](LICENSE) for details.
