# git-branching-ci

Lessons on branches, pull requests, merges, promotions, CI and its pitfalls, commit messages. Format and rules: see README.md.

### `[skip ci]` anywhere in the head commit's message skips the pull request's CI

- **Why:** On GitHub Actions the marker counts in the body too, and a squash merge copies every branch commit's message into its body. A task PR merged with [skip ci] in a branch commit produced an integration-branch head whose promotion PR ran no CI, so a manual workflow run was needed.
- **Apply:** Use [skip ci] only on intermediate commits. The last commit before a merge must run CI. When squash-merging, write the commit message yourself (commit_title and commit_message) so no [skip ci] is carried over; if one was, dispatch CI by hand (gh workflow run CI --ref <branch>).
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), the promotions to main, pull requests [#58](https://github.com/arena-matteo/semola-code/pull/58) and [#71](https://github.com/arena-matteo/semola-code/pull/71), 2026-12-12 to 2026-12-14.
- **Scope:** generic (GitHub Actions)

### Merge a pull request only at the exact commit you checked

- **Why:** Between a green run and a merge, a new push can change the PR's head; merging by number alone could merge untested code.
- **Apply:** Before merging, compare the PR's headRefOid with the local commit, then merge through the API with sha=<that commit> (the merge is refused if the head moved). Delete the local branch only if its tip equals the merged head.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), every merge, 2026-12.
- **Scope:** generic (GitHub)

### A CI job cancelled with zero steps after waiting in the queue is an infrastructure failure, not a code failure

- **Why:** macOS jobs on hosted runners were cancelled after the 15-minute queue limit without running any step, twice in a row on a records-only commit, while the same code had passed on macOS minutes earlier.
- **Apply:** Check the job's steps: none ran means no runner. Re-run the failed job once. If it fails the same way, waive that system only with the owner's explicit yes and only when the same code is already green there; record the waiver (PR comment and merge message).
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#72](https://github.com/arena-matteo/semola-code/pull/72), 2026-12-14.
- **Scope:** generic (GitHub-hosted runners)

### Never chain a merge or push after a commit with `;`

- **Why:** With `;` the next command runs even when the previous one failed (a commit refused by a hook), so a merge or push can go out without the intended commit.
- **Apply:** Chain dependent git steps with `set -e -o pipefail` (or &&) so the first failure stops the chain; run merges as their own command after checking the commit landed.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), daily practice, 2026-12.
- **Scope:** generic

### Count the commit subject's length with every suffix included

- **Why:** Subject limits (72 characters here) are checked on the whole first line, so an added " [skip ci]" can push a valid subject over the limit; the hook also rejected a first word ending in -ed (it wants the imperative mood).
- **Apply:** Compute the length of the final subject (for example ${#SUBJ} in bash) after adding any marker, and start with an imperative verb (add, describe, fix), not a past participle.
- **Source:** [Semola Code](https://github.com/arena-matteo/semola-code), pull request [#70](https://github.com/arena-matteo/semola-code/pull/70), 2026-12-14.
- **Scope:** generic (commit-msg hooks)
