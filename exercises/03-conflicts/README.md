@'
# Exercise 03 — Conflicts (local)

Goal: create a REAL merge conflict and resolve it in VSCode.

## Setup: create two branches from the same point
1) Make sure you're on main and clean:
- `git switch main`
- `git status`

2) Create branch A:
- `git switch -c feature/price-update`

Edit `project/MENU.md` and change:
- `Latte — $3.50` -> `Latte — $3.75`
Commit:
- `chore(menu): update latte price`

3) Go back to main:
- `git switch main`

4) Create branch B:
- `git switch -c feature/rename-latte`

Edit the SAME line in `project/MENU.md` and change:
- `Latte — $3.50` -> `Oat Latte — $3.50`
Commit:
- `feat(menu): rename latte`

## Create the conflict
1) Merge branch A into main:
- `git switch main`
- `git merge feature/price-update`

2) Now merge branch B into main:
- `git merge feature/rename-latte`

This should produce a conflict.

## Resolve in VSCode
- Open the file and use VSCode Merge Editor.
- Final expected result (recommended):
  - `Oat Latte — $3.75`

1) After resolving:
- `git add project/MENU.md`
- `git commit`

✅ Check:
- `git status` is clean
- `project/MENU.md` has a single correct line for latte