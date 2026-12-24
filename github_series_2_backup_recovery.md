---
title: "GitHub as a Backup and Recovery Tool (Part 2 of 4)"
description: "Recovery recipes I actually use: restore deleted files, find lost commits with reflog, tags for releases, and why GitHub alone is not a backup (the 3-2-1 rule)."
keywords: "GitHub backup, git restore, git reflog, git revert, 3-2-1 backup rule, git mirror, git bundle"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "en"
translation_key: "github_series_2_backup_recovery"
article_series: "GitHub for Solo Developers"
article_number: 2
reading_time: "9 minutes"
canonical_url: "https://projekt.github.io/articles/github_series_2_backup_recovery/"
---

🌐 **English** \| [Srpski](sr/github_serija_2_backup_oporavak.md)

# GitHub for Solo Developers - Part 2: GitHub as a Backup and Recovery Tool

**⏱️ 9-Minute Read**

## Introduction

Recently I compared all the projects on my disks with what was on GitHub, sure that everything was there. It wasn't. One work project had 12 commits and had never been connected to GitHub at all. An early version of my app [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) had 6 commits that had never been pushed. One disk failure and those weeks of work would have disappeared without a trace, and I wouldn't even have known what I'd lost. That's when I realized that "I have GitHub" and "my work is on GitHub" are not the same sentence.

Most developers see GitHub as the place where you "upload code". I use it as a **time machine** and a **safe**: every version of every file, stored safely off my computer, available in seconds. This article covers the recipes I actually use, and also the **limits**: when GitHub is *not* a backup, and what to do then.

*If Git and GitHub are new to you, read [GitHub Basics for Solo Developers](github_series_1_basics.md) first.*

## Why GitHub works as a backup

1. **History:** every commit is a snapshot of the whole project. You don't keep just the latest version, you keep all of them.
2. **Location:** the copy is outside your home. Fire, theft or a dead disk can't touch it.
3. **Fast recovery:** a new computer is ready to work in minutes:
   ```bash
   git clone git@github.com:username/my-app.git
   ```
4. **Multiple computers:** the same project on a laptop and a desktop, kept in sync with `push` and `pull`.

My rule is short: **GitHub is the source of truth.** Work isn't done until it's committed and pushed. That applies to things that aren't code, too: Google Play and App Store texts, release notes and translations live in the app's repo, not in some document on the desktop.

## Try it yourself: one file, a whole life

Before the recipes, let's see all of this on the smallest possible example. One file, `sentence.txt`, with one sentence. We'll change it, bring back old versions, delete the file and restore it.

The repo is public, so you can open it and repeat every step: [github.com/projekt/git-recovery-demo](https://github.com/projekt/git-recovery-demo).

### Step 1: the first sentence

Create a project, a file with a sentence, and the first commit:

![git init, the first sentence in sentence.txt and the first commit](assets/github-series/13-pocetak.png)

### Step 2: changing the sentence

We change the sentence two more times, committing each time. `git log` shows all three versions, and `git diff` shows exactly what changed between the last two:

![Three versions of the sentence in git log and the difference in git diff](assets/github-series/14-verzije.png)

### Step 3: looking into the past

Want to see the first sentence without changing anything? `git show` prints it straight from the history:

![git show HEAD~2:sentence.txt shows the first sentence](assets/github-series/15-pogled-u-proslost.png)

### Step 4: bringing back an old version

`git restore --source` brings a file back exactly as it was in any commit. If you change your mind, `git restore` without `--source` brings back the latest version:

![git restore brings back the first sentence, then back to the latest](assets/github-series/16-restore.png)

If a whole commit was a mistake, `git revert` creates a **new** commit that undoes it. Nothing is deleted from the history, and the third version is still there:

![git revert undoes the third version with a new commit](assets/github-series/17-revert.png)

### Step 5: a tag and GitHub

We mark a version we like with a tag and push everything to GitHub:

![git tag v1.0 and git push with tags](assets/github-series/18-tag-push.png)

GitHub shows the whole history, every commit with its message:

![Commit history on GitHub](assets/github-series/23-github-istorija.png)

Clicking a commit shows exactly what changed, old in red, new in green:

![The sentence change in a commit on GitHub](assets/github-series/24-github-izmena.png)

### Step 6: deleting the file

Now the thing we're all afraid of: delete the file, commit, push. The file is gone from the computer and from GitHub. But `git log -- sentence.txt` shows that the file's history still exists:

![git rm: the file is gone, but the history remains](assets/github-series/19-brisanje.png)

GitHub even keeps the delete commit itself, together with the content that was deleted:

![The delete commit on GitHub, with the deleted sentence](assets/github-series/25-github-brisanje.png)

### Step 7: restoring the deleted file

We restore the file from the commit **before** the delete (`HEAD~1`) and push it to GitHub. Both the delete and the restore stay recorded in the history:

![git restore brings back the deleted file, then commit and push](assets/github-series/20-vracanje.png)

### Bonus: a "disaster"

The worst thing you can do locally is `git reset --hard`, because it seems to delete commits. In the example, the last three disappeared. But `git reflog` remembers where everything was, and one command brings them back:

![git reset --hard deletes three commits, git reflog brings them back](assets/github-series/21-reflog.png)

### Bonus: GitHub as a backup

Finally, proof that GitHub really is a backup: a fresh `git clone` somewhere else, and the file is there, in its latest version:

![git clone from GitHub brings back the whole project](assets/github-series/22-clone.png)

Seven steps, one file, three versions, one delete and one "disaster". Nothing was lost.

## Recovery recipes

### 1. I deleted a file and haven't committed yet

```bash
git restore path/to/file.dart
```

### 2. The file was deleted in an earlier commit

First, find the commit that deleted it:

```bash
git log --diff-filter=D --oneline -- path/to/file.dart
```

Then restore it from the commit **before** that one (the `^` suffix):

```bash
git restore --source=<commit>^ -- path/to/file.dart
```

### 3. I want last week's version of a file

```bash
git log --oneline -- lib/main.dart          # find the commit
git restore --source=<commit> -- lib/main.dart
```

If you only want to *look at* the old version without changing anything:

```bash
git show <commit>:lib/main.dart
```

### 4. The last commit broke the app

The safest way is `revert`. It creates a **new** commit that undoes the old one, and the history stays intact:

```bash
git revert <commit>
git push
```

### 5. I "lost" a commit (reset, rebase, deleted branch)

This is the recipe that saves lives. Git remembers where `HEAD` has been over the last 90 days (by default):

```bash
git reflog
```

The output looks like this:

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
9f8e7d6 HEAD@{1}: commit: Add statistics screen   ← this is the one you want back
```

Bring it back into a new branch:

```bash
git branch rescued 9f8e7d6
```

**Important:** `reflog` exists **only locally**, not on GitHub. If you delete the whole project folder, the reflog goes with it.

### 6. Before a risky operation: create a backup branch

Before a `rebase`, a big cleanup or an experiment with the history:

```bash
git branch backup-before-2026-12-04
git push origin backup-before-2026-12-04     # optional, so it's on GitHub too
```

It costs one second. It saved old work for me: after a `rebase`, my local `main` had duplicated commits and no longer matched GitHub. Before aligning it with GitHub, I saved it in a branch called `backup-main-pre-2026-12-04`. The branch still exists, just in case, and `main` is clean.

### 7. Tag the versions you release

Create a tag for every version you ship to users:

```bash
git tag -a v1.0.2 -m "MakeHabit 1.0.2 – Google Play"
git push origin v1.0.2
```

When a user reports a bug in version 1.0.2, you know exactly which code is in that version:

```bash
git switch --detach v1.0.2
```

## What does NOT go on GitHub, not even as a backup

| What | Why | Where instead |
|---|---|---|
| Passwords, API keys, tokens | Once in the history = compromised | Password manager, a file outside the repo |
| App signing key (`.jks`, `.p12`) | Whoever has it can sign "your" app | Encrypted backup + password manager |
| Large binary files (>100 MB) | GitHub rejects them | **GitHub Releases** (APK/AAB/ZIP up to 2 GB per file) or Git LFS |
| Databases with users' personal data | Data protection law | Encrypted backup in a separate place |

Example: the finished builds of my app Where Am I for Linux, macOS and Windows aren't in the repo; they're attached as files to each Release, together with a sha256 checksum:

![GitHub Releases for Where Am I with files for Linux, macOS and Windows](assets/github-series/11-releases-whereami.png)

**If a secret did end up on GitHub:**
1. Change the password or key **immediately**. That's the only thing that really helps.
2. Only then clean the history (`git filter-repo`) and force push.
3. Turn on **secret scanning / push protection** in the repo settings, so GitHub warns you next time.

   Settings → Advanced Security → **Secret Protection** → **Push protection: On**. GitHub then rejects any push that contains a known type of key or token:

   ![Secret Protection and Push protection enabled in the repo settings](assets/github-series/12-push-protection.png)

## "Backup" files are not a backup

On servers you often see files like `index.php.backup`, `config.php.old`, `page.html.2020` or `site.tar.gz` in the web folder. That's not a backup, that's a **security hole**. Web servers often return such files as plain text, with every password that's in them.

The real backup of your code is **the history in Git**. The server should hold only what's running, nothing more.

I'll admit it's easier for me too, when I change a file on a server, to keep its backup as `*.old` or `*.backup`, but that's a no-no. Ironically, I even built an app for changing habits ([MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2)), and I still haven't changed this one.

## Where GitHub is NOT a backup

GitHub is great, but it's **not the only copy you need**:

- **Lost account:** lose your 2FA phone without recovery codes and you're left without the account and all your repos.
- **Deleted repo:** by mistake or in an attack. A repo can be restored only for a short time (about 90 days), and not always.
- **A force push** over `main` wipes the history on GitHub.
- **Issues, Pull Requests, Wiki and settings** are not part of `git clone`.

### The 3-2-1 rule

- **3** copies of your data,
- on **2** different media,
- **1** of them off-site.

For code, it looks like this:

1. The working copy on your computer.
2. GitHub (off-site).
3. A **mirror** on an external disk:

```bash
git clone --mirror git@github.com:username/my-app.git
# later, to refresh it:
cd my-app.git && git remote update --prune
```

Or a single file that contains the whole repo, with all branches and tags:

```bash
git bundle create my-app-2026-12-23.bundle --all
# recovery:
git clone my-app-2026-12-23.bundle my-app
```

### All repos at once

With the GitHub CLI (`gh`) you can mirror all your repos:

```bash
gh repo list username --limit 200 --json nameWithOwner -q '.[].nameWithOwner' |
while read r; do
  d="$(basename "$r").git"
  if [ -d "$d" ]; then git -C "$d" remote update --prune
  else git clone --mirror "git@github.com:$r.git" "$d"; fi
done
```

Run it once a week, e.g. via `cron` or a reminder, and your external disk always has a fresh copy.

### Don't forget

- **Print your GitHub recovery codes** or keep them offline.
- **Test the recovery:** a backup you've never tried to restore isn't a backup. Once a month, clone one repo from the mirror or bundle into a temporary folder and run the build.

## My setup in short

This is how it looks for me:

| What | Where |
|---|---|
| App code | GitHub (private repos) + a mirror on an external disk |
| Released versions | Tags + GitHub Releases |
| Articles | A public repo (GitHub Pages) + a private repo for drafts |
| Secrets and keys | Outside the repo: password manager, encrypted backup |
| GitHub account | 2FA + printed recovery codes |

## Conclusion

GitHub gives you the history of every change and an off-site copy, which covers 95% of situations. For the remaining 5%, make **a second copy on your own disk** and keep your **recovery codes** safe. Five minutes of setup today can save you months of work.

## About the author

**Srđan Ljuština** is a systems engineer, developer and technical writer. He builds mobile and desktop apps under the name srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) (habits in 66 days), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) (GPS coordinates) and [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) (5-day forecast).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

---

**Series Navigation:** Part 2 of 4 | Previous: [← GitHub Basics for Solo Developers](github_series_1_basics.md) | Next: [Automatic GitHub Backups (and Proving They Work) →](github_series_3_automatic_backups.md)

**All Parts in This Series:**
- [Part 1: GitHub Basics for Solo Developers](github_series_1_basics.md)
- **Part 2: GitHub as a Backup and Recovery Tool** (Current)
- [Part 3: Automatic GitHub Backups (and Proving They Work)](github_series_3_automatic_backups.md)
- [Part 4: I Backed Up 53 Repos in One Afternoon](github_series_4_53_repos.md)
