# agent-workflow-practice

Lessons on working with a plan/approve/execute method: steps, evidence, owner checks, revisions. Format and rules: see README.md.

### "If I do X, Y happens… add this" is a request, not a defect

- **Why:** Owner feedback phrased as an observation was treated as a bug, and a test pinned the opposite of what the owner wanted; the change had to be reverted and the verdict lowered.
- **Apply:** When feedback describes behavior and asks for something, ask whether it is a defect or a new request before acting; record the owner's answer.
- **Source:** Semola Code, m1-syntax-palettes CR-002, 2026-12-13.
- **Scope:** generic

### Record an owner check only after an explicit answer on every point

- **Why:** Recording a check from a partial or implied answer leaves points unverified while the record says they passed.
- **Apply:** Give the owner a numbered list of points, wait for an answer on each ("tutto ok" for all counts as one), and write the record point by point with the answer.
- **Source:** Semola Code, m1-syntax-palettes CR-001, 2026-12-13.
- **Scope:** generic

### Count before writing a number in a plan

- **Why:** A plan said the new icon color went into the nine bundled themes; there were twelve. The step still met the intent but the report had to explain the mismatch.
- **Apply:** Before writing counts or lists in a plan, list them from the repository (ls, grep -c) and copy the real number; prefer "every bundled theme" when the count does not matter.
- **Source:** Semola Code, T29 m1-outline-json-xml plan r2, 2026-12-14.
- **Scope:** generic

### Staging a task folder while a step is active also commits the step marker

- **Why:** `git add WORKFLOW_HANDOFFS/<task>` during an active step committed the temporary .active-step.json; finishing the step then showed it as deleted in the next commit.
- **Apply:** Stage the task folder only after the step is finished, or stage named files (evidence, report); check `git status --short` for marker files before committing.
- **Source:** Semola Code, T29 m1-outline-json-xml S7, 2026-12-14.
- **Scope:** agent-workflow method (wf)

### A criterion check re-runs its commands and can overwrite evidence files

- **Why:** Running the check of an earlier regression criterion executed its older post-run command, which rewrote a run file already recorded.
- **Apply:** After a check, inspect git status; restore overwritten evidence from git (git checkout -- <file>) and record only the new evidence of the current step.
- **Source:** Semola Code, m1-syntax-palettes CR-001, 2026-12-13.
- **Scope:** agent-workflow method (wf)
