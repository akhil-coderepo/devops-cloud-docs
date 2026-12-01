# Git Interview Questions

Progression: **Basic → Detailed → Scenario / programmatic**. Pair with [guide.md](./guide.md).

---

## A. Basic

**Q1. What is Git?**  
**A:** Distributed version control — full history in each clone; track changes, branch, merge, collaborate.

**Q2. Git vs GitHub?**  
**A:** Git = tool. GitHub = hosting + PRs + Actions + permissions. GitLab/Bitbucket are peers.

**Q3. Three areas of a file?**  
**A:** Working tree → staging (index) → committed (`.git`).

**Q4. `git add` vs `git commit`?**  
**A:** `add` stages; `commit` records a snapshot of the index.

**Q5. `git status` / `git diff` / `git log`?**  
**A:** Status of files; unstaged/staged patches; commit history.

**Q6. What is a branch?**  
**A:** Movable pointer to a commit; cheap to create.

**Q7. main vs master?**  
**A:** Same idea. **main** is modern default; **master** is legacy default still on old repos.

**Q8. `git clone` vs `git init`?**  
**A:** `init` creates new empty repo; `clone` copies remote + history.

**Q9. What is a remote?**  
**A:** Named URL (usually `origin`) you fetch/push.

**Q10. Fast-forward merge?**  
**A:** Branch tip can move forward linearly with no merge commit.

---

## B. Detailed

**Q11. Merge vs rebase?**  
**A:** Merge preserves branch topology (merge commit). Rebase replays commits for linear history. Don’t rebase public `main`.

**Q12. `reset` vs `revert`?**  
**A:** `reset` moves branch pointer (dangerous if pushed). `revert` adds a new undoing commit (safe for shared history).

**Q13. What is stash?**  
**A:** Temporary shelf for dirty changes so you can switch branches.

**Q14. `fetch` vs `pull`?**  
**A:** `fetch` updates remote-tracking refs; `pull` = fetch + merge/rebase into current branch.

**Q15. `--force` vs `--force-with-lease`?**  
**A:** Lease refuses overwrite if remote moved — safer collaboration.

**Q16. Detached HEAD?**  
**A:** HEAD points at a commit, not a branch. Create a branch to keep work.

**Q17. How do protected branches help security?**  
**A:** Block direct/force pushes to `main`; require PR, reviews, CI checks, optional signed commits.

**Q18. Secret scanning?**  
**A:** Tools/platform features (gitleaks, GitHub secret scanning, GitLab secret detection) find keys/tokens in repo/history. Rotate if found.

**Q19. GitHub vs GitLab vs Bitbucket (one line each)?**  
**A:** GitHub — PRs + Actions ecosystem; GitLab — MR + built-in DevOps/CI; Bitbucket — Atlassian/Jira-centric.

**Q20. What is a Git tree object?**  
**A:** Snapshot of a directory: maps names → blob/tree SHAs. Commits point to trees.

**Q21. Submodule — what & how to clone?**  
**A:** Nested repo pinned by commit. `git submodule add …`; clone with `--recurse-submodules` or `submodule update --init --recursive`. Prefer packages when possible.

**Q22. When was default branch `main`?**  
**A:** Platforms + Git `init.defaultBranch` moved new repos to `main` (~2020+). Old repos keep `master` until renamed.

**Q23. Cherry-pick?**  
**A:** Apply a specific commit onto current branch.

**Q24. Signed commits?**  
**A:** GPG/SSH sign to prove author authenticity; often required on protected branches.

**Q25. CODEOWNERS?**  
**A:** File that requires named reviewers for paths — part of branch protection strategy.

---

## C. Programmatic / commands

**Q26. First commit in new repo?**  

```bash
git init
git add .
git commit -m "Initial commit"
```

**Q27. Undo last commit, keep changes staged?**  

```bash
git reset --soft HEAD~1
```

**Q28. Interactive rebase last 3?**  

```bash
git rebase -i HEAD~3
```

**Q29. Stash including untracked?**  

```bash
git stash push -u -m "wip"
```

**Q30. Pretty graph log?**  

```bash
git log --oneline --graph --decorate --all
```

**Q31. Add submodule?**  

```bash
git submodule add git@github.com:ORG/lib.git libs/lib
git commit -m "Add lib submodule"
```

**Q32. Scan secrets with gitleaks?**  

```bash
gitleaks detect --source . -v
```

**Q33. Recover deleted commit?**  

```bash
git reflog
git switch -c recover <sha>
```

**Q34. Rename master → main?**  

```bash
git branch -m master main
git push -u origin main
# change default on platform, delete origin/master
```

**Q35. PR flow commands?**  

```bash
git switch -c feature/x
# commit
git push -u origin feature/x
# open PR/MR on platform → merge → git switch main && git pull
```

---

## D. Scenarios

**S1. Pushed a secret**  
Rotate secret → scrub history if required → `.gitignore` + pre-commit/gitleaks → notify security.

**S2. Need hotfix while mid-feature**  
`git stash` (or commit WIP on branch) → `git switch -c hotfix/...` from main → fix → PR → return → `stash pop`.

**S3. Feature behind main**  
`git fetch` → `git rebase origin/main` on feature → resolve → `--force-with-lease`.

**S4. Someone force-pushed shared branch**  
Prefer protected branches forbidding force; recover via reflog; communicate.

**S5. CI clone missing submodule code**  
Add `submodule update --init --recursive`; fix CI credentials for private submodule.

**S6. Choose platform for company**  
GitHub if Actions/OSS; GitLab if all-in-one self-host; Bitbucket if deep Jira — Git commands stay the same.

---

## E. Rapid-fire

| Term | One-liner |
|------|-----------|
| HEAD | Current commit pointer |
| origin | Default remote name |
| Fast-forward | Branch moves without merge commit |
| Upstream | Original repo when you forked |
| Shallow clone | Truncated history (`--depth`) |
| LFS | Large file storage pointers |
| Bisect | Binary search for bad commit |
| Hook | Script on commit/push events |
| PAT | Personal access token for HTTPS |
| Worktree | Extra linked working directory |

---

## F. Closing pitch (60 seconds)

> I use Git daily: stage, commit, branch, PR into protected `main`, merge or rebase feature branches carefully, and recover with reflog. I know main vs master history, GitHub/GitLab/Bitbucket differences, secret scanning with gitleaks/platform tools, and submodules only when packaging isn’t enough. Security is protected branches, least privilege, no secrets in history, and signed releases when required.
