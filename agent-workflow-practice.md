# agent-workflow-practice

Lessons on working with a plan/approve/execute method: steps, evidence, owner checks, revisions. Format and rules: see README.md.

### "If I do X, Y happens… add this" is a request, not a defect

- **Why:** Owner feedback phrased as an observation was treated as a bug, and a test pinned the opposite of what the owner wanted; the change had to be reverted and the verdict lowered.
- **Apply:** When feedback describes behavior and asks for something, ask whether it is a defect or a new request before acting; record the owner's answer.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#66](https://github.com/arena-matteo/semola-code/pull/66), 2026-12-13.
- **Scope:** generic

### Record an owner check only after an explicit answer on every point

- **Why:** Recording a check from a partial or implied answer leaves points unverified while the record says they passed.
- **Apply:** Give the owner a numbered list of points, wait for an answer on each ("tutto ok" for all counts as one), and write the record point by point with the answer.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#65](https://github.com/arena-matteo/semola-code/pull/65), 2026-12-13.
- **Scope:** generic

### Count before writing a number in a plan

- **Why:** A plan said the new icon color went into the nine bundled themes; there were twelve. The step still met the intent but the report had to explain the mismatch.
- **Apply:** Before writing counts or lists in a plan, list them from the repository (ls, grep -c) and copy the real number; prefer "every bundled theme" when the count does not matter.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** generic

### Staging a task folder while a step is active also commits the step marker

- **Why:** `git add WORKFLOW_HANDOFFS/<task>` during an active step committed the temporary .active-step.json; finishing the step then showed it as deleted in the next commit.
- **Apply:** Stage the task folder only after the step is finished, or stage named files (evidence, report); check `git status --short` for marker files before committing.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** agent-workflow method (wf)

### A criterion check re-runs its commands and can overwrite evidence files

- **Why:** Running the check of an earlier regression criterion executed its older post-run command, which rewrote a run file already recorded.
- **Apply:** After a check, inspect git status; restore overwritten evidence from git (git checkout -- <file>) and record only the new evidence of the current step.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#65](https://github.com/arena-matteo/semola-code/pull/65), 2026-12-13.
- **Scope:** agent-workflow method (wf)

### Have every pull request reviewed by a fresh reader before the merge

- **Why:** When the same agent writes the code and its tests, one wrong idea ends in both, and every check stays green. A fix that held a lock while waiting for a process passed its own tests and could freeze the app on close; a test that waited a fixed time passed locally and failed on a slow CI runner.
- **Apply:** Make a review a fixed step of every plan: after the owner's check, before the final CI and the merge. Run it as a separate task whose only job is to find defects (for example Claude Code's /code-review), not as a last look by the author. Tell the owner about serious findings and fix them before the merge. It adds to tests and to the owner's check; it does not replace them.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull requests [#79](https://github.com/arena-matteo/semola-code/pull/79), [#81](https://github.com/arena-matteo/semola-code/pull/81) and [#84](https://github.com/arena-matteo/semola-code/pull/84), 2026-12-16.
- **Scope:** generic
