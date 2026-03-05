---
name: adapt-workflow
description: Analyse the current project's tech stack, language, framework, state management, and patterns, then rewrite the dev-workflow skill, conventions rule, code-review skill, refactor skill, and qa-and-tests skill to match. Use when opening a new project, or when the user says "adapt workflow", "setup workflow", or "configure for this project".
---

# Adapt Workflow

Inspect the project, detect its technology stack, then rewrite all skills and rules so `/dev-workflow` and its sub-skills work correctly for this specific project.

## When to Use

- First time using this workflow in a project.
- User says "adapt workflow", "setup workflow", "configure for this project".
- The dev-workflow or conventions rule references the wrong framework, language, or tools.

---

## Instructions

### Step 1: Detect the tech stack

Scan the project root for the following files **in order of priority**. Read the ones that exist:

| File | Signals |
|------|---------|
| `pubspec.yaml` | Flutter / Dart |
| `package.json` | Node / JS / TS -- check `dependencies` for React, Next, Vue, Angular, React Native, Expo |
| `requirements.txt` / `pyproject.toml` / `setup.py` | Python |
| `Gemfile` | Ruby / Rails |
| `build.gradle` / `settings.gradle` / `build.gradle.kts` | Android / Kotlin / Java |
| `*.xcodeproj` / `*.xcworkspace` | iOS / Swift / ObjC |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `pom.xml` | Java (Maven) |
| `composer.json` | PHP / Laravel |
| `.csproj` / `*.sln` | C# / .NET |

Also check:
- **`README.md`** -- look for framework/stack mentions.
- **`src/` or `lib/` or `app/`** -- look at file extensions and folder structure.
- **Existing source files** -- read 2-3 representative files to confirm patterns, state management, error handling, and naming conventions.

---

### Step 2: Build the project profile

From your scan, determine:

| Attribute | What to look for |
|-----------|-----------------|
| **Language** | Dart, TypeScript, JavaScript, Python, Swift, Kotlin, Go, Rust, Ruby, C#, Java, etc. |
| **Framework** | Flutter, React, Next.js, Vue, Angular, React Native, Expo, Django, FastAPI, Rails, SwiftUI, Jetpack Compose, Express, NestJS, etc. |
| **State management** | BLoC, Provider, Riverpod, Redux, Zustand, Jotai, MobX, Context API, ViewModel, Pinia, etc. |
| **Architecture pattern** | Repository, MVC, MVVM, Clean Architecture, Feature-sliced, Layered, Hexagonal, etc. |
| **Error handling** | `Either` / `Result` types, try-catch, error callbacks, exceptions, `Result<T, E>`, etc. |
| **HTTP / data layer** | Dio, Axios, Fetch, http, Apollo, tRPC, Retrofit, Requests, etc. |
| **Routing** | go_router, React Router, Next.js App Router, Vue Router, Navigator, etc. |
| **Testing framework** | flutter_test, Jest, Vitest, Pytest, XCTest, JUnit, RSpec, testing (Go), etc. |
| **Linter / formatter** | flutter_lints, ESLint, Prettier, Black, Ruff, SwiftLint, ktlint, clippy, golangci-lint, etc. |
| **Package manager** | pub, npm, yarn, pnpm, pip, poetry, Bundler, Cargo, go modules, etc. |
| **Naming conventions** | camelCase, snake_case, PascalCase, kebab-case -- per file/class/function |
| **Async pattern** | async/await, Futures, Promises, Coroutines, Goroutines, Streams, RxJS |

---

### Step 3: Confirm with the user

Before writing anything, present a **one-paragraph summary** of what you detected:

> "I detected a **Next.js 14 (TypeScript)** project using **Zustand** for state management, **React Query** for data fetching, **Jest + React Testing Library** for tests, and **ESLint + Prettier** for linting. The architecture follows a feature-folder structure under `src/features/`. Is this correct? Anything I missed?"

Wait for the user to confirm or correct before proceeding.

---

### Step 4: Rewrite all skills and rules

Once confirmed, rewrite the following files to match the detected stack. **Keep the same 7-phase structure** of `dev-workflow` -- only update the project-specific references (tools, commands, patterns, naming).

#### 4a. `.cursor/rules/project-conventions.mdc`

Overwrite this file with project-specific conventions. Include:
- Language and style rules specific to this project.
- Naming conventions (files, classes, functions, components).
- Architecture rules (folder structure, layer responsibilities).
- State management patterns.
- Error handling approach.
- UI/component patterns.
- Import ordering conventions.
- Any project-specific "never do X" rules discovered from existing code.

Use the `globs` frontmatter field to scope the rule to the correct file extensions (e.g. `"**/*.ts,**/*.tsx"` for TypeScript, `"**/*.dart"` for Dart).

#### 4b. `.cursor/skills/dev-workflow/SKILL.md`

Update:
- Phase 2 "Follow project conventions" -- reference the new rule name.
- Phase 3 "Bug scan" -- replace generic items with framework-specific checks (e.g. React: useEffect cleanup, missing deps arrays; Python: context managers, exception handling; Swift: retain cycles, force unwraps).
- Phase 6 "TEST & QA" -- add the project's specific test command.

#### 4c. `.cursor/skills/code-review/SKILL.md`

Add a "Framework-specific checks" section with items relevant to the detected stack. Examples:
- **React**: missing `key` props, stale `useEffect` deps, missing cleanup in effects.
- **Next.js**: missing `loading.tsx`, improper `use client` / `use server`, missing error boundaries.
- **Flutter**: `mounted` checks after `await`, `dispose()` for controllers, `const` constructors.
- **Python**: missing type hints, mutable default args, unhandled exceptions.
- **Swift**: retain cycles, missing `weak self`, force unwraps.
- **Go**: unchecked errors, goroutine leaks, deferred resource cleanup.

#### 4d. `.cursor/skills/refactor/SKILL.md`

Update the "Performance" section with framework-specific items. Examples:
- **React**: `useMemo`/`useCallback` opportunities, component splitting, prop drilling.
- **Flutter**: `const` widgets, `BlocBuilder` scope, keys in lists.
- **Python**: list comprehensions, generators, dataclass vs dict.
- **Go**: interface segregation, error wrapping, channel usage.

#### 4e. `.cursor/skills/qa-and-tests/SKILL.md`

Update:
- **Test dependencies** -- the correct testing libraries for the detected stack.
- **Test boilerplate** -- example test code matching the project's patterns.
- **Run command** -- the project's test command.
- **Test file location** -- where tests live in this project.

#### 4f. `.cursor/skills/qa-and-tests/scripts/run_tests.sh`

Rewrite to use the correct test runner for the project.

---

### Step 5: Summary

After completing all rewrites, report:

1. **Detected stack** -- language, framework, state management, test framework.
2. **Files updated** -- list every file that was created or modified.
3. **New conventions rule** -- name, glob scope, and what it covers.
4. **Test command** -- what to run to execute the test suite.
5. **How to invoke the workflow** -- confirm `/dev-workflow` still works as the entry point.

---

## Important rules

- **Preserve the 7-phase structure** -- only replace project-specific references, never the phases themselves.
- **Ask before rewriting** -- always confirm the detected stack with the user before making changes.
- **Mirror existing code patterns** -- don't impose patterns not already present. Detect and reinforce what already exists.
