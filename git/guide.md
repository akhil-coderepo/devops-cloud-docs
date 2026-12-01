# Git — Complete End-to-End Guide

Source code management with Git: local mechanics, remotes (GitHub / GitLab / Bitbucket), workflows, security, secret scanning, submodules, and ops. Interviews: [interview-questions.md](./interview-questions.md).

---

## Contents

- [1. What Git is & problem it solves](#1-what-git-is--problem-it-solves)
- [2. Install & first-time config](#2-install--first-time-config)
- [3. Core model — working tree, index, commits, objects](#3-core-model--working-tree-index-commits-objects)
- [4. Create a repository](#4-create-a-repository)
- [5. Stage, commit, status, diff, log](#5-stage-commit-status-diff-log)
- [6. Referencing commits (refs, HEAD, tags)](#6-referencing-commits-refs-head-tags)
- [7. Branches — create, switch, list, delete](#7-branches--create-switch-list-delete)
- [8. main vs master (default branch)](#8-main-vs-master-default-branch)
- [9. Merge, rebase, cherry-pick, revert, reset](#9-merge-rebase-cherry-pick-revert-reset)
- [10. Stash](#10-stash)
- [11. Remotes — clone, fetch, pull, push](#11-remotes--clone-fetch-pull-push)
- [12. GitHub vs GitLab vs Bitbucket](#12-github-vs-gitlab-vs-bitbucket)
- [13. Users, access & permissions on platforms](#13-users-access--permissions-on-platforms)
- [14. Protected branches](#14-protected-branches)
- [15. Security best practices](#15-security-best-practices)
- [16. Secret / repo scanners (gitleaks & platform scanning)](#16-secret--repo-scanners-gitleaks--platform-scanning)
- [17. Standard workflows](#17-standard-workflows)
- [18. Git versions & releasing](#18-git-versions--releasing)
- [19. Git tree & object database](#19-git-tree--object-database)
- [20. Git submodules](#20-git-submodules)
- [21. .gitignore, hooks, LFS, worktree, bisect, reflog](#21-gitignore-hooks-lfs-worktree-bisect-reflog)
- [22. Useful command cheat sheet](#22-useful-command-cheat-sheet)
- [23. Troubleshooting](#23-troubleshooting)
- [24. Interview soundbite](#24-interview-soundbite)

---

## 1. What Git is & problem it solves

**Git** is a distributed **version control system (VCS)**. Every clone has full history. You commit locally, then sync with remotes.

| Problem | Git solves it by |
|---------|------------------|
| “Who changed this and when?” | History, `git log`, `git blame` |
| Overwriting each other’s work | Branches + merge/rebase |
| Shipping broken code with no undo | Commits, revert, tags |
| Single central SPOF for all work | Distributed clones |
| Unclear release contents | Tags / releases on platforms |

**SCM products** (host Git + UI + permissions + CI):

- **GitHub**  
- **GitLab**  
- **Bitbucket** (Atlassian)  
- Also: Azure Repos, CodeCommit, Gitea, etc.

Git ≠ GitHub. Git is the tool; GitHub/GitLab/Bitbucket are hosting platforms.

---

## 2. Install & first-time config

### Install

```bash
# Windows: https://git-scm.com/download/win  or  winget install Git.Git
# macOS
brew install git
# Ubuntu/Debian
sudo apt update && sudo apt install -y git
git --version
```

### Identity (required for commits)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@company.com"
git config --global init.defaultBranch main   # new repos default to main
git config --global core.editor "code --wait" # optional
git config --global pull.rebase false         # or true if team prefers rebase pulls
git config --list --show-origin
```

| Scope | File |
|-------|------|
| `--system` | all users on machine |
| `--global` | your user (`~/.gitconfig`) |
| (local) | this repo (`.git/config`) |

### SSH key for platforms (recommended)

```bash
ssh-keygen -t ed25519 -C "you@company.com"
# add ~/.ssh/id_ed25519.pub to GitHub/GitLab/Bitbucket → SSH keys
ssh -T git@github.com
```

HTTPS remotes use PATs/app passwords instead of account password.

---

## 3. Core model — working tree, index, commits, objects

```text
Working directory  --git add-->  Staging (Index)  --git commit-->  Local repo (.git)
                                                                      |
                                                                   git push
                                                                      ▼
                                                              Remote (origin)
```

| Area | Meaning |
|------|---------|
| **Working tree** | Files you edit |
| **Index / stage** | Snapshot prepared for next commit |
| **Commit** | Immutable snapshot + parent(s) + metadata |
| **`.git`** | Object DB + refs |

Three states of a file: **modified** → **staged** → **committed**.

---

## 4. Create a repository

### Local empty repo

```bash
mkdir myapp && cd myapp
git init
# creates .git/
echo "# myapp" > README.md
git add README.md
git commit -m "Initial commit"
```

### Create on platform then clone

**GitHub:** New repository → don’t add README if you already have local history (or do and pull first).  

```bash
git remote add origin git@github.com:ORG/myapp.git
git push -u origin main
```

**GitLab / Bitbucket:** same idea — create project/repo in UI → clone URL → `git remote add` / `git clone`.

### Clone existing

```bash
git clone git@github.com:ORG/myapp.git
cd myapp
git clone --depth 1 <url>    # shallow (CI sometimes)
```

### Fork (platform concept)

Copy of a repo under your account (GitHub/GitLab). You push to **your fork**, open PR/MR to **upstream**.

---

## 5. Stage, commit, status, diff, log

### Daily loop

```bash
git status
git status -sb                 # short
git add file.txt               # stage one file
git add .                      # stage all (careful)
git add -p                     # stage hunks interactively
git restore --staged file.txt  # unstage (modern)
# older: git reset HEAD file.txt
git commit -m "Explain why this change exists"
git commit --amend             # fix last commit (only if not pushed / team OK)
```

**Good commit message:** why, not only what. Conventional style example: `fix: handle null token in auth middleware`.

### Diff

```bash
git diff                 # working tree vs index (unstaged)
git diff --staged        # index vs last commit (staged)
git diff main...feature  # changes on feature since diverge from main
git diff abc123 def456   # between commits
```

### Log

```bash
git log
git log --oneline --graph --decorate --all
git log -S "password" --oneline      # pickaxe: commits that changed that string
git log --since="2026-01-01" --author="Akhil"
git log -p -1                        # patch for latest
git show HEAD                        # commit + diff
git blame path/to/file.py
```

---

## 6. Referencing commits (refs, HEAD, tags)

| Ref | Meaning |
|-----|---------|
| `HEAD` | Current commit you’re on |
| `HEAD~1` / `HEAD^` | Parent |
| `abc1234` | Short SHA |
| `main` | Branch tip named main |
| `origin/main` | Last known main on remote |
| `v1.2.0` | Tag |

```bash
git rev-parse HEAD
git cat-file -t abc1234      # commit | tree | blob | tag
git checkout abc1234         # detached HEAD (read-only experiments)
git switch -c recover abc1234
```

### Tags

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
git push origin --tags
```

---

## 7. Branches — create, switch, list, delete

```bash
git branch                       # local list
git branch -a                    # local + remote-tracking
git branch feature/login
git switch feature/login         # preferred
git switch -c feature/login      # create + switch
# older: git checkout -b feature/login

git branch -d feature/login      # delete merged
git branch -D feature/login      # force delete
git push origin --delete feature/login
```

**One commit can be on many branches** (branches are movable pointers).

---

## 8. main vs master (default branch)

| Name | When you see it |
|------|-----------------|
| **`master`** | Historic Git default for decades; many old repos and tutorials |
| **`main`** | Current industry / GitHub default for **new** repos (inclusive naming) |

**When is default `main`?**

- Git **2.28+** supports `init.defaultBranch`; GitHub/GitLab/Bitbucket set **main** for new projects.  
- Your global: `git config --global init.defaultBranch main`

**When is default `master`?**

- Older Git without that config  
- Repos created years ago and never renamed  
- Some orgs that never migrated  

**Rename locally + remote (example):**

```bash
git branch -m master main
git push -u origin main
# On GitHub: Settings → Default branch → main
# then delete old remote master if unused
git push origin --delete master
```

**Interview line:** Functionally identical branch names; **main** is the modern default; **master** remains on legacy repos.

---

## 9. Merge, rebase, cherry-pick, revert, reset

### Merge

```bash
git switch main
git merge feature/login          # creates merge commit if needed
git merge --no-ff feature/login  # always merge commit (visible history)
```

Conflicts: fix files → `git add` → `git merge --continue` (or commit).

### Rebase

Replay your commits on top of another tip — linear history.

```bash
git switch feature/login
git fetch origin
git rebase origin/main
# fix conflicts → git add → git rebase --continue
git rebase --abort               # give up
git push --force-with-lease      # if branch already pushed (coordinate!)
```

**Interactive rebase** (edit/squash):

```bash
git rebase -i HEAD~3
```

**Rule:** Don’t rebase commits already shared on `main` unless the team agrees. Prefer rebase for **feature branches**.

### Cherry-pick

```bash
git cherry-pick abc1234
git cherry-pick -x abc1234       # note source SHA in message
```

### Revert (safe undo on shared history)

```bash
git revert HEAD                  # new commit that undoes last
git revert abc1234
```

### Reset (moves branch pointer — dangerous if pushed)

```bash
git reset --soft HEAD~1          # undo commit, keep staged
git reset --mixed HEAD~1         # undo commit, keep files unstaged (default)
git reset --hard HEAD~1          # discard commit + working changes (destructive)
```

Prefer **revert** on `main`; **reset** only on private branches.

---

## 10. Stash

Save dirty work without committing.

```bash
git stash push -m "wip: login form"
git stash list
git stash show -p stash@{0}
git stash pop                    # apply + drop
git stash apply stash@{0}        # apply keep stash
git stash drop stash@{0}
git stash clear
git stash push -u -m "include untracked"   # -u untracked
```

Use before switching branches when you aren’t ready to commit.

---

## 11. Remotes — clone, fetch, pull, push

```bash
git remote -v
git remote add origin git@github.com:ORG/repo.git
git remote add upstream git@github.com:OTHER/repo.git   # fork workflow

git fetch origin
git fetch --all --prune
git pull origin main             # fetch + merge (or rebase if configured)
git pull --rebase origin main

git push -u origin main
git push origin HEAD
git push --force-with-lease      # safer than --force
```

| Command | Effect |
|---------|--------|
| `fetch` | Update remote-tracking refs only |
| `pull` | fetch + integrate into current branch |
| `push` | send local commits to remote |

---

## 12. GitHub vs GitLab vs Bitbucket

| Topic | GitHub | GitLab | Bitbucket |
|-------|--------|--------|-----------|
| Owner | Microsoft | GitLab Inc. | Atlassian |
| PR / MR name | **Pull Request** | **Merge Request** | Pull Request |
| CI | GitHub Actions | GitLab CI (built-in `.gitlab-ci.yml`) | Pipelines / Pipes |
| Free private repos | Yes (limits) | Yes (limits) | Yes (limits; workspace model) |
| Strength | Open source + Actions ecosystem | All-in-one DevOps (issues, CI, registry, scan) | Jira / Atlassian integration |
| Self-host | Enterprise Server / GHES | **Strong** self-managed | Data Center |
| Packages | Packages / GHCR | Container/npm/etc. registry | Limited vs GitLab |
| Security | Dependabot, secret scanning, code scanning | SAST/dependency/secret in product tiers | Via Atlassian + integrations |

All three speak **Git** over SSH/HTTPS. Daily commands identical; UI names and CI differ.

---

## 13. Users, access & permissions on platforms

Git itself has **no multi-user ACL** inside `.git` — permissions live on the **hosting product** (and OS file perms locally).

### Typical layers

| Layer | Examples |
|-------|----------|
| Org / Workspace | Company account |
| Team / Group | `backend-devs` |
| Repository roles | Read / Triage / Write / Maintain / Admin (GitHub names) |
| Deploy keys / machine users | CI push or read-only |

### Add a user (concept)

1. Invite user to org/group (email).  
2. Grant team access to repo.  
3. User adds SSH key or PAT.  
4. Clone and push within role limits.  

### GitHub role sketch

| Role | Can |
|------|-----|
| Read | Clone, PR comment |
| Write | Push to non-protected branches |
| Maintain / Admin | Settings, protect branches, secrets |

GitLab: Guest → Reporter → Developer → Maintainer → Owner.  
Bitbucket: similar Read / Write / Admin on workspace/repo.

**Never** share one personal account for CI — use deploy keys, machine users, or OIDC to cloud.

---

## 14. Protected branches

Lock `main`/`master`/`release/*` so nobody force-pushes raw commits.

### What protection usually includes

- No direct push (require PR/MR)  
- Required reviews (N approvals)  
- Required status checks (CI + Sonar + scanners green)  
- No force push / no delete  
- Require linear history (optional)  
- Restrict who can push/merge  
- Require signed commits (optional)  

### GitHub

Settings → Branches → **Add branch ruleset** / classic branch protection → pattern `main`.

### GitLab

Settings → Repository → **Protected branches** → `main` → Allowed to merge/push = Maintainers; enable code owner approval if used.

### Bitbucket

Repository settings → **Branch permissions** / branching model → prevent rewrite on `main`.

```text
Developer → feature branch → PR/MR → checks + reviews → merge to main
```

---

## 15. Security best practices

1. **Protected default branch** + required reviews/checks  
2. **Least privilege** access; remove leavers promptly  
3. **SSH keys / PATs** with expiry; never embed passwords  
4. **Secret scanning** in CI + platform native scanning  
5. **No secrets in Git history** — use vault/CI secrets; rotate if leaked  
6. **Signed commits/tags** (`gpg`/`ssh` signing) for release integrity  
7. **`.gitignore`** build artifacts, `.env`, keys, IDE junk  
8. **Dependabot / renovate** for dependency PRs  
9. **CODEOWNERS** for critical paths  
10. Avoid `git push --force` on shared branches; use `--force-with-lease`  
11. Enable **2FA** on GitHub/GitLab/Bitbucket  
12. Review third-party GitHub Apps / OAuth scopes  

---

## 16. Secret / repo scanners (gitleaks & platform scanning)

Modern security expectation: **scan the repository** (and history) for API keys, tokens, private keys.

### Platform built-ins

| Platform | Feature |
|----------|---------|
| GitHub | **Secret scanning** (+ push protection on supported plans) |
| GitLab | **Secret Detection** jobs / security scanners |
| Bitbucket | Via pipelines + marketplace scanners |

### gitleaks (popular open-source)

```bash
# Install: https://github.com/gitleaks/gitleaks
gitleaks detect --source . -v
gitleaks detect --source . --report-path gitleaks-report.json
# Scan full git history
gitleaks detect --source . --log-opts="--all"
```

### trufflehog / git-secrets (also common)

```bash
# trufflehog filesystem/git
trufflehog git file://. --only-verified
```

### CI example (conceptual)

```yaml
# GitHub Actions sketch
- uses: gitleaks/gitleaks-action@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### If a secret was committed

1. **Rotate/revoke** the secret immediately (assume compromised).  
2. Remove from history (`git filter-repo` / BFG) only after rotation — history rewrite is disruptive.  
3. Add to `.gitignore` / pre-commit hook so it can’t return.  

**Pre-commit hook** (local prevention) + **CI scanner** (enforcement) + **platform push protection** (server-side) = defense in depth.

---

## 17. Standard workflows

### GitHub Flow (simple)

```text
main (protected) ← PR ← feature/* 
deploy from main
```

### Git Flow (classic — heavier)

```text
main/master = production
develop = integration
feature/* → develop
release/* → main + develop
hotfix/* → main + develop
```

### Trunk-based

Short-lived branches, frequent merges to `main`, feature flags.

### Forking workflow

Fork → clone → branch → push fork → PR to upstream (open source).

Pick **one** team workflow and document it in `CONTRIBUTING.md`.

---

## 18. Git versions & releasing

**Git the tool** has versions: `git --version` → e.g. `2.47.x`. Newer Git adds safer defaults (`init.defaultBranch`, better `clone`, etc.).

**Your software versions** are usually:

```bash
git tag -a v2.1.0 -m "v2.1.0"
git push origin v2.1.0
```

Platforms turn tags into **Releases** (notes, binaries). SemVer: `MAJOR.MINOR.PATCH`.

---

## 19. Git tree & object database

Git stores four object types:

| Type | Role |
|------|------|
| **blob** | File contents |
| **tree** | Directory listing → blobs/trees (like a filesystem snapshot) |
| **commit** | Points to a **tree** + parents + author + message |
| **tag** | Annotated pointer to a commit |

```bash
git cat-file -p HEAD           # commit object
git cat-file -p HEAD^{tree}    # root tree
git ls-tree -r HEAD            # all files at HEAD
git rev-list --objects --all | head
```

**“Git tree”** in conversation often means:

1. The **tree object** (snapshot of dirs/files), or  
2. The **working tree** (your checkout), or  
3. Graph visualization (`git log --graph`).  

Clarify by context.

---

## 20. Git submodules

A **submodule** embeds another Git repo inside a parent repo at a fixed commit.

### When to use

- Shared library needed as source at pinned revision  
- Third-party code you must vendor with history  

### When not to use

- Prefer packages (Maven/npm/pip) when possible  
- Submodules confuse juniors; CI must init them  

### Create / add (recommended)

```bash
# From parent repo
git submodule add git@github.com:ORG/shared-lib.git libs/shared-lib
git commit -m "Add shared-lib submodule"
git push
```

### Clone parent with submodules

```bash
git clone --recurse-submodules git@github.com:ORG/parent.git
# or later:
git submodule update --init --recursive
```

### Update submodule to newer upstream commit

```bash
cd libs/shared-lib
git fetch
git switch main
git pull
cd ../..
git add libs/shared-lib
git commit -m "Bump shared-lib submodule"
```

### Best practices

1. Always document `git clone --recurse-submodules` in README.  
2. Pin to a **commit** (submodules always record SHA).  
3. Use HTTPS/SSH consistently; CI needs credentials for private submodules.  
4. Prefer **package registries** over submodules for language libs.  
5. Avoid nested submodule hell — keep shallow hierarchy.  
6. In CI: `git submodule update --init --recursive` before build.  

### Remove a submodule

```bash
git submodule deinit -f libs/shared-lib
git rm -f libs/shared-lib
rm -rf .git/modules/libs/shared-lib
git commit -m "Remove shared-lib submodule"
```

---

## 21. .gitignore, hooks, LFS, worktree, bisect, reflog

### .gitignore

```gitignore
.env
*.pem
node_modules/
target/
dist/
.idea/
.DS_Store
```

```bash
git check-ignore -v .env
git rm -r --cached node_modules/   # stop tracking without deleting files
```

### Hooks (`.git/hooks`)

| Hook | Use |
|------|-----|
| `pre-commit` | lint, gitleaks, format |
| `commit-msg` | conventional commits |
| `pre-push` | tests / scan |

Use **pre-commit** framework or Husky for team-shareable hooks (hooks in `.git` aren’t committed by default).

### Git LFS (large files)

```bash
git lfs install
git lfs track "*.psd"
git add .gitattributes
git add design.psd
git commit -m "Add design via LFS"
```

### Worktree (second checkout)

```bash
git worktree add ../myapp-hotfix hotfix/urgent
git worktree list
git worktree remove ../myapp-hotfix
```

### Bisect (find bad commit)

```bash
git bisect start
git bisect bad
git bisect good v1.0.0
# test → git bisect good|bad
git bisect reset
```

### Reflog (recover “lost” commits)

```bash
git reflog
git switch -c recover HEAD@{3}
```

---

## 22. Useful command cheat sheet

```bash
git init / git clone
git status / git add / git commit / git diff / git log
git branch / git switch / git merge / git rebase / git cherry-pick
git stash / git tag / git remote / git fetch / git pull / git push
git revert / git reset / git reflog / git blame / git show
git submodule add|update|status
gitleaks detect --source .
```

---

## 23. Troubleshooting

| Problem | Fix |
|---------|-----|
| `rejected non-fast-forward` | `git pull --rebase` then push; don’t force `main` |
| Detached HEAD | `git switch -c name` or `git switch main` |
| Accidental commit on main | `git reset --soft HEAD~1`, switch to feature, commit |
| Merge conflict | fix → `git add` → continue merge/rebase |
| Wrong last commit message | `git commit --amend` (if not pushed) |
| Committed `.env` | rotate secrets; remove from history; ignore |
| Submodule empty after clone | `git submodule update --init --recursive` |
| Auth failed HTTPS | PAT with correct scopes; or switch to SSH |
| Line ending noise | `core.autocrlf` on Windows; `.gitattributes` |

---

## 24. Interview soundbite

> Git is distributed VCS: stage → commit → branch → merge or rebase → push. Modern default branch is **main** (legacy **master**). I protect `main`, require reviews/checks, and run **secret scanners** (gitleaks / platform scanning). GitHub, GitLab, and Bitbucket all host Git with different CI and permission UIs. Submodules pin external repos by SHA — clone with `--recurse-submodules`; packages are usually better for libraries.
