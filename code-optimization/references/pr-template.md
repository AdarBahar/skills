# PR template

Change the template to fit the platform. With the description, a reader must be able to check the "pure refactor" claim quickly. The description must also close the issues automatically when the PR merges.

```
Title: Maintainability refactor: <area, or "part 1 of N">

## Summary
This PR refactors <files or area> to make them easier to maintain: <split large
files, moved modules, removed duplicate code>. Behavior and security do not
change. The PR only moves and restructures code.

## What changed
- <path>: <split into X, Y and Z by responsibility> — <n → n lines>
- <path>: <moved a helper into shared/...>
- ...

## Verification
- Tests: `<command>` — they pass before and after the change (the same tests, the same coverage).
- Lint, typecheck and build: `<command>` — they pass.
- App check: <the parts of the app that you used, if the tests do not cover the changed code>
- Behavior: no change (the code moved, and was not written again).
- Security: no change (no change to auth, validation, crypto or permission logic).

## Review notes
<the parts that need a closer look, the files that are riskier, and the reason
for N PRs, if the work has more than one PR>

## Closes
Closes #<tracker>
Closes #<sub-issue>
Closes #<sub-issue>
...
```

## One PR or several PRs

- **One PR** when the changes on the branch are cohesive and a reviewer can read them in one sitting.
- **Several PRs** when the branch is large, has changes in unrelated areas, or has both low-risk structural moves and flagged, riskier changes. Split by area or by risk, so that each PR is easy to review. Each PR closes only the issues that it resolves.

Put a closing keyword for each resolved issue in the description. Then the merge closes the issues automatically.
