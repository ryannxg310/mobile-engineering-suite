---
description: Implement a feature or fix following the team engineering standards (scope, A–E output, verification).
argument-hint: <TASK> [FILE_SCOPE] [ACCEPTANCE_CRITERIA]
---

Implement: $ARGUMENTS

1. Read `${CLAUDE_PLUGIN_ROOT}/references/engineering-standards.md` and the project's `CLAUDE.md`. The project file wins on conflicts.
2. Extract `TASK`, `FILE_SCOPE` and `ACCEPTANCE_CRITERIA` from the request. If `TASK` or `ACCEPTANCE_CRITERIA` is missing or ambiguous, ask at most 3 questions and stop.
3. Inspect the relevant code and the nearest existing implementation of the same kind before writing anything. Reuse its pattern.
4. Without `FILE_SCOPE`, list the planned files first. If more than 5 files must change, split into steps and confirm each step.
5. Use the matching skill for the stack (React Native: `react-native-development`; tests: `testing`).
6. Run the verification commands from the project's `CLAUDE.md`. Separate new failures from pre-existing ones.
7. Reply in the A–E format from the standards. Section D must list the commands actually run with pass/fail.
