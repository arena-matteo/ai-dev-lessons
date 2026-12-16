# testing

Lessons on unit, component and end-to-end testing. Format and rules: see README.md.

### CodeMirror and layout-dependent components need small stubs in jsdom

- **Why:** jsdom has no layout: CodeMirror calls Range.getClientRects and getBoundingClientRect, and ResizeObserver does not exist, so components failed with ReferenceError in tests.
- **Apply:** Stub Range.prototype.getClientRects and getBoundingClientRect in a beforeAll, and make ResizeObserver optional in components (measure once, observe only when it exists, use a default height when nothing is measured).
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72) and earlier editor tests, 2026-12.
- **Scope:** Vitest/jsdom with CodeMirror 6

### Select elements in tests by role and label, not by a bare tag

- **Why:** Layout tests found the panel with querySelector("section"); adding a new <section> elsewhere broke unrelated tests.
- **Apply:** Query by role and accessible name (for example [role=region][aria-label=Panel]) or a data attribute, so new elements of the same tag do not change what a test finds.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** generic (DOM tests)
