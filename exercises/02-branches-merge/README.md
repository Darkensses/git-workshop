# Exercise 02 — Branches + Merge

Goal: create a feature branch, push it, merge it back.

## Part A — Create a branch
1) Create and switch:
- `git switch -c feature/happy-hour`

2) Edit `project/MENU.md` and add a section at the bottom:
## Happy Hour
- Latte — $3.00 (5pm–7pm)

3) Commit:
- `feat(menu): add happy hour`

## Part B — Merge back to main (locally)
1) Switch to main:
- `git switch main`

2) Merge your branch:
- `git merge feature/happy-hour`

✅ Check:
- `project/MENU.md` contains the Happy Hour section.
- `git log --oneline --decorate -5` shows the merge (depending on your merge mode).

Optional: delete the local branch:
- `git branch -d feature/happy-hour`