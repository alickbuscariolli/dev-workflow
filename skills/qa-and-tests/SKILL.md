---
name: qa-and-tests
description: Create tests and run QA for a feature or fix. Use when the user asks for tests, QA, test coverage, or to verify a change.
---

# QA and Tests

Create and run tests for the requested feature or fix, then provide a manual QA checklist. Language-agnostic.

## When to Use

- User asks to add, write, or improve tests for a feature or fix.
- User asks for QA, quality assurance, or manual test steps.
- User wants to verify a bug fix or new feature before shipping.
- Invoked as Phase 6 of the dev-workflow skill.

## Instructions

### 1. Understand the scope

- Read the source files for the feature or fix.
- Determine what should be tested: **unit** (logic), **integration** (components/API), or **end-to-end**.
- If the user did not specify, propose a test plan and confirm before writing.

### 2. Detect the test setup

Before writing tests, inspect the project to determine:

- **Test framework** -- Look for existing test files, `package.json` scripts, `pytest.ini`, `jest.config.*`, `vitest.config.*`, test directories, etc.
- **Test location** -- Where do tests live? Common patterns:
  - `test/` or `tests/` directory mirroring `src/` or `lib/`
  - `__tests__/` directories colocated with source files
  - `*_test.dart`, `*.test.ts`, `test_*.py` naming conventions
- **Mocking library** -- `mocktail`, `jest.mock`, `unittest.mock`, `testdouble`, etc.
- **Test utilities** -- Existing helpers, fixtures, factories, or test wrappers.

If the project has no test setup, suggest adding one appropriate for the stack.

### 3. Create tests

Follow these principles regardless of language:

#### Unit tests
- Test one function/method/unit per test case.
- Cover the happy path, error cases, and edge cases.
- Mock external dependencies (APIs, databases, file system).
- Use descriptive test names that explain what is being tested and expected outcome.

#### Integration / component tests
- Test how multiple units work together.
- For UI: test that components render correctly and respond to user interaction.
- For APIs: test request/response cycles with mocked data layers.

#### Test structure
- **Arrange** -- Set up test data and dependencies.
- **Act** -- Execute the code under test.
- **Assert** -- Verify the expected outcome.

### 4. Run the tests

Run the project's test command (detected from the project setup). Common commands:

| Stack | Command |
|-------|---------|
| Flutter/Dart | `flutter test` |
| Node/JS/TS (Jest) | `npm test` or `npx jest` |
| Node/JS/TS (Vitest) | `npx vitest run` |
| Python | `pytest` |
| Go | `go test ./...` |
| Rust | `cargo test` |
| Ruby/Rails | `bundle exec rspec` |
| Swift | `swift test` |
| Java/Kotlin | `./gradlew test` |
| C#/.NET | `dotnet test` |

Fix any failures before proceeding.

### 5. QA checklist (manual)

After tests pass, provide a **numbered** manual QA checklist:

1. **Happy path** -- Step-by-step to verify the main flow.
2. **Edge cases** -- Empty states, null values, offline, validation errors.
3. **Regression** -- Areas the change might have affected.
4. **Platforms/environments** -- Note if multiple platforms, browsers, or environments should be tested.

### 6. Summary

- State what was added (files, test count, test type).
- Confirm the test command passes.
- Include the QA checklist.
