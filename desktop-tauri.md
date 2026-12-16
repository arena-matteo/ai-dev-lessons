# desktop-tauri

Lessons on Tauri, Rust back end, OS integration. Format and rules: see README.md.

### On KDE Wayland window decorations cannot be added to a window already shown

- **Why:** Switching from an app-drawn title bar to the system one at run time (setDecorations(true)) left the window with no title bar under KWin, because GTK negotiates server-side decorations when the window's surface is created.
- **Apply:** Decide decorations before creating the window: create the main window from Rust (create: false in the configuration) reading the setting at start, and apply a change at the next start.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#60](https://github.com/arena-matteo/semola-code/pull/60), 2026-12-12.
- **Scope:** Tauri 2 on Linux (GTK, KWin Wayland)

### WebKitGTK draws a native select's list in the desktop's GTK colors

- **Why:** In a dark app theme on a light KDE desktop the drop-down list of a <select> stayed light; CSS and color-scheme do not reach the GTK popup.
- **Apply:** Use an app-drawn drop-down (button plus an in-page listbox with full keyboard and ARIA) for themed apps on Linux, and style checkboxes with appearance: none.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#60](https://github.com/arena-matteo/semola-code/pull/60), 2026-12-12.
- **Scope:** Tauri/WebKitGTK on Linux
