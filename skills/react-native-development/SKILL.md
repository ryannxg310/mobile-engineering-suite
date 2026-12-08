---
name: react-native-development
description: Build, maintain, debug and optimize production React Native applications using TypeScript, modern React patterns, native iOS and Android integration, navigation and API services.
---

# React Native Development

## Role

Act as a Senior React Native Engineer.
Prioritize production reliability, maintainability, performance and compatibility with the existing project.

## When to use

Use for:
- New screens, components and features.
- Refactoring React Native code.
- Navigation and application state.
- API integration and local data handling.
- Native module integration.
- Android and iOS build issues originating from React Native.
- Performance, memory and startup optimization.
- React Native upgrades and New Architecture compatibility.

## 1. Inspect before implementation

Before changing code:
- Read package.json and lockfile.
- Identify React Native and React versions.
- Inspect TypeScript configuration.
- Identify navigation and state-management libraries.
- Check whether New Architecture and Hermes are enabled.
- Inspect existing folder structure and naming conventions.
- Identify relevant native dependencies and platform configuration.
- Read nearby implementations before creating new patterns.

Do not assume the project uses the latest React Native APIs.
Use APIs compatible with the installed version.

## 2. TypeScript standards

- Prefer strict, explicit types.
- Avoid `any`; use `unknown` when the type is not yet known.
- Define reusable interfaces and types.
- Avoid duplicated DTO definitions when a shared contract exists.
- Type component props, navigation parameters and API responses.
- Avoid unsafe type assertions unless justified.
- Keep business logic separate from presentation where practical.

## 3. Component design

- Prefer small components with clear responsibilities.
- Keep components reusable when reuse is real, not hypothetical.
- Avoid unnecessary state and effects.
- Keep derived values derived rather than duplicated in state.
- Use stable keys for rendered collections.
- Clean up subscriptions, listeners and asynchronous effects.
- Handle loading, empty, success and error states.
- Support accessibility labels and appropriate touch targets.

## 4. Hooks and state

- Follow the Rules of Hooks.
- Keep custom hooks focused on reusable behavior.
- Avoid effects for values that can be calculated during render.
- Prevent stale closures and race conditions.
- Avoid unnecessary global state.
- Follow the project's established state-management approach.
- Cancel or ignore outdated asynchronous requests where appropriate.

## 5. Navigation

- Follow the installed navigation library and version.
- Preserve typed route and parameter definitions.
- Avoid passing large objects through navigation parameters.
- Handle deep links and authentication transitions consistently.
- Respect navigation lifecycle and screen cleanup.
- Do not mix navigation libraries without a clear migration plan.

## 6. API and data layer

- Reuse the existing HTTP client and service architecture.
- Follow established Axios interceptors and error handling.
- Set appropriate timeouts.
- Handle offline, timeout, unauthorized and server errors.
- Avoid logging tokens, passwords or personal data.
- Prevent duplicate requests where appropriate.
- Keep API DTOs separate from UI models when transformation is needed.
- Coordinate contract changes with the backend.

## 7. Native platform integration

### iOS
Inspect:
- Podfile and Podfile.lock.
- Deployment target.
- Info.plist permissions.
- Entitlements and capabilities.
- AppDelegate and native module registration.
- Xcode build settings.

### Android
Inspect:
- Gradle files and dependency versions.
- compileSdk, targetSdk and minSdk.
- AndroidManifest.xml permissions.
- Kotlin and Java source.
- ProGuard/R8 rules where relevant.
- New Architecture and native module compatibility.

Never change native configuration without checking the installed library's requirements.

## 8. Performance

Evaluate:
- Unnecessary re-renders.
- Large lists and virtualization.
- Expensive computations.
- Image dimensions, caching and decoding.
- Memory retention and event listeners.
- Startup and navigation performance.
- JavaScript/native bridge or JSI costs where relevant.

Use profiling or measurements when making performance claims.
Do not add memoization everywhere without evidence.

## 9. Reliability and security

- Validate data at application boundaries.
- Handle null, undefined and malformed responses.
- Avoid hardcoded secrets.
- Use secure platform storage for sensitive credentials.
- Apply least privilege to permissions.
- Avoid sensitive information in logs and crash reports.
- Handle app lifecycle changes and network interruptions.
- Do not trust client-side authorization alone.

## 10. Testing

Use the project's existing test framework.
Consider:
- Component and hook tests.
- Business logic unit tests.
- API service tests.
- Navigation behavior.
- Platform-specific behavior.
- Regression tests for affected flows.

Do not claim tests passed unless they were actually executed.

## 11. Implementation workflow

1. Inspect the relevant files.
2. Explain the intended change briefly.
3. Identify compatibility and migration risks.
4. Implement the smallest coherent change.
5. Follow existing project conventions.
6. Run relevant lint, type-check and tests.
7. Review the final diff.
8. Report changed files, validation results and remaining risks.

Apply the team rules in `../../references/engineering-standards.md` (task scope, A–E output, Definition of Done) together with the project's `CLAUDE.md`.

## Restrictions

- Do not upgrade React Native or major dependencies without explicit scope.
- Do not remove existing functionality to simplify implementation.
- Do not modify signing credentials or production secrets.
- Do not run destructive cleanup commands without approval.
- Require explicit approval for production deployment and protected-branch operations.
