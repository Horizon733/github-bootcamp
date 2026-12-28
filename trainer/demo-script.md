# Trainer demo script (Windows)

Use **Git Bash** for every command. In VS Code, open the terminal menu and pick Git Bash.
Do not create files with `echo` in Windows PowerShell 5.1. It saves them as UTF-16, and Git then treats them as binary.

## What is in this repository

| Branch | Use it to show |
| --- | --- |
| `main` | A finished Day 1 project |
| `add-ginger` | A clean merge or a pull request |
| `sweeter` | A merge conflict with `main` |
| `add-theme` | A pull request that changes the look of the website |

The tag `demo-start` marks the starting point, so you can always go back.

## Before the session

    cd /d/code/github-bootamp-tm
    git status
    git branch
    git config --global init.defaultBranch main
    git config --global pull.rebase false

## Day 1: build it live

Start from an empty folder so people see every step.

    mkdir -p /d/code/live-demo/recipe-book
    cd /d/code/live-demo/recipe-book
    git init
    echo "2 cups water" > chai.md
    git status
    git add chai.md
    git commit -m "Add chai recipe"
    git log --oneline

You may see "LF will be replaced by CRLF". It is only about line endings and is safe to ignore.

Show a change, then undo it:

    notepad chai.md
    git diff
    git restore chai.md

## Day 1: push to GitHub

Create an **empty** repository on github.com, then use its address:

    git remote add origin https://github.com/YOU/recipe-book.git
    git push -u origin main

A browser window opens for sign-in on the first push.

## Day 2: a clean merge

    cd /d/code/github-bootamp-tm
    git switch main
    git merge add-ginger --no-edit
    git log --oneline --graph

Go back to the start. This throws away anything done since `demo-start`:

    git reset --hard demo-start

## Day 2: a conflict

    git switch main
    git merge sweeter
    git status
    notepad chai.md

`main` says 2 spoons of sugar and `sweeter` says 3. Pick one, delete the three marker lines, save, then:

    git add chai.md
    git commit -m "Merge sweeter, agree on sugar"

To back out before finishing: `git merge --abort`
To run the demo again afterwards: `git reset --hard demo-start`

## Day 2: a pull request

Create an empty repository on GitHub for this project, then:

    git remote add origin https://github.com/YOU/github-bootcamp.git
    git push -u origin main
    git push origin add-ginger

On GitHub, choose **Compare and pull request**.
If you have pushed, do not use `git reset` on `main` any more. Work in a fresh clone instead.

## Day 2: a website with GitHub Pages

You already have a personal site, and this does not touch it. An account gets one personal site
(`YOU.github.io`) and one more site for each repository (`YOU.github.io/REPOSITORY`).
If your personal site uses a custom domain, this one appears under that domain instead.

**Before the session:** do these steps once with this repository, so you have a live site as a backup.
A new site can take up to 10 minutes to appear.

1. Show your own site first, then the repository behind it.
2. Open this project on GitHub. On a free account it must be **public**.
3. Go to **Settings**, then **Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Choose **main** and **/(root)**, then **Save**.
6. Refresh the page after a while and press **Visit site**.

There is no HTML here. GitHub turns `README.md` into the home page and the recipe files into pages.

### Change the site with a pull request

The `add-theme` branch adds one line that gives the site a new look.

    git push origin add-theme

Open a pull request, merge it, and refresh the site after a few minutes.

If the site does not change: look at the **Actions** tab for the build, then refresh with Ctrl + F5.
