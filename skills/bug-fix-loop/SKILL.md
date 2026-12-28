---
name: bug-fix-loop
description: Fix reported bugs in any project or stack with three separate agents. A tester proves each bug with a failing test, a programmer fixes only the proven ones, a verifier does a full code review and runs lint and all tests, then the tester repeats the same tests, tries other ways to trigger the bug, and turns the passing cases into E2E regression tests before the commit and PR. Use when the user gives a bug report, audit or list of gap IDs to fix, says "bug fix loop", "tester programmer verifier", "confirm the bug first", or types /bug-fix-loop.
---

# Bug fix loop

You are the lead. You set up the batch, pass work between the agents, judge what they report, and own the commit and PR. The agents never commit or push.

```
tester: prove it -> programmer: fix it -> verifier: review + checks -> tester: repeat + variations + E2E -> lead: commit + PR
                          ^                       | FAIL                       | FAIL
                          +-----------------------+----------------------------+
```

## 0. Set up (lead)

1. Read the bug report, any spec the bugs touch, and the project's own docs that exist: `CLAUDE.md`, `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, `TESTING.md`, `REVIEW.md`, `CODE_STYLE.md`. Project rules beat this file.
2. Pick the branch by the project's rule. If the project uses pull requests, list the open ones first: if one covers this release, work on its branch. Never work on a branch whose PR is merged.
3. Check that no other running session is using that worktree.
4. Find the project's real commands in its docs, CI config or manifest. Do not guess them: format check, lint or static analysis, all tests, coverage, and E2E with the target it runs on (browser, emulator, device, server).
5. Write `batch.md` in the scratchpad `bug-loop/` folder. Every agent reads this file and adds its own report next to it. It holds:
   - The start commit. Copy any files that were already changed or untracked to `bug-loop/before/`, and list them.
   - The commands you found, and the pinned SDK or runtime version. Write "none" where the project has none.
   - For each bug: ID, trigger, expected result, actual result, `file:line`, sibling places with the same cause, and any project gap ID.
6. Name what cannot be tested here (missing device, OS version, account, download needed) and the next best proof.

## Agents

Start each with the Agent tool: `subagent_type: general-purpose`, `model: opus`, `effort: xhigh`, and a `name` (`tester`, `programmer`, `verifier`). Continue the same agent with SendMessage so it keeps its context. Run them one at a time, because they share a worktree and a test target.

| Agent | May edit | May not edit |
|---|---|---|
| tester | test folders, and the files where the project registers its tests | app code |
| programmer | app code only | tests. If a test is wrong, say why and stop |
| verifier | nothing in the repo, only its own report | app code and tests. It reports problems and never fixes them |

Every brief includes: the worktree path, `batch.md`, the edit limits above, "do not commit, push, merge, stash or delete files you did not make", "do not post reviews or comments online", and "write the full report to `bug-loop/<name>-<round>.md`, reply with a short table".

## 1. Tester: prove each bug

- Write the smallest test that drives the real screen, endpoint, command or service the way the report says, and asserts the **correct** behaviour, so it fails today.
- Run it. It must fail on the assertion that describes the bug, not on a compile error, a missing element or a timeout.
- Give each bug one verdict:
  - **CONFIRMED:** the failing output is quoted.
  - **NOT REPRODUCED:** what was tried. This bug leaves the batch.
  - **CANNOT TEST HERE:** why, and the best other proof.
- Save the failing output, and copy the failing tests to `bug-loop/red/`. The verifier compares against them later.
- Add guard tests for behaviour the obvious fix could break. They pass before and after.

## 2. Programmer: fix the confirmed bugs

- Read every caller and every sibling place before editing. Fix the root cause once, in the shared place when there is one.
- Smallest change that works. No refactors, no new packages, no unrelated edits.
- Run the tester's tests until they pass, then the format and lint commands.
- Report per bug: cause, change, files, and any side effect the owner would notice.

## 3. Verifier: code review, then checks

Do both jobs every round, even when the first one finds problems, so one reply carries everything.

### Job A: code review

1. Collect the whole batch: `git diff <start commit>` plus the new files in `git status --short -uall`, because the diff leaves untracked files out. If a file has a copy in `bug-loop/before/`, compare it with that copy, so only the changes of this batch are reviewed.
2. Read each changed file in full, not only the changed lines. Read the callers of every changed function.
3. Always check the list below. If the project has a `REVIEW.md`, apply its own checks too. Its severity names, "do not report" list and limits win over this file.
   - **Correctness:** wrong logic, empty or null values, boundaries, broken callers.
   - **Root cause:** the cause is fixed, not only the symptom, and no sibling place still has it.
   - **Failure and timing:** swallowed errors, half-finished writes, races, state used after an async wait.
   - **Security, privacy and data:** unchecked input, secrets, personal data in logs, new permissions or network calls, data loss, unsafe migrations.
   - **Performance:** repeated queries, unbounded loops, leaks.
   - **Scope:** unrelated edits, dead code, debug output, breaks with the project's own conventions.
   - **Tests:** each fix has a test that fails without it, and the test checks behaviour, not implementation.
4. Write each finding with a severity (CRITICAL, HIGH, MEDIUM, LOW, or the project's own names), `file:line`, the input or steps that go wrong, and a suggested fix. Read the code before claiming anything. A guess is a question, not a finding.
5. List problems that were there before the batch separately. They never cause a FAIL.

### Job B: checks

- Compare the tests with `bug-loop/red/`. They must not be changed or weakened to pass.
- Run every check command in `batch.md` except E2E, which the tester runs in step 4. Quote the output of anything that fails.

### Verdict

- **FAIL:** any CRITICAL or HIGH finding (or the project's own blocking level), a weakened test, or a failed check.
- **PASS:** everything else. List the MEDIUM and LOW findings with it.

## 4. Tester: repeat, then attack

1. Run the step 1 tests again, unchanged. Each must pass.
2. Try to bring the bug back another way. Add at least two variations per bug, and keep the ones that check something new. Pick what fits the project:
   - Any project: sibling places with the same cause, another order of steps, empty and very long values, repeated or parallel calls, failure in the middle.
   - Apps with a screen: back button, pause and resume or reload, dark mode, other screen sizes, second language, repeated taps.
3. Turn the passing user journeys into E2E tests, and register them where the project lists its E2E files. If the project has no E2E setup, or a bug cannot be shown there, say so and keep the bug as a lower-level test. Do not add an E2E framework.
4. Run the new E2E files on the project's E2E target, then the existing ones for the parts that changed. If the fix touches shared code (routing, theme, shared components, core library), run the whole E2E suite once on the final code.

## Going back

- A FAIL goes to the agent that owns the file, with the exact finding or output: app code to the programmer, test code to the tester. After the fix, repeat step 3 **and** step 4. The verifier reviews the whole batch again, not only the last edit.
- When the tester corrects a wrong test, it proves the new version fails on the start commit, in a temporary worktree, and updates `bug-loop/red/`.
- MEDIUM and LOW findings: the lead picks the ones worth fixing in this batch. The rest go to the user in step 5.
- After three rounds on one bug, take it out of the batch, undo its change, and tell the user what is known.
- If two agents disagree, the lead reads the code and decides.

## 5. Finish (lead)

1. Read the whole diff yourself, including the tests added in step 4. Check each agent claim that matters.
2. Update specs, gap list, testing docs and version as the project asks.
3. Run the project's full check once more on the final code.
4. Commit. If the project uses pull requests, push and update the PR text with a table: bug, regression test, E2E test. **Never merge.**
5. Tell the user per bug: confirmed or not, fixed or not, and which tests guard it. Then list the review findings left open, the older problems the verifier found, and anything that was not run on the E2E target.
