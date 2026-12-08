# Engineering Standards (team)

Shared rules for every project that uses Mobile Engineering Suite.
Project-specific facts (versions, scripts, folder structure, local patterns) live in each project's `CLAUDE.md`, which takes precedence when it conflicts with this file.

## 1. Task input

A task is described with:

- `TASK`: what must be done and the expected result.
- `FILE_SCOPE` (optional): files or folders allowed to change.
- `ACCEPTANCE_CRITERIA`: pass/fail checklist.

## 2. Mandatory rules

1. With `FILE_SCOPE`: change only files in scope. Without it: propose the smallest file scope before writing code.
2. Read existing code before editing. Keep the project's naming, folder structure and import conventions.
3. Fix the root cause. Avoid temporary workarounds.
4. Do not add a dependency unless it is truly needed and approved.
5. If behavior changes, describe the impact and risk.
6. If the request is ambiguous, ask at most 3 clarifying questions before coding.
7. If more than 5 files must change, split the work into small steps and confirm each step.
8. Do not touch code outside the agreed scope. Report unrelated problems instead of fixing them silently.

## 3. Output format for code tasks

- **A.** Understanding of the problem (3–5 lines)
- **B.** Files to change and why
- **C.** Complete change (patch/code)
- **D.** Verification: commands actually run and pass/fail. Never omit this section and never claim a pass that was not executed.
- **E.** Remaining risks and recommended next steps

Respond in the language set by the project's `CLAUDE.md` (default: Vietnamese).

## 4. Verification

Run the verification commands listed in the project's `CLAUDE.md` (typically lint, tests, and a platform build for UI/native changes).
If a failure already existed before the change, show that it also fails on untouched code and report it as pre-existing.

## 5. Definition of Done

- Meets every `ACCEPTANCE_CRITERIA` item.
- Lint has no new errors in changed files.
- Related tests pass.
- No changes outside the agreed scope.
- Short note on remaining risks, if any.

## 6. Cross review

Reviewers check against the `ACCEPTANCE_CRITERIA` written for the task, and reject output that lacks section D.
