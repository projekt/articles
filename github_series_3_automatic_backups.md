---
title: "Automatic GitHub Backups (and Proving They Work) (Part 3 of 4)"
description: "A local mirror that builds itself (cron/launchd), a recovery check script, and GitHub Actions recipes: mirror to GitLab and a verified weekly bundle."
keywords: "automatic GitHub backup, git mirror, GitHub Actions, GitLab mirror, launchd, cron, backup verification"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "en"
translation_key: "github_series_3_automatic_backups"
article_series: "GitHub for Solo Developers"
article_number: 3
reading_time: "10 minutes"
canonical_url: "https://projekt.github.io/articles/github_series_3_automatic_backups/"
---

🌐 **English** \| [Srpski](sr/github_serija_3_automatski_backup.md)

# GitHub for Solo Developers - Part 3: Automatic GitHub Backups (and Proving They Work)

**⏱️ 10-Minute Read**

{% raw %}
## Introduction

In the previous part we saw that GitHub keeps every version of every file, but also that it's **not the only copy you need**. The solution was a mirror on an external disk. The problem is that you have to run it by hand, and anything done by hand gets forgotten sooner or later.

In this part we automate two things:

1. **Backup:** a mirror of all your repos is created on its own, daily or weekly.
2. **Recovery check:** a script checks by itself that the backup can be restored and that it's fresh. If it isn't, it tells you.

The second one matters more than the first. **A backup you've never tried to restore isn't a backup, it's a hope.**

The first time I turned on an automatic backup to a second service, the very first run failed for all 37 repos because of a wrongly pasted token. If I hadn't looked at the result, I'd have believed the backup was working. And once everything was working, the check found two mirrors the next morning that were behind GitHub. Nothing was broken, but without the check I wouldn't have known even that.

## Two paths, two purposes

| | Local (cron / launchd) | GitHub Actions |
|---|---|---|
| Where the copy lives | Your external disk or NAS | Another service (GitLab, Codeberg) or an artifact on GitHub |
| Protects against losing your GitHub account | **Yes** | Only if it goes to another service |
| Runs when your computer is off | No | **Yes** |
| Secrets needed | Your SSH key, already on your computer | A key or token as a *secret* in the repo |

It's best to have both. If you pick one, for a solo developer the local mirror matters more, because it also protects against the worst case: a lost account.

## Method 1: a local mirror that builds itself

### The mirror script

The script gets the list of all your repos through the GitHub CLI (`gh`). For a new repo it creates a mirror; an existing one it refreshes. At the end it writes a line to a log and returns the number of errors, so cron or launchd know whether everything went fine.

```bash
#!/bin/bash
# ~/bin/git-mirror.sh – mirror all GitHub repos to an external disk
set -uo pipefail
GH_USER="${GH_USER:-username}"
TARGET="${TARGET:-/Volumes/Backup/git-mirror}"
FILTER="${FILTER:-.}"            # e.g. FILTER='^username/app-' for only some repos
[ -d "$(dirname "$TARGET")" ] || { echo "Disk not connected: $TARGET"; exit 1; }
mkdir -p "$TARGET" && cd "$TARGET" || exit 1
errors=0
while read -r r; do
  d="$(basename "$r").git"
  if [ -d "$d" ]; then
    git -C "$d" remote update --prune >/dev/null 2>&1 && echo "updated  $d" || { echo "ERROR    $d"; errors=$((errors+1)); }
  else
    git clone --quiet --mirror "git@github.com:$r.git" "$d" && echo "new      $d" || { echo "ERROR    $d"; errors=$((errors+1)); }
  fi
done < <(gh repo list "$GH_USER" --limit 500 --json nameWithOwner -q '.[].nameWithOwner' | grep -E "$FILTER")
echo "$(date '+%F %T') done, errors: $errors" | tee -a "$TARGET/mirror.log"
exit $errors
```

Two small details that make a difference:

- **The disk check at the start.** If the external disk isn't connected, the script must not quietly create `/Volumes/Backup` on the internal disk and "successfully" back up to the wrong place.
- **`--prune`** removes branches from the mirror that you deleted on GitHub, so the mirror is an exact copy.

### The recovery check script

For every mirror it checks three things:

1. **Integrity:** `git fsck` checks that no object is damaged.
2. **Recovery:** it clones the mirror into a temporary folder. That's exactly what you'd do after a disaster.
3. **Freshness:** the latest commit in the mirror must be the same as on GitHub.

```bash
#!/bin/bash
# ~/bin/check-recovery.sh – can every mirror be restored, and is it fresh?
set -uo pipefail
TARGET="${TARGET:-/Volumes/Backup/git-mirror}"
TMP="$(mktemp -d)"; trap 'rm -rf "$TMP"' EXIT
bad=0
for m in "$TARGET"/*.git; do
  name="$(basename "$m" .git)"
  # 1. object integrity
  git -C "$m" fsck --no-progress >/dev/null 2>&1 || { echo "ERROR  $name: fsck"; bad=$((bad+1)); continue; }
  # 2. recovery: clone the mirror into a temporary folder
  git clone --quiet "$m" "$TMP/$name" 2>/dev/null || { echo "ERROR  $name: clone"; bad=$((bad+1)); continue; }
  # 3. freshness: same latest commit as on GitHub
  url="$(git -C "$m" config remote.origin.url)"
  gh_head="$(git ls-remote "$url" HEAD | cut -f1)"
  local_head="$(git -C "$m" rev-parse HEAD)"
  if [ "$gh_head" != "$local_head" ]; then echo "STALE  $name: mirror ${local_head:0:7}, GitHub ${gh_head:0:7}"; bad=$((bad+1)); continue; fi
  echo "OK     $name  ${local_head:0:7}  $(git -C "$TMP/$name" ls-files | wc -l | tr -d ' ') files"
done
echo "$(date '+%F %T') check done, problems: $bad" | tee -a "$TARGET/check.log"
[ "$bad" -eq 0 ] || osascript -e "display notification \"Problems: $bad\" with title \"Git backup\"" 2>/dev/null
exit $bad
```

On macOS, `osascript` sends you a notification when something is wrong. On Linux, replace it with `notify-send` or an email.

### A test run

I tried both scripts on the public repo from the previous part, `git-recovery-demo`. On the first run the mirror is created, and the check says everything is fine:

![git-mirror.sh creates the mirror, the recovery check confirms it's valid](assets/github-series/26-mirror-provera.png)

But what if the mirror falls behind, for example because the disk wasn't connected for a week? I simulated that by moving the mirror back to an older commit. The check catches it immediately, and after a new mirror run everything is fine again:

![The check detects a stale mirror; after a refresh it's OK again](assets/github-series/27-zastareo-mirror.png)

**That's why the check can't be just "do the files exist".** A stale backup looks perfectly fine until you need it.

### Running it automatically

**Linux: cron.** Run `crontab -e`, then mirror every day at 2:00 and check on Sundays at 3:00:

```
0 2 * * *  GH_USER=username TARGET=/mnt/backup/git-mirror $HOME/bin/git-mirror.sh   >> $HOME/git-mirror.log 2>&1
0 3 * * 0  TARGET=/mnt/backup/git-mirror $HOME/bin/check-recovery.sh                 >> $HOME/git-mirror.log 2>&1
```

**macOS: launchd.** Cron works on a Mac too, but launchd is the better choice: if the Mac was asleep at 2:00, the job runs as soon as it wakes up. The file `~/Library/LaunchAgents/com.username.git-mirror.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.username.git-mirror</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string><string>-lc</string>
    <string>$HOME/bin/git-mirror.sh &amp;&amp; $HOME/bin/check-recovery.sh</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>GH_USER</key><string>username</string>
    <key>TARGET</key><string>/Volumes/Backup/git-mirror</string>
  </dict>
  <key>StartCalendarInterval</key>
  <dict><key>Hour</key><integer>2</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardOutPath</key><string>/tmp/git-mirror.log</string>
  <key>StandardErrorPath</key><string>/tmp/git-mirror.log</string>
</dict>
</plist>
```

Enable it and do a test run:

```bash
launchctl load ~/Library/LaunchAgents/com.username.git-mirror.plist
launchctl start com.username.git-mirror
```

Notes for the Mac:

- `bash -lc` loads your profile, so launchd finds `gh` and `git` from Homebrew.
- The first time, macOS may ask whether `bash` may access the external disk. Allow it, or the script fails with "Operation not permitted".
- `gh` and your SSH key must work without a password in the background: check `gh auth status`, and keep the key in the macOS Keychain (`ssh-add --apple-use-keychain`).

## Method 2: GitHub Actions

GitHub Actions runs even when your computer is off. But be careful: **a backup that stays on GitHub doesn't protect you from losing your GitHub account.** That's why there are two recipes here, with different purposes.

### Recipe A: mirror to another service

On every push, and once a week just in case, the whole repo goes to another service. I chose GitLab; Codeberg works the same way. This is a real copy outside GitHub.

Setup:

1. On GitLab, create an empty private project. **Uncheck** "Initialize repository with a README", because a mirror has to go into an empty repo.
2. Create a separate SSH key just for this: `ssh-keygen -t ed25519 -f mirror_key -N ""`.
3. Add the public part (`mirror_key.pub`) on GitLab: Settings → Repository → **Deploy keys** → Add new key, and check **Grant write permissions to this key**.
4. Test the key: `ssh -i mirror_key -T git@gitlab.com` should answer "Welcome to GitLab".
5. Add the private part to the GitHub repo as a secret, most easily with the GitHub CLI:
   ```bash
   gh secret set MIRROR_SSH_KEY --repo username/my-app < mirror_key
   ```
   (or in the browser: Settings → Secrets and variables → Actions). Then **delete both files from your disk**. The key now exists only as a secret on GitHub and as a deploy key on GitLab, and it works for this one repo only.

The file `.github/workflows/mirror.yml`:

```yaml
name: Mirror
on:
  push:
  schedule:
    - cron: '0 3 * * 0'      # Sundays at 3:00 UTC
  workflow_dispatch:          # and manually, with a button
jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - name: Mirror clone from GitHub
        run: git clone --mirror "https://x-access-token:${{ github.token }}@github.com/${{ github.repository }}.git" repo.git
      - name: Push to GitLab
        env:
          KEY: ${{ secrets.MIRROR_SSH_KEY }}
        run: |
          mkdir -p ~/.ssh && echo "$KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan gitlab.com >> ~/.ssh/known_hosts
          cd repo.git && git push --mirror git@gitlab.com:username/${{ github.event.repository.name }}.git
```

Why `git clone --mirror` and not `actions/checkout`? Checkout fetches only one branch. A mirror fetches **all** branches and tags, and `push --mirror` transfers all of them.

I tried this on `git-recovery-demo`. After a push, the workflow moves everything to GitLab in 3 seconds:

![GitHub Actions: the Mirror workflow finished successfully](assets/github-series/28-actions-mirror.png)

GitLab has the same history, the same commit hashes and the same `v1.0` tag:

![The same commit history on GitLab](assets/github-series/29-gitlab-mirror.png)

The quickest way to confirm the copies really are identical is `git ls-remote` on both services. The same hash means the same content, bit for bit.

One trap: by default GitLab **protects `main`** against force pushes. If you rewrite history on GitHub (`push --force`), the mirror on GitLab will reject it and the workflow will fail. For a backup that's actually good, because the old history stays safe on GitLab.

### Recipe B: a weekly bundle + an automatic check

If you don't have a second service, Actions can at least create a `bundle` (the whole repo in a single file, which we saw in part 2), store it as an artifact, and **immediately check** that it can be restored:

```yaml
name: Backup bundle
on:
  schedule:
    - cron: '0 4 * * 0'
  workflow_dispatch:
jobs:
  bundle:
    runs-on: ubuntu-latest
    steps:
      - name: Mirror and bundle
        run: |
          git clone --mirror "https://x-access-token:${{ github.token }}@github.com/${{ github.repository }}.git" repo.git
          git -C repo.git bundle create "$PWD/backup.bundle" --all
      - name: Recovery check
        run: |
          git bundle verify backup.bundle
          git clone backup.bundle restored
          test "$(git -C restored rev-parse HEAD)" = "$(git -C repo.git rev-parse HEAD)"
          echo "Recovery OK: $(git -C restored log --oneline | wc -l) commits"
      - uses: actions/upload-artifact@v4
        with:
          name: backup-${{ github.run_number }}
          path: backup.bundle
          retention-days: 90
```

If any step of the check fails, the workflow turns red and GitHub sends you an email. You can download the artifact from that run's page (Actions → Backup bundle → Artifacts) and restore it with `git clone backup.bundle`.

Limits of recipe B:

- Artifacts are kept for 90 days at most.
- They stay **on GitHub**, so they don't help if you lose your account. This protects you from a force push, a deleted branch or a mistake, not from losing the account.

### Traps with scheduled workflows

- **Scheduled workflows get disabled** in public repos after 60 days without activity. GitHub sends a warning email, but it's easy to miss. A manual `workflow_dispatch` or any commit starts them again.
- **The time is in UTC**, not your local time.
- **Scheduled runs are delayed** when GitHub is busy, sometimes by tens of minutes. For a backup, that's not a problem.

## My setup

This is what actually runs for me now:

| What | How | How often |
|---|---|---|
| All my repos (no forks) to a private GitLab | GitHub Actions, one backup repo with a script | Every night |
| All repos (forks too) to an external SSD | `git-mirror.sh` | By hand; launchd is ready for daily runs |
| Recovery check | `check-recovery.sh`, must say `problems: 0` | After every mirror run |
| A copy on an old USB stick | One script on the Desktop: rsync from the SSD, check and zips | Whenever I plug in the USB stick |
| The demo repo from this article | Recipe A, mirror to GitLab | On every push |

What this looked like in practice, with every mistake along the way, is the subject of part four.

## Conclusion

A backup that depends on your memory isn't a backup. Two short scripts and one scheduled job do it for you. The recovery check tells you **when something isn't working**, before you need the backup.

A final rule: **test what you'll actually do in a disaster.** Not "does the file exist", but "can I restore the project from here and run it".

## About the author

**Srđan Ljuština** is a systems engineer, developer and technical writer. He builds mobile and desktop apps under the name srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-3) (habits in 66 days), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-3) (GPS coordinates) and [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-3) (5-day forecast).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-3) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

{% endraw %}

---

**Series Navigation:** Part 3 of 4 | Previous: [← GitHub as a Backup and Recovery Tool](github_series_2_backup_recovery.md) | Next: [I Backed Up 53 Repos in One Afternoon →](github_series_4_53_repos.md)

**All Parts in This Series:**
- [Part 1: GitHub Basics for Solo Developers](github_series_1_basics.md)
- [Part 2: GitHub as a Backup and Recovery Tool](github_series_2_backup_recovery.md)
- **Part 3: Automatic GitHub Backups (and Proving They Work)** (Current)
- [Part 4: I Backed Up 53 Repos in One Afternoon](github_series_4_53_repos.md)
