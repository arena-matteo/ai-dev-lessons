# frontend

Lessons on front-end frameworks and editors (Svelte, CodeMirror, themes). Format and rules: see README.md.

### In Svelte 5 a snippet with the same name as a variable shadows it

- **Why:** A snippet named outline, passed to a child as a prop, shadowed a store variable also called outline; svelte-check reported "Cannot subscribe to stores that are not declared at the top level" at $outline.
- **Apply:** Give snippets and the values they use different names (for example outlineModel for the controller), and run svelte-check after renaming a snippet prop.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** Svelte 5

### Replace a Set in Svelte state instead of changing it in place

- **Why:** The rule svelte/prefer-svelte-reactivity rejects `new Set(x)` followed by add/delete in a component, because changes in place are not tracked unless SvelteSet is used.
- **Apply:** Build a new Set for each change (new Set([...s, id]), or a filter for removal) and assign it, or use SvelteSet when in-place changes are wanted.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** Svelte 5 with eslint-plugin-svelte

### Keep log event names to letters around the dot

- **Why:** Log readers matched events with ([a-z]+\.[A-Za-z.]+) {json}; an event named with a digit was silently not found by the tools and tests reading the log.
- **Apply:** Name events like area.actionName (letters only), and test new event names with the same regular expression the readers use.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#70](https://github.com/arena-matteo/semola-code/pull/70), 2026-12-14.
- **Scope:** generic (structured logs)
