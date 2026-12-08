i# Meal Planner

A small project I built to practice Git while learning DevOps. The files are a weekly meal plan, a budget, and a shopping list. The content is simple on purpose, so the focus stays on Git itself.
- Making commits with clear messages
- Reverting a wrong commit (a budget typo)
- Soft, mixed and hard reset
- Creating and resolving a merge conflict

## Project files

| File | Purpose |
## What I did and learned

### 1. Reverting a bad commit
**What went wrong:** I committed the wrong budget (500 naira instead of 50000) in the middle of my history.
**Commands:** `git log --oneline`, `git show <hash>`, `git revert <hash>`
**Lesson:** `git revert` undoes an old commit by adding a new commit. The commits after it stay untouched and history is preserved.
**What I did:** I created a branch called `add-shopping-list`, added `shopping.md` there, merged it into `main`, then deleted the branch.

### 3. Reset: soft vs mixed vs hard
I tested all three on a separate branch (`reset-test`) so `main` stayed safe.
|---|---|---|---|
| `--soft` | Removed | Change stays staged | Change kept |
| `--mixed` (default) | Removed | Change unstaged | Change kept |
| `--hard` | Removed | Cleared | Change deleted |

### 4. Merge conflict
**How I fixed it:** I opened `plan.md`, kept one title, deleted the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), then ran `git add plan.md` and `git commit`.
**What I did:** I wrote this README on a separate branch (`add-readme`), pushed it, opened a pull request on GitHub and merged it.

## Revert vs Reset (in my own words)
- **Revert** is safe for work that's already shared or pushed. It leaves history alone and adds a new commit that cancels the old one.

## Useful commands I used

```bash
git status
git log --oneline --graph
git show <hash>
git commit -am "message"
git remote add origin <url>
git push -u origin main
```
## Next steps

Networking fundamentals, Bash scripting, then AWS, Docker and CI/CD.
