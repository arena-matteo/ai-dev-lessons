# ai-dev-lessons

Lessons learned while building software with AI agents, kept for future projects and public for anyone who finds them useful. Not part of any project repository or of the [agent-workflow](https://github.com/arena-matteo/agent-workflow) method template. Most entries come from [Semola Code](https://github.com/arena-matteo/semola-code).

## Rules

- One file per topic. Each entry is added only after the owner approves its text.
- This repository is public: no secrets, credentials, account details, personal data or home paths. No project source code, and nothing about private projects.
- Each entry is generic (useful elsewhere) or says where it applies.

## Entry format

```markdown
### <Rule in one line>

- **Why:** what happened and what it cost.
- **Apply:** when and how to use the rule.
- **Source:** project, pull request (with its link when the project is public), date.
- **Scope:** generic | <stack or tool it depends on>
```

## Topics

| File | Topic |
| --- | --- |
| [git-branching-ci.md](git-branching-ci.md) | branches, pull requests, merges, promotions, CI and its pitfalls, commit messages |
| [layered-architecture.md](layered-architecture.md) | FE → Gateway → libBE4FE → CORE layering, module boundaries, IPC contracts |
| [agent-workflow-practice.md](agent-workflow-practice.md) | working with a plan/approve/execute method: steps, evidence, owner checks, revisions |
| [frontend.md](frontend.md) | front-end frameworks and editors (Svelte, CodeMirror, themes) |
| [desktop-tauri.md](desktop-tauri.md) | Tauri, Rust back end, OS integration |
| [testing.md](testing.md) | unit, component and end-to-end testing |

## Use with Claude Code

[skills/dev-lessons/SKILL.md](skills/dev-lessons/SKILL.md) is a skill that makes Claude Code read the matching topic before planning, reviewing or merging. It reads this repository from GitHub, so no clone is needed.

- **In one project, on every computer:** copy the folder `skills/dev-lessons` to `.claude/skills/dev-lessons` in that project and commit it.
- **In all your projects, on one computer:** copy it to `~/.claude/skills/dev-lessons`.

## License

[MIT](LICENSE)
