---
name: code-review
description: Review code changes for bugs, edge cases, and correctness. Use when the user asks for a code review, wants a second look, or when invoked as part of the dev-workflow.
---

# Code Review

Systematically review code changes to catch bugs, missing edge cases, and correctness issues. Language-agnostic.

## When to Use

- User asks for a code review or "second look".
- Part of the dev-workflow (Phase 3: Self-Review).
- After a significant change before committing.

## Instructions

### 1. Gather the changes

- Read the full current state of every changed file (not just the diff).
- If this is a standalone review (not part of dev-workflow), ask the user which files or changes to review, or check `git diff` / `git status`.

### 2. Correctness check

For each changed file, verify:

- **Logic** -- Are conditions correct? Are comparisons right (`==` vs `!=`, `<` vs `<=`)? Is boolean logic correct?
- **Null/undefined safety** -- Are nullable values checked before use? Are there unsafe type coercions or force unwraps?
- **Async safety** -- Are promises/futures awaited? Are there race conditions? Is cleanup handled when async operations are cancelled or components are unmounted?
- **State management** -- Is state updated correctly? Are there stale references? Is state cleaned up on teardown?
- **Error handling** -- Are errors caught and handled? Are both success and failure paths covered? Are errors logged or surfaced to the user?
- **Resource cleanup** -- Are connections, listeners, subscriptions, timers, and controllers properly cleaned up/disposed/unsubscribed?
- **Security** -- Is user input validated? Are there SQL injection, XSS, or path traversal risks? Are secrets hardcoded?

### 3. Edge cases

Consider whether the code handles:

- **Empty data** -- Empty collections, null values, empty strings, undefined properties.
- **Boundary values** -- Zero, negative numbers, very large numbers, max-length strings, special characters.
- **User states** -- First-time user, logged out, no network, permissions denied, expired session.
- **UI states** -- Loading, error, empty, success. Keyboard open/closed, small/large screens.
- **Concurrency** -- Rapid user actions (double-clicks), multiple concurrent requests, out-of-order responses.

### 4. Report

After reviewing, do one of:

- **If issues found** -- Fix them immediately (if you have write access). List what was fixed.
- **If standalone review** -- List findings as a numbered list with file, line, and description. Categorize as: **Bug**, **Edge case**, **Suggestion**, or **Nit**.
- **If clean** -- State that the review passed with no issues.
