# Exercise 04 — Pull Requests (GitHub)

Goal: practice PR creation + merging + updating your local main.

Prereq: you should have your own GitHub repo copy (Template/Fork).

## Part A — Create a PR
1) Create a branch:
- `git switch -c feature/add-seasonal-drink`

2) Edit `project/MENU.md` and add:
- `- Pumpkin Spice Latte — $4.25`

3) Commit:
- `feat(menu): add seasonal drink`

4) Push:
- `git push -u origin feature/add-seasonal-drink`

5) On GitHub:
- Open a Pull Request into `main`
- Fill the PR template

6) Merge the PR using **Squash and merge**
- Delete branch on GitHub after merge (optional)

## Part B — Sync local
- `git switch main`
- `git pull`

✅ Check:
- Your local `main` includes the seasonal drink
- `git log --oneline -5` shows a clean history (squash)