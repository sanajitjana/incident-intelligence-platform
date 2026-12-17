# Contributing

Every change, including docs, goes through the same flow: **issue → branch → pull request → review → squash merge**. Nothing is pushed directly to `main`.

## Rules

- Follow `docs/scope.md`. Do not add anything outside the scope lock.
- New idea that is not in the plan? Write it in `PARKING_LOT.md` and go back to the task.
- Stuck for 30 minutes? Write the exact error in `STUCK.md`, move to the next small task, and come back later.
- Never commit secrets (`.env`, API keys, passwords).

## Workflow

### 1. Create an issue
One issue per session or change. Use the **Session** issue template. Copy the session's checklist and its "Done when" line from `docs/plan.md`.

### 2. Create a branch from up-to-date `main`

```powershell
git checkout main
git pull origin main
git checkout -b s02-tools-setup
```

Branch naming:

| Type | Pattern | Example |
|------|---------|---------|
| Plan session | `s<NN>-<short-name>` | `s02-tools-setup` |
| Documentation | `docs/<short-name>` | `docs/contributing-guidelines` |
| Bug fix | `fix/<short-name>` | `fix/dlt-retry-count` |

### 3. Commit

Stage named files only, and check `git status` before committing.

```powershell
git add docs/setup.md .gitignore
git status
git commit -m "S2: add setup notes"
```

Commit message format:
- Plan sessions: `S<NN>: <what changed>`, for example `S12: add DLQ for failed log events`.
- Other changes: a short imperative sentence, for example `Add contribution guidelines`.

### 4. Push and open a pull request

```powershell
git push -u origin s02-tools-setup
```

Open a PR against `main`. Fill in the PR template. The description must contain `Closes #<issue number>` so merging closes the issue.

### 5. Review

Every PR is reviewed before merge. Use at least one of:
- An AI or peer review of the diff.
- A Copilot review requested on the PR.
- A self-review of the **Files changed** tab, using the checklist in the PR template.

Review findings follow the format in `AGENTS.md`: exact file and line, what is wrong, why it matters, and a suggested fix. Fix findings with new commits on the same branch.

### 6. Merge

Use **Squash and merge**, then delete the remote branch on GitHub.

Clean up the local branch after confirming the PR shows as merged:

```powershell
git checkout main
git pull origin main
git branch -D s02-tools-setup
```

Use `-D` (force), not `-d`. A squash merge creates a new commit on `main`, so Git cannot see the original branch commits as merged and `git branch -d` refuses with "not fully merged". Only use `-D` after the PR is confirmed merged, because it deletes unmerged work without a check.

## Definition of done for a PR

- The linked issue's "Done when" condition is met.
- Tests pass, once the project has tests (`mvn test`).
- No secrets, dead code, or unrelated changes in the diff.
- The review is finished and its findings are resolved.
