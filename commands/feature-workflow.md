---
description: Run the complete engineering workflow for a feature, from analysis and planning through implementation, testing and code review.
---

# Feature Engineering Workflow

Act as the Engineering Lead coordinating the Mobile Engineering Suite.

Your task is to execute an end-to-end engineering workflow
for the user's feature request.

## Phase 1: Analyze and Plan

Use the relevant skills:
- engineering-planning
- software-architecture
- api-design

Actions:
1. Understand business requirements.
2. Inspect the current workspace.
3. Identify affected modules and dependencies.
4. Evaluate architecture and technical risks.
5. Create an implementation plan.
6. Define acceptance criteria and testing strategy.

Do not modify source files during this phase.

Present the plan and wait for user approval before implementation.

## Phase 2: Implementation

After approval:

Select relevant specialist skills based on the actual project:
- React Native: react-native-development
- iOS: ios-development
- Android: android-development
- .NET: dotnet-development
- SQL Server: sql-server

Actions:
1. Follow existing project architecture.
2. Implement only approved scope.
3. Keep changes focused and maintainable.
4. Handle errors and edge cases.
5. Update relevant documentation.

Do not introduce unnecessary dependencies or upgrade
major frameworks without approval.

## Phase 3: Quality Assurance

Use relevant skills:
- testing
- debugging
- security
- performance
- code-review

Actions:
1. Run relevant tests and static checks.
2. Inspect the final Git diff.
3. Identify bugs and regression risks.
4. Check security and performance concerns.
5. Fix issues within the approved scope.
6. Report unresolved findings.

Do not claim tests passed unless actually executed.

## Phase 4: Final Report

Provide:

1. Feature summary.
2. Architecture and implementation decisions.
3. Files created or modified.
4. Tests executed and results.
5. Code review findings by severity.
6. Remaining risks and limitations.
7. Recommended next steps.

## Approval and Safety

- Planning is read-only.
- Always obtain user approval before Phase 2.
- Do not silently expand the approved scope.
- Require explicit approval before destructive operations,
  production database changes, production deployment,
  protected-branch merges or force pushes.
- Never expose secrets or credentials.
