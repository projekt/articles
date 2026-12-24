---
title: "I Backed Up 53 Repos in One Afternoon. Here's Everything That Broke. (Part 4 of 4)"
description: "A real backup of 53 repos to GitLab, an SSD and an old USB stick: a wrongly pasted token, macOS ._ files, bash 3.2, and 25,000 tiny files."
keywords: "GitHub backup, GitLab, exFAT, macOS, bash 3.2, git archive, backup lessons"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "en"
translation_key: "github_series_4_53_repos"
article_series: "GitHub for Solo Developers"
article_number: 4
reading_time: "10 minutes"
canonical_url: "https://projekt.github.io/articles/github_series_4_53_repos/"
---

🌐 **English** \| [Srpski](sr/github_serija_4_53_repoa.md)

# GitHub for Solo Developers - Part 4: I Backed Up 53 Repos in One Afternoon. Here's Everything That Broke.

**⏱️ 10-Minute Read**

{% raw %}
## Introduction

In the first three parts I wrote about what a backup should look like. In this part I write about what happened when I actually did it, for all my projects, in one afternoon.

The starting point: **everything was only on GitHub.** 53 repos (37 of my own and 16 forks), from apps that are live in the stores to old courses and forks. One copy, one account, one password between me and losing everything.

Among those 53 repos are apps that people use every day: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4) and [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4). Losing their code wouldn't be an inconvenience; it would be the end of those apps.

The goal was the **3-2-1** rule: three copies, on two different media, one of them off-site. By the end of the day I had four:

| Copy | Where | How it's refreshed |
|---|---|---|
| 1. Original | GitHub | Every `git push` |
| 2. Second service | Private GitLab | A GitHub Action, every night |
| 3. Fast disk | External SSD (exFAT) | `git-mirror.sh` |
| 4. Old USB stick | 15 GB USB flash drive (NTFS) | One double-click |

Sounds simple. Yet each of these four steps had at least one surprise.

Why now? A rise in hacking attacks, a growing workload and, of course, the need to demonstrate the previous articles in practice.

---

## Step 1: all repos to a private GitLab

In part three I showed Recipe A: a GitHub Action that sends one repo to GitLab. For 50 repos you don't want 50 workflows. So I created **one private repo** just for backups, with one script and one workflow:

```yaml
# .github/workflows/backup.yml
on:
  schedule:
    - cron: '0 2 * * *'     # every night at 02:00 UTC
  workflow_dispatch:         # and manually, with a button
jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./mirror-all.sh
        env:
          GH_TOKEN: ${{ secrets.GH_BACKUP_TOKEN }}
          GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}
          GH_OWNER: my-account
          GITLAB_GROUP: my-group
```

The `mirror-all.sh` script does three things for every repo:

1. clones it from GitHub (`git clone --mirror`);
2. pushes all branches and tags to GitLab. If the project doesn't exist there yet, GitLab creates it, as **private**, because the whole group is private;
3. **compares** the list of branches and tags on GitHub and GitLab. If they differ, it reports a `MISMATCH`.

The third point is the most important one. "The push succeeded" doesn't mean "everything arrived".

This needs two tokens: one for GitHub (to read private repos too) and one for GitLab (to write). I created both myself in the settings and pasted them into GitHub secrets myself.

### Surprise: 37 out of 37 fail

First run: **all 37 repos fail** with the same message:

```
remote: HTTP Basic: Access denied
fatal: Authentication failed for 'https://gitlab.com/...'
```

The token existed, had the right permissions (`write_repository`) and hadn't expired. On GitLab's token page it said:

> **Last used: Never**

That was the key. A token that has never been used, right after the workflow tried 37 times, can mean only one thing: **that token is not what's in the secret.** I had pasted something else from the clipboard.

The fix: *Rotate* the token in GitLab, then immediately `gh secret set GITLAB_TOKEN` and paste the new value. Second run: **37/37 OK.**

**Lesson:** when authentication fails, first look at **"Last used"** on the token. If it says *Never*, the problem isn't the permissions, it's what you pasted.

![First run: all 37 repos fail with Access denied](assets/github-series/30-access-denied.png)

![After rotating the token: Total OK: 37, problems: 0](assets/github-series/31-gitlab-ok.png)

It took a long time (about half an hour). It had never happened to me before, but there's a first time for everything.

### What goes to GitLab, and what doesn't

I decided: **only my own repos, no forks.** Forks are someone else's code. If GitHub disappears, the original still exists with its author. In the command, that's a single flag:

```bash
gh repo list "$GH_OWNER" --source --limit 500
```

`--source` means "no forks". That way 37 repos went to GitLab, about 750 MB.

One thing I watched out for: **the token expires.** GitLab doesn't allow tokens without an expiry date. I put a reminder in my calendar a month before it expires. When the token expires, the backup quietly stops working and the Action turns red. If you don't read GitHub's emails, you won't even notice.

---

## Step 2: a local mirror on an external SSD

GitLab is the off-site copy. I also wanted a copy that doesn't depend on the internet: an external SSD, formatted as **exFAT** (so it works on both Mac and Windows).

I ran the `git-mirror.sh` script from part three on all 53 repos, this time **including forks**. Locally there's no reason to save space.

Three surprises, all of them macOS-related.

### Surprise 1: "non-monotonic index"

After the first clone, `git fsck` reported an error for a pack file that definitely wasn't damaged:

```
error: non-monotonic index .git/objects/pack/._pack-3f2a….idx
```

Look at the file name: **`._pack-…`**. That's not Git's file. On disks that aren't APFS or HFS+ (so exFAT too), macOS creates a hidden "twin" with a `._` prefix next to every file, where it stores extended attributes. It does this **inside the `.git` folder too.** Git sees `._pack-….idx`, thinks it's an index, tries to read it and fails.

The fix: delete those files before and after every operation.

```bash
clean() { find "$1" -name '._*' -delete 2>/dev/null; }
```

For working copies (not mirrors) on an exFAT disk there's also a built-in command: `dot_clean -m .` in the project folder.

**Lesson:** if you keep Git repos on an exFAT disk and use a Mac, `._` files will break a repo sooner or later. You don't know they exist until something breaks.

### Surprise 2: a bash from 2007

I added a "with or without forks" option, which comes down to an empty or non-empty array of arguments:

```bash
SOURCE=(); [ "$FORKS" = 1 ] || SOURCE=(--source)
gh repo list ... "${SOURCE[@]}"
```

It works on Linux. On a Mac:

```
SOURCE[@]: unbound variable
```

Because of licensing, macOS still ships **bash 3.2** as `/bin/bash`. In that version, an empty array under `set -u` counts as an undefined variable. The fix is ugly, but it works everywhere:

```bash
gh repo list ... ${SOURCE[@]+"${SOURCE[@]}"}
```

### Surprise 3: no `timeout`

I wanted to limit how long a single `git fetch` may wait. On Linux: `timeout 30 git fetch`. On a Mac: `command not found`. `timeout` is part of GNU coreutils, and macOS doesn't have it.

For Git there's a workaround that works everywhere: limit just the SSH connection.

```bash
GIT_SSH_COMMAND="ssh -o ConnectTimeout=10" git fetch
```

### The result

```
done, errors: 0
```

**53 repos, 3.2 GB.** The recovery check (`fsck` + a test clone + a comparison with GitHub for every repo) takes about 4 minutes and ends with the only sentence you need to look at:

```
check done, problems: 0
```

The next morning, while I was making the images for this article, the check said **problems: 2**. Two mirrors were stale: one repo that changes every day, and one I'd committed to after the last mirror run. Nothing was broken, but without the check I wouldn't have known the backup was behind. One refresh, and it was back to `problems: 0`.

![The check finds two stale mirrors; after a refresh, problems: 0](assets/github-series/32-provera-zastareo.png)

That's why the check compares with GitHub instead of just asking "does the repo open". A backup that's valid but a week old can still cost you a week of work.

---

## Step 3: an old USB stick and 25,000 small files

The fourth copy: an old 15 GB USB flash drive, formatted as **NTFS**. The Mac writes to it through a third-party driver. I thought: this is the same job as the SSD, just slower.

### The mirror: better than expected

```
TARGET=/Volumes/usb/github ~/bin/git-mirror.sh
…
done, errors: 0          (12 min 53 s)
```

Interesting: the same mirror takes **1.6 GB** on NTFS and 3.2 GB on exFAT. On larger disks exFAT uses large blocks, so every small file takes more space than it needs. NTFS is more economical here.

### Working copies: a disaster

A mirror (a bare repo) has no "normal" files. It's a database Git can read, but you can't open `README.md` with a double-click. I wanted another folder with **ordinary working copies**, so that even someone who doesn't know Git could open the backup.

After **an hour:** 16 of 53 repos. The script was stuck on one repo with **25,503 tiny files**, which took up only 30 MB in total. The disk was so busy that even a plain `ls` of that folder took half a minute.

This isn't a Git problem or a script problem. **USB flash + NTFS driver + tens of thousands of small files = a few files per second.** Even `rsync` wouldn't help, because it would write the same files.

### The fix: one zip per repo

Git can create a zip of the current state from a mirror, exactly what you get on GitHub when you click **Code → Download ZIP**:

```bash
git -C repo.git archive --format=zip --prefix=repo/ -o repo.zip HEAD
```

For all 53 repos: **53 files, 1.8 GB, 7 minutes.** Instead of hundreds of thousands of small files, the disk writes 53 big ones, and that it can do quickly.

A zip keeps only the current state of the main branch, without history. That's fine, because the full history is in the mirror right next to it.

![Same USB stick: working copies 16/53 after an hour, zips 53/53 in 7 minutes](assets/github-series/33-zip-vs-radne-kopije.png)

**Lesson:** disk speed isn't a single number. A disk that copies one 2 GB movie in a minute can take hours to copy 2 GB of tiny files. When a backup goes to slow media, **pack it.**

### Everything with one double-click

For the USB stick I made a `.command` file on the Desktop. Double-click it in Finder and it:

1. asks whether to refresh the SSD from GitHub first;
2. copies the mirrors from the SSD to the USB stick with `rsync` (a few large pack files per repo, so it's fast);
3. runs the recovery check on the USB stick;
4. creates fresh zips.

Two decisions in that script are deliberate:

- `rsync --delete` works **only inside a single repo**, so old pack files don't pile up. A repo that disappears from the SSD **stays** on the USB stick. A backup must not delete things just because the source lost them.
- The script never deletes anything from the source (the SSD).

---

## What I learned

1. **"The push succeeded" is not a check.** Verify that the list of branches and tags matches on both ends.
2. **"Last used: Never"** on a token means you pasted the wrong value.
3. **Tokens expire.** Set a reminder before the expiry date, not after.
4. **exFAT + Mac = `._` files**, even in the `.git` folder. Clean them before and after.
5. **macOS is not Linux:** bash 3.2, no `timeout`. Test your scripts where they'll actually run.
6. **Tiny files kill slow disks.** Send mirrors and zips to a USB stick, not working copies.
7. **One command to check, one sentence to read.** If you have to read the whole output to know whether everything is fine, you won't read it.

## Checklist: before you believe your backup works

- [ ] The backup runs on its own (launchd, cron or an Action); it doesn't depend on your memory.
- [ ] There's at least one copy **outside** GitHub and at least one **off-site**.
- [ ] After the backup, the state on both ends is compared (branches, tags or the latest commit).
- [ ] You have **actually restored** a project from the backup at least once and run it.
- [ ] You know when your tokens expire, and you have a reminder.
- [ ] On an exFAT/NTFS disk, the script cleans up `._` files.
- [ ] One command says "problems: 0" or it doesn't.

## Conclusion

In one afternoon I went from one copy to four. None of the steps was hard, but **each one had a trap that no guide mentioned**: a wrongly pasted token, hidden macOS files, a bash from 2007, a USB stick that chokes on tiny files.

So the message of the whole series is the same as at the start: **a backup you've never tried to restore isn't a backup.** I tested mine 53 times, on two disks. Now I know it works.

How many copies of your code exist? Check tonight.

## About the author

**Srđan Ljuština** is a systems engineer, developer and technical writer. He builds mobile and desktop apps under the name srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4) (habits in 66 days), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4) (GPS coordinates) and [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4) (5-day forecast).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-4) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

{% endraw %}

---

**Series Navigation:** Part 4 of 4 | Previous: [← Automatic GitHub Backups (and Proving They Work)](github_series_3_automatic_backups.md)

**All Parts in This Series:**
- [Part 1: GitHub Basics for Solo Developers](github_series_1_basics.md)
- [Part 2: GitHub as a Backup and Recovery Tool](github_series_2_backup_recovery.md)
- [Part 3: Automatic GitHub Backups (and Proving They Work)](github_series_3_automatic_backups.md)
- **Part 4: I Backed Up 53 Repos in One Afternoon** (Current)
