# Git Workflow

This document describes how we use Git and GitHub to collaborate on the Productiv codebase.

## Goals

* Keep `main` stable and deployable
* Make changes in small, reviewable pull requests
* Use clear branch names and commit messages
* Avoid force pushes to shared branches

---

# 1. One-Time Setup

## 1.1 Install Git

### Mac / Linux

```bash
git --version || brew install git
```

### Windows

Install Git for Windows:
[https://git-scm.com/download/win](https://git-scm.com/download/win)

Verify:

```bash
git --version
```

---

## 1.2 Configure Your Git Identity

Run once:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

Verify:

```bash
git config --global --list
```

---

## 1.3 GitHub Authentication (SSH)

We use **SSH** to authenticate with GitHub from the terminal.

### Generate an SSH key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Press Enter to accept default file location. Add a passphrase if you want extra security.

### Add key to the SSH agent (macOS / Linux)

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519 2>/dev/null || ssh-add ~/.ssh/id_ed25519
```

### Add the public key to GitHub

Copy your public key:

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

Then add it here:
[https://github.com/settings/keys](https://github.com/settings/keys)

### Test SSH

```bash
ssh -T git@github.com
```

You should see a success message like:
`Hi <username>! You've successfully authenticated...`

> If you see `Permission denied (publickey)`, your key is not added to GitHub or not loaded into the agent.

### Windows SSH Notes

Windows can use SSH as well (Git Bash / Windows Terminal). The key will usually be located in:

```
C:\Users\<you>\.ssh\
```

Copy the `.pub` contents and add it to GitHub the same way.

---

# 2. Getting the Code

## Clone the repo

```bash
git clone git@github.com:ORG_OR_USER/REPO_NAME.git
cd REPO_NAME
```

Verify remotes:

```bash
git remote -v
```

You should see `git@github.com:...` (SSH), not `https://...`.

---

# 3. Branching Strategy

## Main Branch

* `main` is protected (no direct pushes)
* All changes go through pull requests

## Branch Naming

Use one of these formats:

* `feature/<short-description>`
* `fix/<short-description>`
* `chore/<short-description>`
* `docs/<short-description>`

Examples:

* `feature/calendar-drag-create`
* `fix/expo-router-deeplink`
* `chore/update-deps`
* `docs/onboarding`

---

# 4. Starting Work on a Change

## Update your local `main`

```bash
git checkout main
git pull origin main
```

## Create a new branch

```bash
git checkout -b feature/<short-description>
```

Example:

```bash
git checkout -b feature/add-week-view
```

---

# 5. Committing Changes

## Verify changes
```bash
npm run verify
```
This will run typecheck and lint check on your code. This should pass before committing any changes unless agreed otherwise.

## Check what changed

```bash
git status
git diff
```

## Stage changes

Stage everything:

```bash
git add .
```

Or stage specific files:

```bash
git add path/to/file.ts
```

## Commit message style

Use short, clear, present-tense messages:

* ✅ `Add week view header`
* ✅ `Fix event time parsing`
* ✅ `Update Expo packages`

Commit:

```bash
git commit -m "Add week view header"
```

---

# 6. Pushing Your Branch

Push the branch to GitHub:

```bash
git push -u origin feature/<short-description>
```

Example:

```bash
git push -u origin feature/add-week-view
```

---

# 7. Opening a Pull Request (PR)

Open a PR from your branch into `main`.

## PR guidelines

* Keep PRs small (ideally < 300 lines changed)
* Include screenshots for UI changes (if applicable)
* Mention any follow-up tasks clearly
* Request review from at least 1 teammate

## Suggested PR description template

```markdown
## What changed
- 

## Why
- 

## How to test
- 

## Screenshots (if UI)
-
```

---

# 8. Keeping Your Branch Up to Date

If `main` has moved forward while you’re working:

```bash
git checkout main
git pull origin main
git checkout feature/<short-description>
git merge main
```

Resolve conflicts if needed, then:

```bash
git push
```

> We prefer `merge` over `rebase` for simplicity unless the team agrees otherwise.

---

# 9. After the PR is Merged

Once your PR is merged:

## Update local `main`

```bash
git checkout main
git pull origin main
```

## Delete your local branch

```bash
git branch -d feature/<short-description>
```

## Delete the remote branch (optional)

```bash
git push origin --delete feature/<short-description>
```

---

# 10. Common Issues

## “Permission denied (publickey)”

* Ensure you added your public key to GitHub: [https://github.com/settings/keys](https://github.com/settings/keys)
* Ensure the key is loaded:

```bash
ssh-add -l
```

## Remote is HTTPS and asks for password

Switch to SSH:

```bash
git remote set-url origin git@github.com:AndreSHeyde/Productiv.git
```

## Wrong GitHub SSH URL format

Correct format:

```txt
git@github.com:AndreSHeyde/Productiv.git
```

(Uses a colon `:` after `github.com`, not a slash.)

---

# Summary

Standard workflow:

```bash
git checkout main
git pull origin main
git checkout -b feature/my-change

# make edits

git add .
git commit -m "Describe change"
git push -u origin feature/my-change
```

Then open a PR into `main`.