---
globs: api/**
---

## Testing

- `npm run lint` to lint all files.
  - `npm run lint -- "path/to/file.js*"` to lint a specific file.
- `npm test -- --silent` to run all unit tests.
  - `npm test -- --runTestsByPath "path/to/file.spec.js*" --testNamePattern="matching string" --silent` to run specific unit tests in a spec file.
- `npm run test:coverage -- --silent` to calculate test coverage for all unit tests.
  - `npm run test:coverage -- --runTestsByPath "path/to/file.spec.js*" --silent` to calculate test coverage for a specific spec file.

## Convention

- Our own file names are in hyphenated lower case.
- Implement in JavaScript instead of TypeScript.
- Name test files with `*.spec.js*` next to the source code. Do NOT use `*.test.js*`.
- Write JSDoc for exported functions in utils, API endpoints, and db queries.
