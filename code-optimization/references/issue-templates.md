# Issue templates

Use these templates as the content for the tracking issue and each sub-issue. Change the field names to fit the platform (GitHub, GitLab, Jira, and others). Keep the issues short and easy to scan. A reviewer must understand each issue in less than one minute.

Keep the word "maintainability" in the title of the tracking issue. A later run of the skill searches for this word to find the tracker.

## Tracking issue (parent)

```
Title: Code maintainability refactor: analysis and plan

## Goal
Make the codebase easier to maintain with pure refactoring. Split large files,
move functions into their own modules, and make the responsibilities of the
files clear. Do not change behavior. Do not change security.

## Scope
<the repo, directory or module that you surveyed, and the parts that are out of scope>

## Method
<how you found the candidates: size, churn and size, duplication, cohesion.
The test, lint and build commands that verify each change.>

## Prioritized items
Each line links a sub-issue. When a sub-issue closes, this list updates.

- [ ] #<n> <path> — <High, Medium or Low> — <the benefit in one line>
- [ ] #<n> <path> — ...

## Expected benefits
<a smaller review surface, clear ownership, easier tests, fewer merge
conflicts. Give specific examples.>

## Risks and notes
<files with no test coverage, items that are riskier than structural changes,
the branch and rollback plan>
```

## Sub-issue (one for each item)

```
Title: Refactor <path>: <the change in a few words>

## Priority
<High, Medium or Low> — <the reason in one line>

## Current state
- Lines: <n>. Functions or classes: <n>.
- Problems: <too large, mixed responsibilities, duplicate logic, and others>
- Test coverage: <full, partial or none. Which tests use this code.>

## Proposed change
<Structural or low-risk cleanup>:
- <for example: split into foo_handlers.ts, foo_db.ts and foo_format.ts by responsibility>
- <for example: move validateX() into shared/validation.ts>
Behavior and security do not change.

## Benefit
<the specific maintainability benefit>

## Plan
1. Run the tests, the lint and the build. Record the passing baseline.
2. <the refactor steps>
3. Add or update tests: <which tests, if any>
4. Run the tests, the lint and the build again. Make sure that the behavior is the same.
5. Write the results in this issue: the test results before and after, and the change in line count.

## Risk level
<Structural: low | Cleanup: low | Flagged: needs approval before the work starts>
```
