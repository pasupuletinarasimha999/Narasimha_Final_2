# Git Branching Strategies (Git Flow & Alternatives)

Crisp guide to **Git Flow**, workflow commands, and modern branching alternatives.

---

## 1. Git Flow Branch Types

| Branch | Purpose | Branched From | Merged Into |
| :--- | :--- | :--- | :--- |
| `main` | Production-ready stable code | — | — |
| `develop` | Integration branch for next release | `main` | `release/*` |
| `feature/*` | New features (e.g., `feature/user-auth`) | `develop` | `develop` |
| `release/*` | Release prep & QA (e.g., `release/1.0.0`) | `develop` | `main` & `develop` |
| `hotfix/*` | Urgent prod fixes (e.g., `hotfix/critical-bug`) | `main` | `main` & `develop` |

---

## 2. Git Flow Workflow Commands

### Feature Branch

```bash
# Start feature
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# Commit work
git add .
git commit -m "Implement user authentication"

# Finish feature
git checkout develop
git pull origin develop
git merge --no-ff feature/user-authentication
git push origin develop
git branch -d feature/user-authentication
```

### Release Branch

```bash
# Prepare release
git checkout develop
git pull origin develop
git checkout -b release/1.0.0
# Apply final bug fixes and bump version, then commit

# Release to main & tag
git checkout main
git pull origin main
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin main --tags

# Sync back to develop
git checkout develop
git pull origin develop
git merge --no-ff release/1.0.0
git push origin develop
git branch -d release/1.0.0
```

### Hotfix Branch

```bash
# Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug-fix
git add .
git commit -m "Fix critical bug"

# Merge to main & tag
git checkout main
git merge --no-ff hotfix/critical-bug-fix
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git push origin main --tags

# Sync back to develop
git checkout develop
git pull origin develop
git merge --no-ff hotfix/critical-bug-fix
git push origin develop
git branch -d hotfix/critical-bug-fix
```

---

## 3. Branching Strategy Comparison

| Strategy | Best For | Key Idea |
| :--- | :--- | :--- |
| **Git Flow** | Versioned releases, scheduled cycles | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` |
| **GitHub Flow** | Continuous deployment / SaaS | Only `main` + short-lived `feature/*` PRs merged directly to `main` |
| **Trunk-Based** | High-velocity CI/CD teams | Direct commits or <1-day branches to `main` behind feature flags |

---

## 4. Cleanup & Merge Options

```bash
# Delete local and remote branch
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication

# Merge strategies
git merge --no-ff feature/x      # preserve branch merge commit
git merge --squash feature/x     # combine feature commits into one staged change
```
