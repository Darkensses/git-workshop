# Exercise 01 — Commits

Goal: practice small commits + staging + amend + revert.

## Part A — Two small commits
1) Edit `project/TEAM.md` and add:
- Your Name — Learner

2) Commit ONLY that change:
- Suggested message: `docs(team): add my name`

3) Edit `project/MENU.md` and add one item under Drinks:
- `- Tea — $2.00`

4) Commit ONLY that change:
- Suggested message: `feat(menu): add tea`

✅ Check:
- `git log --oneline -5` shows two commits with clear messages.

## Part B — Amend (fix the last commit)
1) Introduce a typo in MENU (e.g. change `Tea` to `Tae`)
2) Commit it:
- `fix(menu): typo`

3) Fix the typo and amend the last commit:
- `git commit --amend`

✅ Check:
- `git log --oneline -3` should NOT show an extra “typo fix” commit.

## Part C — Revert (undo safely)
1) Add a “bad” announcement in `project/ANNOUNCEMENTS.md`:
- `- 2025-01-02 — Bad announcement`

2) Commit it:
- `chore: add announcement`

3) Revert it:
- `git revert HEAD`

✅ Check:
- The file no longer contains the bad line
- History includes a revert commit (you did not rewrite history)