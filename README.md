# auto-py-to-exe (pywebview Edition)

A standalone desktop wrapper for **auto-py-to-exe** that runs its `Eel` web interface inside a native **pywebview** window—eliminating the need for Google Chrome or any external browser.

---

## Why This Project Exists

By default, `auto-py-to-exe` relies on `Eel` to launch a local web UI inside Google Chrome (or the system's default browser). On Windows systems where Chrome is not installed, this can be inconvenient.

This repository solves that by wrapping the official `auto-py-to-exe` source code with a custom `main.py` launcher that:
- Serves the `Eel` backend locally on a free dynamic port (`127.0.0.1:<port>`) with `mode=None` (preventing automatic browser launch).
- Renders the interface inside a dedicated **pywebview** desktop window.
- Applies a custom `icon.ico` across the built `.exe`, window title bar, and Windows taskbar.
- Fixes `config.temporary_directory` being `None` during conversion by automatically creating and assigning `<root>/.temp`.
- Includes `faulthandler` and flushed `[DEBUG]` logs for easy troubleshooting.

---

## Key Features

- **Chrome-Free Native Window:** Uses `pywebview` (Edge WebView2 on Windows) instead of requiring Google Chrome.
- **Custom Icon Branding:** Sets Windows `AppUserModelID` and passes `icon.ico` to `webview.start(icon=...)` so the icon appears properly in both the window title bar and the taskbar, as well as on the compiled `.exe`.
- **Automatic Local `.temp` Build Directory:** Prevents `TypeError: expected str, bytes or os.PathLike object, not NoneType` in `packaging.py` by initializing `<root>/.temp` before `Eel` starts.
- **Dynamic Port Allocation:** Automatically picks an available localhost port (`port=0`) to avoid port conflicts.
- **Built-in Debugging:** Enables `faulthandler` and unbuffered `[DEBUG]` output to catch silent exits or thread exceptions immediately.

---

## Project Structure

```text
auto-py-to-exe-webview/
├── auto_py_to_exe/        # Extracted source folder from official auto-py-to-exe (contains web/, ui.py, config.py, etc.)
├── main.py                # Custom Eel + pywebview launcher and .temp setup
├── icon.ico               # Custom icon for .exe, title bar, and taskbar
├── .temp/                 # Auto-created at runtime for temporary PyInstaller builds (add to .gitignore)
└── README.md
