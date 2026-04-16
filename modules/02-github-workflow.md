# Module 02 — GitHub Workflow

**Estimated time:** 60 minutes.
**Goal:** you can work on features in branches, write disciplined commit messages, open and merge your own Pull Requests, and recover from common mistakes without destroying history.

---

## Prerequisites

- Module 00 complete. `git` works locally and you have pushed to GitHub at least once.
- You understand that Git tracks snapshots, not files.

---

## Concepts to understand before starting

### A. The three states of a file

| State        | Meaning                                                      |
| ------------ | ------------------------------------------------------------ |
| **Modified** | Changed on disk, not staged yet.                             |
| **Staged**   | Added to the next commit with `git add`, not committed yet.  |
| **Committed**| Saved to Git history.                                        |

The `git add` step exists so that you can commit **some** of your changes and leave others for a later commit. Use this. Do not get into the habit of `git add .` on every change.

### B. Local vs. remote

- `origin` is the conventional name for the remote repository on GitHub.
- `git push` sends commits from your machine to GitHub.
- `git pull` fetches commits from GitHub and merges them into your current branch.
- `git fetch` fetches without merging. Prefer `git fetch` + explicit merge when you want to review changes first.

### C. Why branches

`main` is the branch anyone grading your work will look at. It must always work. If you experiment on `main` and break it, your submission is broken.

A feature branch is an isolated copy of `main` where you can break things safely. When the feature works, you merge it into `main` with a Pull Request.

### D. Conventional commit prefixes

Every commit message in this course starts with one of:

| Prefix      | When to use it                                           |
| ----------- | -------------------------------------------------------- |
| `feat:`     | A new user-visible feature.                              |
| `fix:`      | A bug fix that changes behavior.                         |
| `refactor:` | Internal restructuring with no behavior change.          |
| `docs:`     | README, comments, or booklet-level changes.              |
| `style:`    | Whitespace, formatting, class reordering. No logic.      |
| `chore:`    | Tooling, config, `.gitignore`, dependency bumps.         |
| `test:`     | Adding or changing tests.                                |

Format: `prefix(scope): short imperative summary`.

Good: `feat(products): add image preview to form`
Bad: `updates`, `fixed bug`, `progress`, `wip`.

The scope is optional but strongly recommended for this course. Use `login`, `dashboard`, `products`, `categories`, or `firestore`.

---

## Implementation steps

### 1. Verify your local setup

```bash
git status
git log --oneline
git remote -v
```

You should see one commit from Module 00, and `origin` pointing at your GitHub URL. If not, fix before continuing.

### 2. Create a feature branch

Pick the module you are about to work on. For this module, use a demonstration branch:

```bash
git checkout -b chore/github-workflow-demo
```

`-b` creates the branch and switches to it. You are now isolated from `main`.

### 3. Make a small, self-contained change

Edit `README.md`. Add a line at the bottom:

```markdown
_Workflow verified on <today's date>._
```

Check what Git sees:

```bash
git status
git diff
```

`git diff` shows you exactly what you changed. Read it before every commit. If the diff contains something you did not intend (a stray log line, an unintended file), do not commit it yet — `git restore <file>` discards that change, or stage only the lines you want with `git add -p`.

### 4. Stage and commit

```bash
git add README.md
git commit -m "docs(readme): verify workflow branch flow"
```

Why the scope `(readme)`: because this change only touches the README. If you had also fixed a typo in `dashboard.html`, that would be a separate commit with scope `(dashboard)`. **One logical change per commit.**

### 5. Push the branch

```bash
git push -u origin chore/github-workflow-demo
```

`-u` tells Git to remember the upstream. After the first push, future pushes on this branch are just `git push`.

### 6. Open a Pull Request

- Go to your repo on GitHub. A yellow banner offers "Compare & pull request" — click it.
- Base: `main`. Compare: `chore/github-workflow-demo`.
- Title: the same as your commit message.
- Description: two or three lines describing **what** changed and **why**. Not **how** — Git already shows the how in the diff.

Example description:

```markdown
## Summary
- Added a verification line to README to exercise the PR workflow.

## Why
Practice running a change through a feature branch → PR → merge loop before real feature work starts.
```

### 7. Self-review, then merge

Open the "Files changed" tab on the PR. Read the diff again. This is the single most undervalued habit in software engineering: **review your own PRs as if someone else wrote them.** You will catch mistakes that you did not see while writing.

Click **Merge pull request**. Choose **Squash and merge** for this course, because it keeps `main`'s history readable — one commit per feature, not one commit per "fix typo" edit.

### 8. Clean up

```bash
git checkout main
git pull
git branch -d chore/github-workflow-demo
git push origin --delete chore/github-workflow-demo
```

Leaving stale branches around is like leaving stale files on disk: harmless but noisy.

---

## Branch naming rules for the rest of the course

| Type     | Pattern                          | Example                         |
| -------- | -------------------------------- | ------------------------------- |
| Feature  | `feat/<scope>-<short-desc>`      | `feat/login-lockout`            |
| Fix      | `fix/<scope>-<short-desc>`       | `fix/products-focus-trap`       |
| Refactor | `refactor/<scope>-<short-desc>`  | `refactor/firestore-error-map`  |
| Docs     | `docs/<short-desc>`              | `docs/readme-data-model`        |

One feature branch per module is a reasonable default. Do not mix product CRUD work with category CRUD work on the same branch.

---

## Recovery cheat sheet

| Situation                                                    | Command                                                                 |
| ------------------------------------------------------------ | ----------------------------------------------------------------------- |
| I committed to the wrong branch                              | `git log -1` to find SHA → `git checkout <right-branch>` → `git cherry-pick <SHA>` → back to wrong branch → `git reset --hard HEAD~1` |
| I want to undo the last commit but keep the changes          | `git reset --soft HEAD~1`                                               |
| I want to completely discard local changes to a file         | `git restore <file>`                                                    |
| I pushed `.env` to GitHub                                    | Rotate Firebase keys immediately, then `git rm --cached .env` + commit. History is still public — consider rewriting with `git filter-repo` (ask an instructor first). |
| I need to pause work and switch tasks                        | `git stash` → switch → `git stash pop` when back                        |
| The PR has conflicts with `main`                             | `git checkout main` → `git pull` → `git checkout <your-branch>` → `git merge main` → resolve → commit |

Never use `git push --force` on `main`. Ever. On your own feature branch, `git push --force-with-lease` is acceptable if you intentionally rewrote history.

---

## Expected output

- You have at least two commits on `main`, one from Module 00 and one from this module's PR.
- Your Pull Request exists, is merged, and is closed.
- Your demo branch no longer exists locally or on GitHub.
- Running `git log --oneline` on `main` shows clean messages with Conventional Commit prefixes.

---

## Common mistakes

- **`git add .`** when you meant to stage one file. Use `git add <file>` or `git add -p` to stage interactively.
- **Long-running feature branches.** A branch that has lived for two weeks will have painful merge conflicts. Merge to `main` when the feature is done, not when the course is over.
- **Committing build output.** Nothing in `node_modules/`, `dist/`, or `.firebase/` should ever appear in `git status`. If it does, your `.gitignore` is wrong.
- **Mixing formatting and logic changes in one commit.** When the formatter touches 200 lines and you also changed one real line, the real change is invisible in the diff. Split them.

---

## Challenge

1. Create a branch `chore/gitignore-tighten`. Add two more rules to `.gitignore` that protect you against macOS and Windows junk files not already covered. Explain **each rule you added** in the PR description. Merge the PR.
2. Open the merged commit on GitHub. Screenshot the "Files changed" view. Save the screenshot to `design/figma-export/workflow-proof.png` (we will reuse this folder).
3. In your next commit, write a message that describes what the screenshot shows, in one sentence, without using the word "screenshot."

If you cannot do this from memory by Module 10, you will be slow. Branching, committing, PR'ing, and merging must feel reflexive before CRUD work begins.
