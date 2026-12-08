---
name: testing
description: Design and implement unit, integration and end-to-end tests, including performance checks, UX/UI tests and logic tests for mobile and backend code.
---

# Testing

Use the project's existing test framework and mocks (see the project's `CLAUDE.md`). Do not add a test library unless approved. Do not change production behavior only to make a test pass.

General rules:
- Small, independent, readable tests. No flaky tests (no uncontrolled timers, network or random data).
- Mock only what is necessary; do not mock so deeply that the test loses meaning.
- Prefer extracting pure logic (no React or native imports) so it can be unit tested directly.
- Never claim tests passed unless they were executed.

## 1. Logic tests (function / service / reducer / hook)

Cover:
- Happy path.
- Edge cases and invalid input.
- Error handling: API failure, timeout, null/undefined, malformed data.
- Important state transitions (reducers, hooks).

Output:
- A. Test files added/changed and why
- B. Test matrix: `case | input | expected`
- C. Complete test code
- D. Test run result (pass/fail)
- E. Remaining logic risks and suggested extra tests

## 2. UX/UI tests

Prefer Jest + React Native Testing Library if the project has it.
Acceptance criteria:
- Layout and states: loading, empty, error.
- Text, labels and buttons are clear and do not overflow on common screens.
- Main interactions (tap, input, back, submit) behave correctly.
- Dark/light mode not broken (if supported).
- No impact on other screens.

Avoid blanket snapshots; assert on behavior and key elements.

Output:
- A. Test files and why
- B. Cases grouped by: render, interaction, edge states
- C. Complete test code
- D. How to run + pass/fail
- E. UX/UI points not covered and why

## 3. Performance checks

Collect: target device/simulator, scenario (e.g. open Home → scroll 100 items → open detail → back), and targets (app launch, first render, scroll FPS, memory growth).

Prefer existing tools (console.time, React DevTools Profiler, Flipper, Xcode Instruments, Android Studio Profiler). If no automated perf framework exists, write a repeatable manual checklist.

Output:
- A. Files to add/change for instrumentation and why
- B. Minimal instrumentation code
- C. Step-by-step benchmark scenario
- D. Result table: `metric | target | actual | pass/fail`
- E. Bottlenecks and prioritized optimizations

## 4. Review checklist

- Performance: quantitative metric + target + measured result.
- UX/UI: loading/empty/error + main interactions, not snapshot-only.
- Logic: happy path + edge case + error path, not flaky.
- All: a verification section with commands run and pass/fail.
