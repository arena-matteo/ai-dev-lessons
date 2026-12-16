# layered-architecture

Lessons on FE → Gateway → libBE4FE → CORE layering, module boundaries, IPC contracts. Format and rules: see README.md.

### A feature module never imports another feature; only the shell mounts features

- **Why:** With FE -> Gateway -> libBE4FE -> CORE and a front end split into platform, feature and shell layers, the layer check rejects a new module that is not registered and any feature-to-feature import.
- **Apply:** Register each new front-end module in the layer map (for example docs/architecture/layers.json) as feature or platform before using it. Pass what a feature needs from another one through the shell as props, callbacks or plain data (for example the editor state, not the editor component).
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull requests [#41](https://github.com/arena-matteo/semola-code/pull/41) and [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12.
- **Scope:** generic (layered front ends)

### The front end sends data, never the program to run

- **Why:** An integrated terminal must not let the web layer choose the executable: a compromised or buggy page could start anything.
- **Apply:** The back end picks the program (the system shell) and the front end sends only parameters such as the working folder, which the gateway validates (accepted only when it is a workspace folder). Same for URLs opened outside the app: the gateway allows only http and https.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull requests [#69](https://github.com/arena-matteo/semola-code/pull/69) and [#70](https://github.com/arena-matteo/semola-code/pull/70), 2026-12-14.
- **Scope:** generic (desktop apps with a web front end)

### Tests of per-OS pure functions must not depend on the host OS

- **Why:** A pure function deciding paths for Windows and Unix used Path::is_absolute in its tests, which answers for the machine running the test, so the same test passed on one CI system and failed on another.
- **Apply:** Make the OS an input of the function (or test pure string rules) and assert both variants on every host; keep host-dependent calls at the edges.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#69](https://github.com/arena-matteo/semola-code/pull/69), 2026-12-14.
- **Scope:** generic (Rust and cross-platform code)
