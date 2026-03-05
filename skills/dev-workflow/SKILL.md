---
name: dev-workflow
description: Full development workflow for any task or fix. Accepts a task description and optional images, then orchestrates planning, implementation, self-review, refactoring, final review, and QA testing. Use when the user provides a task, bug report, or feature request and wants structured end-to-end execution.
---

# Dev Workflow

Structured development workflow that takes a task from description to tested, reviewed code. Works with any language, framework, or project.

## When to Use

- User provides a task, bug, or feature request to implement.
- User shares screenshots or design specs with instructions.
- User wants a structured, multi-phase approach (plan -> build -> review -> refactor -> test).
- User says "dev workflow", "full workflow", or "work on this task".

## Workflow Phases

Execute these phases **in order**. Do NOT skip phases. After each phase, briefly state what was done before moving to the next.

---

### Phase 1: PLAN

**Goal**: Understand the task fully and create an actionable plan before writing any code.

1. **Read the task** -- Parse the user's description and any attached images/screenshots.
2. **Explore the codebase** -- Read all files relevant to the task. Understand the current state, dependencies, and patterns used.
3. **Identify scope** -- List which files need to be created, modified, or deleted.
4. **Create a plan** -- Use the todo list tool to create actionable, ordered steps. Each step should be specific (e.g. "Add null check in `loadUser`" not "Fix the user loading").
5. **Present the plan** -- Show the plan to the user. Include:
   - Summary of what needs to change and why.
   - List of files affected.
   - Any questions or ambiguities.
6. **Wait for approval** -- Ask the user if the plan looks good before proceeding. If they have feedback, revise the plan.

**Do NOT write any code in this phase.**

---

### Phase 2: IMPLEMENT

**Goal**: Execute the plan, writing clean code that follows project conventions.

1. **Follow the plan** -- Work through the todo items in order. Mark each as `in_progress` then `completed`.
2. **Read before editing** -- Always read a file before modifying it. Never edit blindly.
3. **Follow project conventions** -- Match existing code style, patterns, naming, imports, and structure. Check the `project-conventions` rule if one exists.
4. **Check lints** -- After each file edit, run `ReadLints` on the edited file. Fix any new linter errors immediately.
5. **Small, focused changes** -- Each edit should do one thing. Don't mix unrelated changes.

---

### Phase 3: SELF-REVIEW

**Goal**: Catch bugs, missing edge cases, and mistakes before the user sees them.

Invoke the **code-review** skill mentally (follow its instructions):

1. **Re-read every changed file** -- Read the full current state of each file you modified (not just the diff).
2. **Check against the plan** -- Verify every planned item was implemented.
3. **Bug scan** -- Look for:
   - Null/undefined safety issues (missing null checks, unsafe type coercions).
   - Off-by-one errors, wrong conditions, inverted logic.
   - Resource leaks (unclosed connections, missing cleanup, dangling listeners).
   - Unhandled error paths (missing catch blocks, ignored error returns).
   - Async safety issues (race conditions, missing awaits, stale references).
4. **Edge cases** -- Consider: empty collections, null/nil/undefined data, very long strings, no network, first-time user, concurrent access.
5. **Lint check** -- Run `ReadLints` on all changed files one more time.
6. **Fix all issues found** -- Apply fixes immediately. Don't just list problems -- resolve them.

---

### Phase 4: REFACTOR

**Goal**: Clean up the implementation without changing behavior.

Invoke the **refactor** skill mentally (follow its instructions):

1. **Naming** -- Are variables, functions, classes, and files named clearly and consistently with the rest of the codebase?
2. **Duplication** -- Is any logic duplicated that could be extracted into a shared function or component?
3. **Dead code** -- Remove unused imports, variables, functions, or commented-out code.
4. **Structure** -- Are functions/components too long? Should any logic be extracted into smaller, focused units?
5. **Constants** -- Are there magic numbers or repeated strings that should be constants?
6. **Consistency** -- Does the new code follow the same patterns as surrounding code?

Apply refactorings. Do NOT change behavior -- only structure and cleanliness.

---

### Phase 5: FINAL REVIEW

**Goal**: One last pass to make sure the refactor didn't break anything.

1. **Re-read all changed files** -- Full read, not skimming.
2. **Run lints** -- `ReadLints` on every changed file. Zero new errors.
3. **Verify behavior preserved** -- Confirm the refactor didn't accidentally change logic, remove needed code, or introduce issues.
4. **Quick diff summary** -- Mentally summarize all changes made across all phases.

If any issues are found, fix them now.

---

### Phase 6: TEST & QA

**Goal**: Write tests and provide a manual QA checklist.

Invoke the **qa-and-tests** skill:

1. **Check test dependencies** -- Ensure the project has the necessary testing libraries installed.
2. **Write tests** -- Unit tests for business logic, integration/component tests for UI or API changes. Follow existing test patterns in the project.
3. **Run the test suite** -- Use the project's test command. Fix any failures.
4. **QA checklist** -- Provide a numbered manual QA checklist:
   - Happy path steps.
   - Edge cases to verify.
   - Regression areas to check.
   - Platforms/environments if relevant.

---

### Phase 7: SUMMARY

Provide a final summary to the user:

1. **What was done** -- Brief description of the changes.
2. **Files changed** -- List of all created/modified/deleted files.
3. **Tests added** -- What tests were written and that they pass.
4. **QA checklist** -- The manual testing checklist from Phase 6.
5. **Any notes** -- Caveats, follow-ups, or things the user should know.
