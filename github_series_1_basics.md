---
title: "GitHub Basics for Solo Developers (Part 1 of 4)"
description: "The minimum a solo developer needs to use Git and GitHub every day: five terms, four commands, a good .gitignore and a protected account."
keywords: "Git, GitHub, solo developer, gitignore, git basics, version control, SSH key, 2FA"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "en"
translation_key: "github_series_1_basics"
article_series: "GitHub for Solo Developers"
article_number: 1
reading_time: "6 minutes"
canonical_url: "https://projekt.github.io/articles/github_series_1_basics/"
---

🌐 **English** \| [Srpski](sr/github_serija_1_osnove.md)

# GitHub for Solo Developers - Part 1: GitHub Basics for Solo Developers

**⏱️ 6-Minute Read**

## Introduction

When you work alone, it's easy to think you don't need Git and GitHub, because "that's for teams". For years I worked with folders like `project_final`, `project_final2` and `project_really_final`. At some point it became exhausting and I couldn't keep track anymore. There are too many projects that start as ideas and grow into production, commercial versions, and even more that never get that far. The disk starts filling up, I delete something, and later I need it again. It all becomes tiring, and the backups keep growing. Not to mention switching to a new computer.

This article covers the minimum a solo developer needs to use Git and GitHub every day, without complications. In the next part I show how GitHub becomes a backup and a recovery tool.

## Git and GitHub are not the same thing

- **Git** is a program on your computer. It remembers the history of every change in a project and works without the internet.
- **GitHub** is an online service that stores a copy of your Git repository. On top of that it offers a web view, Issues, Releases, GitHub Pages and Actions.

You can use Git without GitHub, but not GitHub without Git. For a solo developer, GitHub is first and foremost **a copy of your work outside your computer**.

## Five terms are enough to start

| Term | What it means |
|---|---|
| **Repository (repo)** | A project folder whose history Git tracks |
| **Commit** | A snapshot of the project, with a message saying what changed |
| **Push** | Sending your commits to GitHub |
| **Pull** | Getting changes from GitHub, e.g. on another computer |
| **Branch** | A separate line of work; `main` is the main one |

## Your first repo in 5 minutes

```bash
cd ~/projects/my-app
git init
git add .
git commit -m "First version"
```

![First repo: git init, git add and git commit](assets/github-series/01-prvi-repo.png)

On GitHub, create an empty repo (without a README), then connect your local project to it:

```bash
git remote add origin git@github.com:username/my-app.git
git branch -M main
git push -u origin main
```

From now on, the daily routine is always the same:

```bash
git status                 # what has changed
git add .                  # stage the changes
git commit -m "Add settings screen"
git push                   # send to GitHub
```

`git status` shows what has changed (red = not yet staged for commit):

![git status with a modified and a new file](assets/github-series/02-git-status.png)

After `git add` and `git commit`, the changes are saved:

![git add and git commit](assets/github-series/03-commit.png)

**Tip:** commit often, and write messages you'll understand six months from now. "Fix" means nothing; "Fix crash when there is no internet" does.

## Branches: experiment without fear

When you want to try something without breaking what already works:

```bash
git switch -c new-feature      # new branch
# ... work, commit ...
git switch main
git merge new-feature          # if it's good
git branch -d new-feature      # delete the branch
```

![Working on a branch and the history after merging](assets/github-series/04-grane.png)

If the idea doesn't work out, just go back to `main` and delete the branch. Nothing is broken.

## .gitignore: what NEVER goes into a repo

This is the most important part of the article. These do not go into a repo:

- **passwords, API keys, tokens**: `.env`, `secrets.json`, a `config.php` with the database password;
- **app signing keys**: `key.properties`, `*.jks`, `*.keystore`, `*.p12`;
- **build output**: `build/`, `.dart_tool/`, `node_modules/`, `vendor/`;
- **system junk**: `.DS_Store`, `._*` (macOS), `Thumbs.db`;
- **editor settings**: `.idea/`, `.vscode/` (unless you share them on purpose).

An example `.gitignore`:

```gitignore
# secrets
.env
secrets.json
key.properties
*.jks
*.keystore

# build
build/
.dart_tool/
node_modules/

# system
.DS_Store
._*
```

Without a `.gitignore`, Git offers to add secrets and build files to the repo:

![git status without .gitignore: secrets.json, build/ and .DS_Store](assets/github-series/05-bez-gitignore.png)

With a `.gitignore`, Git no longer sees them, and `git check-ignore -v` shows which rule excludes them:

![git status and git check-ignore after adding .gitignore](assets/github-series/06-sa-gitignore.png)

**Rule:** if a secret has ever made it into a commit and been pushed to GitHub, consider it **compromised**. Change the password or key. Deleting the file in a new commit is not enough, because the secret is still in the history.

If you have a file with passwords, secret configuration, tokens and the like, add it to `.gitignore` and keep it in a directory that isn't public.

## Public or private repo

- **Public:** code you want to show, e.g. examples from articles or open source tools. Also good for a portfolio.

- **Private:** everything else: apps you sell, drafts, business code, notes.

I have a pair: a public repo with published articles and a private one with drafts and templates.
For example, my public repo is: https://github.com/projekt/articles

![The public articles repo on GitHub](assets/github-series/08-javni-repo.png)

The same repo is also a website: https://projekt.github.io/articles/

![The same repo as a site on GitHub Pages](assets/github-series/09-sajt-github-pages.png)

An example of a private repo (I blurred its name in the screenshot). It's marked **Private** and only I can see it (for anyone else, GitHub returns a 404). A private repo's name is information too, so there's no need to show it publicly.

![A private repo (Private label, name blurred)](assets/github-series/10-privatni-repo.png)

## Protect your account

Your GitHub account now holds all your work, so protect it like a bank account:

1. **Two-factor authentication (2FA):** an authenticator app or a security key.
2. **Recovery codes:** print them or store them off your computer. Without them, if you lose your phone, you can lose the account for good.
3. **An SSH key** instead of a password for pushing:
   ```bash
   ssh-keygen -t ed25519 -C "my-laptop"
   ```
   When asked for a file, just press Enter. For the **passphrase**, type a password for the key (don't leave it empty: if someone gets hold of the file, they can't use it without the passphrase).

   ![ssh-keygen creates a new SSH key](assets/github-series/07-ssh-keygen.png)

   Add the public key (`.pub`) on GitHub → Settings → SSH and GPG keys.

## Common beginner mistakes

- **Committing secrets:** see above.
- **Huge files in the repo:** GitHub rejects files larger than 100 MB. Videos, APKs and databases don't belong in a repo.
- **Working directly on `main` for risky changes:** create a branch.
- **Rare commits:** one commit a week with the message "various changes" helps no one, including you.
- **A repo on a disk that doesn't handle Git well:** I keep my repos on an external disk formatted as exFAT. On such a disk, macOS creates a hidden `._` file next to every file, even inside the `.git` folder, and Git starts reporting errors in files that aren't actually damaged. Before `git add` in such a folder I run `dot_clean -m .`, and `._*` is in my `.gitignore`. More on that in part four.

## Conclusion

For everyday work, five terms, four commands and a good `.gitignore` are enough. You get the history of every change and a copy of your work outside your computer.

In the **next part** I show how I use GitHub as a **backup and recovery tool**: how to bring back a deleted file, how to find a "lost" commit in a minute, and why GitHub alone is not enough of a backup.

## About the author

**Srđan Ljuština** is a systems engineer, developer and technical writer. He builds mobile and desktop apps under the name srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-1) (habits in 66 days), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-1) (GPS coordinates) and [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-1) (5-day forecast).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-1) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

---

**Series Navigation:** Part 1 of 4 | Next: [GitHub as a Backup and Recovery Tool →](github_series_2_backup_recovery.md)

**All Parts in This Series:**
- **Part 1: GitHub Basics for Solo Developers** (Current)
- [Part 2: GitHub as a Backup and Recovery Tool](github_series_2_backup_recovery.md)
- [Part 3: Automatic GitHub Backups (and Proving They Work)](github_series_3_automatic_backups.md)
- [Part 4: I Backed Up 53 Repos in One Afternoon](github_series_4_53_repos.md)
