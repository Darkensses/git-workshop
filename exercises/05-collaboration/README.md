# Exercise 05 — Collaboration with two clones (Alice & Bob)

Goal:
- Simulate a real collaboration scenario using two working copies.
- Practice: push rejection, fetch/rebase, conflict resolution, and PR merge.

## Prerequisites
- You have a GitHub repo copy (Template/Fork) and `origin` points to it.
- You can open VSCode from terminal (optional): `code .`

---

## Part A — Create two local clones (Alice & Bob)

1) Create a new folder OUTSIDE your repo (so you can clone twice):
- Example: `C:\lab\git-workshop-lab`

2) Clone the same repo twice:

```powershell
mkdir C:\lab\git-workshop-lab
cd C:\lab\git-workshop-lab

git clone https://github.com/<YOUR_USER>/<YOUR_REPO>.git alice
git clone https://github.com/<YOUR_USER>/<YOUR_REPO>.git bob
```

3) Set different authors (local-only config):

```powershell
cd alice
git config user.name "Alice"
git config user.email "alice@example.com"

cd ..\bob
git config user.name "Bob"
git config user.email "bob@example.com"
```

✅ Check:
- In each folder: `git status` works and shows you’re on `main`.

---

## Part B — Both create the SAME branch name

We will intentionally create a collision: both Alice and Bob will create `feature/collab-menu`.

### Bob (first push wins)
1) In `bob`:

```powershell
cd C:\lab\git-workshop-lab\bob
git switch -c feature/collab-menu
```

2) Edit `project/MENU.md` and change this line (the same line Alice will change later):

From:
- `- Cold Brew — $3.25`

To:
- `- Cold Brew — $3.15`

3) Commit + push:

```powershell
git add project/MENU.md
git commit -m "chore(menu): adjust cold brew price"
git push -u origin feature/collab-menu
```

✅ Check:
- GitHub now has branch `feature/collab-menu`.

### Alice (push will be rejected)
1) In `alice`:

```powershell
cd C:\lab\git-workshop-lab\alice
git switch -c feature/collab-menu
```

2) Edit the SAME line in `project/MENU.md`:

From:
- `- Cold Brew — $3.25`

To:
- `- Cold Brew — $3.50`

3) Commit and try to push:

```powershell
git add project/MENU.md
git commit -m "feat(menu): update cold brew price for premium beans"
git push -u origin feature/collab-menu
```

Expected result:
- Push is rejected (non-fast-forward / remote contains work you don’t have).

---

## Part C — Fix the rejection properly (fetch + rebase)

1) In `alice`, fetch remote updates:

```powershell
git fetch origin
```

2) Rebase your work on top of Bob’s branch:

```powershell
git rebase origin/feature/collab-menu
```

Expected result:
- A merge conflict happens in `project/MENU.md`.

---

## Part D — Resolve the conflict in VSCode

1) Open the repo in VSCode:

```powershell
code .
```

2) Open `project/MENU.md` and use the Merge Editor.
Pick a final correct value. Recommended final line:

- `- Cold Brew — $3.20`

3) After editing the file so it has a SINGLE correct line, stage it:

```powershell
git add project/MENU.md
```

4) Continue the rebase:

```powershell
git rebase --continue
```

✅ Check:
- `git status` is clean
- `git log --oneline --decorate -10` shows both commits in a straight line (Bob then Alice).

5) Now push (it should be a fast-forward push):

```powershell
git push
```

---

## Part E — Open a Pull Request and merge

1) On GitHub:
- Open PR: `feature/collab-menu` -> `main`
- Title suggestion: `Menu updates: cold brew pricing`
- Use **Squash and merge** (recommended)
- Delete branch on GitHub after merge (optional)

2) After merge, sync BOTH clones:

### Alice
```powershell
git switch main
git pull
```

### Bob
```powershell
cd C:\lab\git-workshop-lab\bob
git switch main
git pull
```

✅ Check:
- Both Alice and Bob `main` have the final Cold Brew line.

---

## Optional challenges
- Repeat the same exercise but using `git pull --rebase` instead of `fetch + rebase`.
- Create a second conflict in `project/ANNOUNCEMENTS.md` and resolve it the same way.