---
name: refactor
description: Refactor code for cleanliness, consistency, and maintainability without changing behavior. Use when the user asks to clean up code, reduce duplication, or improve structure, or when invoked as part of the dev-workflow.
---

# Refactor

Improve code structure, readability, and consistency without changing behavior. Language-agnostic.

## When to Use

- User asks to refactor, clean up, or improve code structure.
- Part of the dev-workflow (Phase 4: Refactor).
- After a feature is working but the code needs tidying.

## Instructions

### 1. Read the code

- Read the full current state of each file to refactor.
- Understand the purpose and behavior before changing anything.

### 2. Refactoring checklist

Work through each item. Only apply changes that improve the code -- skip items that don't apply.

#### Naming
- Are variable/function/class names descriptive and consistent with surrounding code?
- Do boolean variables/getters read naturally? (e.g. `isLoading`, `hasError`, `shouldRetry`).
- Do functions describe what they do? (e.g. `calculateTotal` not `process`, `fetchUserProfile` not `getData`).

#### Duplication
- Is any logic copy-pasted across files or within a file?
- Can duplicated patterns be extracted into a shared function, component, class, or utility?
- Can similar code paths be consolidated with parameters or configuration?

#### Decomposition
- Are any functions/methods longer than ~40-50 lines? Break them into smaller, focused functions.
- Are any classes or components doing too many things? Split by responsibility.
- Is nesting too deep (5+ levels)? Flatten with early returns, extraction, or guard clauses.

#### Dead code
- Remove unused imports/includes.
- Remove unused variables, functions, parameters, and types.
- Remove commented-out code (it's in git history if needed).
- Remove redundant checks (e.g. null checks on non-nullable types).

#### Constants and magic values
- Replace magic numbers with named constants.
- Replace repeated string literals with constants or enums.
- Replace hardcoded configuration with environment variables or config files where appropriate.

#### Consistency
- Match the code style of the surrounding codebase (indentation, formatting, patterns).
- Use the same patterns for similar operations throughout the codebase.
- Ensure imports/includes are organized consistently.

#### Performance
- Avoid unnecessary allocations or computations inside hot paths (loops, render functions, request handlers).
- Cache expensive computations where appropriate.
- Use lazy initialization for heavy resources.

### 3. Verify behavior preserved

After refactoring:

- Run `ReadLints` on all changed files -- zero new errors.
- Mentally trace the happy path to confirm behavior is identical.
- If tests exist, run them to confirm nothing broke.

### 4. Report

- List what was refactored and why.
- Confirm lints pass and behavior is unchanged.
