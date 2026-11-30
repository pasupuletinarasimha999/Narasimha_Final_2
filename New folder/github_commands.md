# Git & GitHub Commands Quick Reference

Crisp guide to core Git operations, advanced history commands, troubleshooting scenarios, and GitHub CLI.

---

## 1. `git pull` vs `git fetch`

| Command | Behavior |
| :--- | :--- |
| `git fetch` | Downloads remote commits/branches without modifying your local working branch. |
| `git pull` | Runs `git fetch` followed by `git merge` (or `rebase` with `--rebase`) into the current branch. |

---

## 2. Core Areas in Git

- **Working Directory**: Local modified files (before `git add`).
- **Index (Staging Area)**: Staged snapshot ready to commit (after `git add`).
- **HEAD**: Pointer to the current branch or commit.

---

## 3. Advanced Git Commands

| Task | Command | Notes |
| :--- | :--- | :--- |
| **Switch / Create branch** | `git switch -c feat` | Modern replacement for `git checkout -b` |
| **Restore file** | `git restore file.txt` | Discard unstaged changes (`--staged` to unstage) |
| **Rebase** | `git rebase main` | Moves current branch commits onto `main` for linear history |
| **Interactive Rebase** | `git rebase -i HEAD~3` | Reorder, edit, squash (`s`), or drop the last 3 commits |
| **Cherry-Pick** | `git cherry-pick <sha>` | Copies a specific commit onto the current branch |
| **Stash** | `git stash` / `git stash pop` | Temporarily saves uncommitted changes (`git stash list`, `apply`) |
| **Bisect** | `git bisect start` | Binary search for a bug (`git bisect bad`, `git bisect good <sha>`) |
| **Submodules** | `git submodule add <url> <path>` | Embed repo; init with `git submodule update --init --recursive` |
| **Worktree** | `git worktree add ../wt branch` | Check out multiple branches simultaneously in separate folders |
| **Reflog** | `git reflog` | Shows local `HEAD` movement history to recover lost commits |
| **Amend** | `git commit --amend -m "msg"` | Updates the most recent commit message or staged changes |
| **Tag** | `git tag -a v1.0.0 -m "msg"` | Creates annotated tag (`git push origin --tags`) |

### `git reset` vs `git revert`

- **`git reset`** (rewrites local history):
  - `--soft <sha>`: Moves `HEAD` only; keeps staging + working directory.
  - `--mixed <sha>` (default): Moves `HEAD` + resets staging; keeps working directory.
  - `--hard <sha>`: Resets `HEAD`, staging, and working directory (destructive).
- **`git revert <sha>`** (safe for shared branches): Creates a new commit that undoes `<sha>`.

---

## 4. Common Issues & Scenario Solutions

### Merge Conflicts

```bash
git merge feature-branch
# Edit conflicted files, then:
git add <resolved-file>
git commit
```

### Detached `HEAD` State

```bash
git switch -c recovered-branch
```

### Committed to the Wrong Branch

```bash
git log -n 1 --oneline           # copy <commit_hash>
git switch correct_branch
git cherry-pick <commit_hash>
git switch wrong_branch
git reset --hard HEAD~1
```

### Recover a Deleted Branch

```bash
git reflog                       # find last commit <sha>
git switch -c restored_branch <sha>
```

### Split Last Commit into Two

```bash
git reset HEAD^                  # uncommit, keep changes in working dir
git add part1 && git commit -m "First part"
git add part2 && git commit -m "Second part"
```

### Change Commit Author

```bash
git commit --amend --author="New Author <new@example.com>" --no-edit
```

### Remove Large/Sensitive File from History

> Prefer `git filter-repo` (recommended over legacy `git filter-branch`).

```bash
# Using git-filter-repo (pip install git-filter-repo)
git filter-repo --path path/to/secret_or_large_file --invert-paths
git push origin --force --all
```

### Sync a Fork with Upstream

```bash
git remote add upstream <upstream_repo_url>
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

## 5. GitHub CLI (`gh`) Essentials

```bash
gh auth login
gh repo clone owner/repo
gh pr create --title "feat: add auth" --body "Summary..." --base main
gh pr list
gh pr checkout 42
gh workflow run ci.yml
```
