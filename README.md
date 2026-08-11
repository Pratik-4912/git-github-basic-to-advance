# Git & GitHub — Complete Guide (Basic → Advanced)

Git is a version control tool — it tracks changes to your code over time. GitHub is a website that hosts your Git repositories online, so you can back them up and collaborate with others.

---

# PART 1: INSTALLATION & SETUP

## 1.1 Install Git
```bash
sudo apt install git -y
git --version
```
**Output:**
```
git version 2.43.0
```

## 1.2 Set Your Identity
Git needs to know who you are, for every commit you make.
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```
Verify it:
```bash
git config --list
```
**Output:**
```
user.name=Your Name
user.email=your@email.com
```

---

# PART 2: BASIC WORKFLOW (init → add → commit)

## 2.1 Create a New Repository
```bash
mkdir my-first-repo
cd my-first-repo
git init
```
**Output:**
```
Initialized empty Git repository in /home/devops/my-first-repo/.git/
```

## 2.2 Create a File and Check Status
```bash
echo "Hello Git" > file1.txt
git status
```
**Output:**
```
Untracked files:
  file1.txt
```
"Untracked" means Git sees the file but isn't tracking changes to it yet.

## 2.3 Stage the File
```bash
git add file1.txt
git status
```
**Output:**
```
Changes to be committed:
  new file:   file1.txt
```
"Staging" means marking a file as ready to be saved in the next commit. To stage everything at once: `git add .`

## 2.4 Commit the Changes
```bash
git commit -m "First commit - added file1.txt"
```
**Output:**
```
[master (root-commit) a1b2c3d] First commit - added file1.txt
 1 file changed, 1 insertion(+)
```
A commit is a permanent save point in your project's history, with a message describing what changed.

## 2.5 View History
```bash
git log
```
**Output:**
```
commit a1b2c3d...
Author: Your Name <your@email.com>
Date:   ...
    First commit - added file1.txt
```

---

# PART 3: BRANCHING & MERGING

Branches let you work on new features without touching the main/stable code.

## 3.1 Create and Switch Branches
```bash
git branch feature1              # create a new branch
git branch                       # list all branches
git checkout feature1            # switch to it
```
Or do both in one step:
```bash
git checkout -b feature2
```
**Output:**
```
Switched to branch 'feature1'
```

## 3.2 Make Changes on the Branch
```bash
echo "Feature work" > feature.txt
git add feature.txt
git commit -m "Added feature file"
```
This commit only exists on `feature1` — not on `master`.

## 3.3 Merge Back into Master
```bash
git checkout master
git merge feature1
```
**Output:**
```
Updating a1b2c3d..b2c3d4e
Fast-forward
 feature.txt | 1 +
 1 file changed, 1 insertion(+)
```
This brings the feature branch's changes into master.

---

# PART 4: CONNECTING TO GITHUB

## 4.1 Create a GitHub Repository
1. Go to github.com and log in (create a free account if you don't have one)
2. Click **New Repository**
3. Give it a name (e.g. `my-first-repo`)
4. Click **Create repository**
5. It will give you a URL like `https://github.com/username/my-first-repo.git`

## 4.2 Connect Your Local Repo to GitHub
```bash
git remote add origin https://github.com/username/my-first-repo.git
git remote -v
```
**Output:**
```
origin  https://github.com/username/my-first-repo.git (fetch)
origin  https://github.com/username/my-first-repo.git (push)
```

## 4.3 Push Your Code to GitHub
```bash
git push -u origin master
```
It will ask for a username and password.

⚠️ **Important:** GitHub no longer accepts your normal account password for pushing code. You need a **Personal Access Token (PAT)** instead.

### How to Create a Personal Access Token
1. GitHub.com → click your profile picture (top right) → **Settings**
2. Scroll down → **Developer settings**
3. **Personal access tokens → Tokens (classic)** → **Generate new token (classic)**
4. Give it a name (e.g. `my-vm-token`), set an expiration (e.g. 90 days)
5. Check the **repo** checkbox (this auto-selects related sub-permissions)
6. Click **Generate token**
7. **Copy the token immediately** and save it somewhere (like Notepad) — it's shown only once, you can't see it again after leaving the page

Now when `git push` asks for a password, paste this token instead (nothing will show on screen while pasting — that's normal, just press Enter after).

---

# PART 5: DAILY-USE COMMANDS

## 5.1 `git clone` — Copy an Existing Repository
```bash
git clone https://github.com/username/repo-name.git
```
This downloads an entire existing GitHub repo (with its full history) to your machine.
**Output:**
```
Cloning into 'repo-name'...
remote: Enumerating objects...
Receiving objects: 100%
```

## 5.2 `git pull` — Get the Latest Changes
If you're working in a team and someone else pushed new changes to the server:
```bash
git pull origin master
```
This fetches the latest code from the remote repo and merges it into your local copy.
**Output:**
```
Updating a1b2c3d..e4f5g6h
Fast-forward
 file2.txt | 3 +++
```

## 5.3 `.gitignore` — Files You Don't Want Git to Track
Some files (passwords, logs, node_modules) shouldn't be tracked by Git. Create a `.gitignore` file:
```bash
nano .gitignore
```
Content:
```
*.log
node_modules/
.env
secrets.txt
```
Save it (`Ctrl+O`, Enter, `Ctrl+X`). Git will now ignore these files completely.

## 5.4 `git fetch` — Check for Changes Without Merging
```bash
git fetch origin
```
This only downloads info about what's changed on the remote — it doesn't touch your local branch. Safe way to check before pulling.

## 5.5 `git stash` — Temporarily Set Aside Changes
If your work is half-done and you need to switch branches:
```bash
git stash          # saves your current changes
git stash pop       # brings them back later
```

## 5.6 `git revert` — Safely Undo a Commit
```bash
git revert <commit-id>
```
Instead of deleting the old commit, this creates a new commit that undoes it — so history stays intact and safe.

## 5.7 `git reset` — Rewind Commits (use carefully!)
```bash
git reset --soft HEAD~1    # undo last commit, but keep the changes staged
git reset --hard HEAD~1    # undo last commit AND delete the changes (careful!)
```

## 5.8 `git diff` — See What Changed
```bash
git diff
```
Shows unstaged changes line by line (green = added, red = removed).

## 5.9 `git log` — Better History View
```bash
git log --oneline --graph --all
```
Shows a compact history with a branch graph — very useful for understanding project history at a glance.

---

# QUICK REFERENCE TABLE

| Command | Purpose |
|---|---|
| `git init` | Start a new repository |
| `git status` | See current state of files |
| `git add <file>` | Stage a file |
| `git commit -m "msg"` | Save staged changes |
| `git log` | View commit history |
| `git branch <name>` | Create a branch |
| `git checkout <name>` | Switch branches |
| `git merge <name>` | Merge a branch into current one |
| `git clone <url>` | Copy a remote repo |
| `git pull` | Get latest changes from remote |
| `git fetch` | Check remote changes (no merge) |
| `git push` | Send local commits to remote |
| `.gitignore` | List files Git should ignore |
| `git stash` | Temporarily save changes |
| `git revert` | Safely undo a commit |
| `git reset` | Rewind commits (use carefully) |
| `git diff` | See what's changed |
| `git remote -v` | See connected remote URLs |

---

# PRACTICE ROADMAP

| Step | Task |
|---|---|
| 1 | Install Git and set your identity |
| 2 | Practice init → add → commit on a test folder |
| 3 | Create branches, make changes, and merge them |
| 4 | Create a GitHub account and a repository |
| 5 | Generate a Personal Access Token |
| 6 | Push your local repo to GitHub |
| 7 | Practice clone, pull, and .gitignore |
| 8 | Practice stash, revert, and diff |

---

**Next Step:** Once Git and GitHub feel comfortable, you're ready to move on to **Docker** — containers, images, and running your first container.# git-github-basic-to-advance
