# <Project name> — project notes for Claude

Shared rules (task format, A–E output, scope, Definition of Done, test templates) come from the **mobile-engineering-suite** plugin: `references/engineering-standards.md`, `/implement-feature`, skill `testing`.
This file holds only what is specific to this project and wins on conflicts.

## Stack (actual versions — re-check package.json after upgrades)
- React Native: <x.y.z> (New Architecture: <on/off>, Hermes: <on/off>)
- React: <x.y.z>
- Main language: <JavaScript / TypeScript>
- State / navigation / storage: <...>
- Node: <...>

## Verification
- `npm run lint`
- `npm test`
- UI/native changes: `npm run ios` or `npm run android`
- Known baseline failures: <none / describe>

## Structure
- `src/...`: <purpose>

## Project conventions
- <Pattern to copy for new screens/features, with reference files>
- <Where SQL/API/business logic must live>
- <Libraries to use (and not use) for common needs>

## Testing notes
- <Test location, native mocks, gotchas>

## Language
- <Response language>
