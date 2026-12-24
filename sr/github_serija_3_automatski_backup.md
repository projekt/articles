---
title: "Automatski backup GitHub repoa i automatska provera oporavka (deo 3 od 4)"
description: "Lokalni mirror koji se sam pravi (cron/launchd), skripta za proveru oporavka i GitHub Actions recepti: mirror na GitLab i nedeljni bundle sa proverom."
keywords: "automatski GitHub backup, git mirror, GitHub Actions, GitLab mirror, launchd, cron, provera backup-a"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "sr-Latn"
translation_key: "github_series_3_automatic_backups"
article_series: "GitHub za solo programere"
article_number: 3
reading_time: "10 minuta"
canonical_url: "https://projekt.github.io/articles/sr/github_serija_3_automatski_backup/"
---

🌐 [English](../github_series_3_automatic_backups.md) \| **Srpski**

# GitHub za solo programere – deo 3: Automatski backup GitHub repoa i automatska provera oporavka

**⏱️ Čitanje: 10 minuta**

{% raw %}
## Uvod

U prethodnom delu smo videli da GitHub čuva svaku verziju svakog fajla, ali i da **nije jedina kopija** koja ti treba. Rešenje je bilo mirror na eksternom disku. Problem je što ga moraš pokretati ručno, a sve što se radi ručno, kad-tad se zaboravi.

U ovom delu automatizujemo dve stvari:

1. **Backup:** mirror svih repoa se pravi sam, jednom dnevno ili nedeljno.
2. **Provera oporavka:** skripta sama proveri da li se backup može vratiti i da li je svež. Ako nije, javi ti.

Druga stvar je važnija od prve. **Backup koji nikad nisi probao da vratiš nije backup, nego nada.**

Kad sam prvi put uključio automatski backup na drugi servis, prvo pokretanje je palo za svih 37 repoa, zbog pogrešno nalepljenog tokena. Da nisam pogledao rezultat, mislio bih da backup radi. A kad je sve proradilo, provera je sledećeg jutra našla dva mirror-a koja su kasnila za GitHub-om. Ništa nije bilo pokvareno, ali bez provere ne bih ni to znao.

## Dva puta, dve namene

| | Lokalno (cron / launchd) | GitHub Actions |
|---|---|---|
| Gde je kopija | Tvoj eksterni disk ili NAS | Drugi servis (GitLab, Codeberg) ili artefakt na GitHub-u |
| Štiti od gubitka GitHub naloga | **Da** | Samo ako ide na drugi servis |
| Radi kad je računar ugašen | Ne | **Da** |
| Potrebne tajne | Tvoj SSH ključ, već na računaru | Ključ ili token kao *secret* u repou |

Najbolje je imati oba. Ako biraš jedan, za programera koji radi sam lokalni mirror je važniji, jer štiti i od najgoreg scenarija: izgubljenog naloga.

## Način 1: lokalni mirror koji se pravi sam

### Skripta za mirror

Skripta preuzima spisak svih tvojih repoa preko GitHub CLI (`gh`). Za nov repo pravi mirror, a postojeći osvežava. Na kraju upiše red u log i vrati broj grešaka, da bi cron ili launchd znali da li je sve prošlo.

```bash
#!/bin/bash
# ~/bin/git-mirror.sh – mirror svih GitHub repoa na eksterni disk
set -uo pipefail
KORISNIK="${KORISNIK:-korisnik}"
CILJ="${CILJ:-/Volumes/Backup/git-mirror}"
FILTER="${FILTER:-.}"            # npr. FILTER='^korisnik/app-' samo za neke repoe
[ -d "$(dirname "$CILJ")" ] || { echo "Disk nije prikljucen: $CILJ"; exit 1; }
mkdir -p "$CILJ" && cd "$CILJ" || exit 1
greske=0
while read -r r; do
  d="$(basename "$r").git"
  if [ -d "$d" ]; then
    git -C "$d" remote update --prune >/dev/null 2>&1 && echo "osvezen  $d" || { echo "GRESKA   $d"; greske=$((greske+1)); }
  else
    git clone --quiet --mirror "git@github.com:$r.git" "$d" && echo "nov      $d" || { echo "GRESKA   $d"; greske=$((greske+1)); }
  fi
done < <(gh repo list "$KORISNIK" --limit 500 --json nameWithOwner -q '.[].nameWithOwner' | grep -E "$FILTER")
echo "$(date '+%F %T') gotovo, gresaka: $greske" | tee -a "$CILJ/mirror.log"
exit $greske
```

Dve sitnice koje prave razliku:

- **Provera diska na početku.** Ako eksterni disk nije priključen, skripta ne sme tiho da napravi `/Volumes/Backup` na internom disku i „uspešno“ radi backup na pogrešno mesto.
- **`--prune`** briše iz mirror-a grane koje si obrisao na GitHub-u, pa je mirror tačna kopija.

### Skripta za proveru oporavka

Za svaki mirror proverava tri stvari:

1. **Integritet:** `git fsck` proverava da nijedan objekat nije oštećen.
2. **Oporavak:** pravi klon iz mirror-a u privremeni folder. To je ono što bi uradio posle katastrofe.
3. **Svežinu:** poslednji commit u mirror-u mora biti isti kao na GitHub-u.

```bash
#!/bin/bash
# ~/bin/provera-oporavka.sh – da li se svaki mirror moze vratiti i da li je svez
set -uo pipefail
CILJ="${CILJ:-/Volumes/Backup/git-mirror}"
TMP="$(mktemp -d)"; trap 'rm -rf "$TMP"' EXIT
lose=0
for m in "$CILJ"/*.git; do
  ime="$(basename "$m" .git)"
  # 1. integritet objekata
  git -C "$m" fsck --no-progress >/dev/null 2>&1 || { echo "GRESKA  $ime: fsck"; lose=$((lose+1)); continue; }
  # 2. oporavak: klon iz mirror-a u privremeni folder
  git clone --quiet "$m" "$TMP/$ime" 2>/dev/null || { echo "GRESKA  $ime: clone"; lose=$((lose+1)); continue; }
  # 3. svezina: isti poslednji commit kao na GitHub-u
  url="$(git -C "$m" config remote.origin.url)"
  gh_head="$(git ls-remote "$url" HEAD | cut -f1)"
  lok_head="$(git -C "$m" rev-parse HEAD)"
  if [ "$gh_head" != "$lok_head" ]; then echo "ZASTAREO $ime: mirror ${lok_head:0:7}, GitHub ${gh_head:0:7}"; lose=$((lose+1)); continue; fi
  echo "OK      $ime  ${lok_head:0:7}  $(git -C "$TMP/$ime" ls-files | wc -l | tr -d ' ') fajlova"
done
echo "$(date '+%F %T') provera gotova, problema: $lose" | tee -a "$CILJ/provera.log"
[ "$lose" -eq 0 ] || osascript -e "display notification \"Problema: $lose\" with title \"Git backup\"" 2>/dev/null
exit $lose
```

Na macOS-u te `osascript` obavesti notifikacijom kad nešto nije u redu. Na Linux-u ga zameni sa `notify-send` ili slanjem mejla.

### Probni krug

Probao sam obe skripte na javnom repou iz prethodnog dela, `git-recovery-demo`. Prvi put mirror nastaje, a provera kaže da je sve u redu:

![git-mirror.sh pravi mirror, provera-oporavka.sh potvrđuje da je ispravan](../assets/github-series/sr/26-mirror-provera.png)

A šta ako mirror zaostane, na primer jer disk nedelju dana nije bio priključen? Simulirao sam to tako što sam mirror vratio na stariji commit. Provera to odmah uhvati, a posle novog mirror-a je opet sve u redu:

![Provera otkriva zastareo mirror, posle osvežavanja je opet OK](../assets/github-series/sr/27-zastareo-mirror.png)

**Zato provera ne sme da bude samo „da li fajlovi postoje“.** Zastareo backup izgleda potpuno ispravno sve dok ti ne zatreba.

### Automatsko pokretanje

**Linux: cron.** `crontab -e`, pa mirror svaki dan u 2:00 i provera nedeljom u 3:00:

```
0 2 * * *  KORISNIK=korisnik CILJ=/mnt/backup/git-mirror $HOME/bin/git-mirror.sh       >> $HOME/git-mirror.log 2>&1
0 3 * * 0  CILJ=/mnt/backup/git-mirror $HOME/bin/provera-oporavka.sh                     >> $HOME/git-mirror.log 2>&1
```

**macOS: launchd.** Cron radi i na Mac-u, ali launchd je bolji izbor: ako je Mac spavao u 2:00, posao se pokrene čim se probudi. Fajl `~/Library/LaunchAgents/rs.korisnik.git-mirror.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>rs.korisnik.git-mirror</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string><string>-lc</string>
    <string>$HOME/bin/git-mirror.sh &amp;&amp; $HOME/bin/provera-oporavka.sh</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>KORISNIK</key><string>korisnik</string>
    <key>CILJ</key><string>/Volumes/Backup/git-mirror</string>
  </dict>
  <key>StartCalendarInterval</key>
  <dict><key>Hour</key><integer>2</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardOutPath</key><string>/tmp/git-mirror.log</string>
  <key>StandardErrorPath</key><string>/tmp/git-mirror.log</string>
</dict>
</plist>
```

Uključivanje i probno pokretanje:

```bash
launchctl load ~/Library/LaunchAgents/rs.korisnik.git-mirror.plist
launchctl start rs.korisnik.git-mirror
```

Napomene za Mac:

- `bash -lc` učitava tvoj profil, pa launchd nalazi `gh` i `git` iz Homebrew-a.
- Prvi put macOS može da pita da li `bash` sme da pristupi eksternom disku. Dozvoli, inače skripta pada sa „Operation not permitted“.
- `gh` i SSH ključ moraju da rade bez lozinke u pozadini: `gh auth status` i ključ u macOS Keychain-u (`ssh-add --apple-use-keychain`).

## Način 2: GitHub Actions

GitHub Actions radi i kad je tvoj računar ugašen. Ali pazi: **backup koji ostaje na GitHub-u ne štiti od gubitka GitHub naloga.** Zato su ovde dva recepta sa različitom namenom.

### Recept A: mirror na drugi servis

Na svaki push, i jednom nedeljno za svaki slučaj, ceo repo ide na drugi servis. Ja sam izabrao GitLab, a isto radi i sa Codeberg-om. To je prava kopija van GitHub-a.

Priprema:

1. Na GitLab-u napravi prazan privatni projekat. **Isključi** „Initialize repository with a README“, jer mirror mora da ide u prazan repo.
2. Napravi poseban SSH ključ samo za ovo: `ssh-keygen -t ed25519 -f mirror_key -N ""`.
3. Javni deo (`mirror_key.pub`) dodaj na GitLab-u: Settings → Repository → **Deploy keys** → Add new key, i uključi **Grant write permissions to this key**.
4. Proveri ključ: `ssh -i mirror_key -T git@gitlab.com` treba da odgovori „Welcome to GitLab“.
5. Privatni deo dodaj u GitHub repo kao secret, najlakše preko GitHub CLI:
   ```bash
   gh secret set MIRROR_SSH_KEY --repo korisnik/moja-aplikacija < mirror_key
   ```
   (ili u browseru: Settings → Secrets and variables → Actions). Posle toga **obriši oba fajla sa diska**. Ključ sada postoji samo kao secret na GitHub-u i kao deploy key na GitLab-u, i služi samo za ovaj jedan repo.

Fajl `.github/workflows/mirror.yml`:

```yaml
name: Mirror
on:
  push:
  schedule:
    - cron: '0 3 * * 0'      # nedeljom u 3:00 UTC
  workflow_dispatch:          # i ručno, dugmetom
jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - name: Mirror klon sa GitHub-a
        run: git clone --mirror "https://x-access-token:${{ github.token }}@github.com/${{ github.repository }}.git" repo.git
      - name: Push na GitLab
        env:
          KEY: ${{ secrets.MIRROR_SSH_KEY }}
        run: |
          mkdir -p ~/.ssh && echo "$KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan gitlab.com >> ~/.ssh/known_hosts
          cd repo.git && git push --mirror git@gitlab.com:korisnik/${{ github.event.repository.name }}.git
```

Zašto `git clone --mirror`, a ne `actions/checkout`? Checkout donosi samo jednu granu. Mirror donosi **sve** grane i tagove, a `push --mirror` ih sve prenese.

Probao sam ovo na `git-recovery-demo`. Posle push-a workflow za 3 sekunde prenese sve na GitLab:

![GitHub Actions: workflow Mirror uspešno završen](../assets/github-series/28-actions-mirror.png)

Na GitLab-u je ista istorija, isti hash-evi commit-ova i isti tag `v1.0`:

![Ista istorija commit-ova na GitLab-u](../assets/github-series/29-gitlab-mirror.png)

Da su kopije stvarno iste, najbrže proveriš sa `git ls-remote` na oba servisa. Isti hash znači isti sadržaj, bit po bit.

Jedna zamka: GitLab podrazumevano **štiti `main`** od force push-a. Ako na GitHub-u prepišeš istoriju (`push --force`), mirror na GitLab-u će to odbiti i workflow će pasti. Za backup je to zapravo dobro, jer stara istorija ostaje sačuvana na GitLab-u.

### Recept B: nedeljni bundle + automatska provera

Ako nemaš drugi servis, Actions može bar da napravi `bundle` (ceo repo u jednom fajlu, videli smo ga u 2. delu), da ga sačuva kao artefakt i da **odmah proveri** da se iz njega može vratiti:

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
      - name: Mirror i bundle
        run: |
          git clone --mirror "https://x-access-token:${{ github.token }}@github.com/${{ github.repository }}.git" repo.git
          git -C repo.git bundle create "$PWD/backup.bundle" --all
      - name: Provera oporavka
        run: |
          git bundle verify backup.bundle
          git clone backup.bundle vraceno
          test "$(git -C vraceno rev-parse HEAD)" = "$(git -C repo.git rev-parse HEAD)"
          echo "Oporavak OK: $(git -C vraceno log --oneline | wc -l) commit-ova"
      - uses: actions/upload-artifact@v4
        with:
          name: backup-${{ github.run_number }}
          path: backup.bundle
          retention-days: 90
```

Ako bilo koji korak provere padne, workflow je crven i GitHub ti pošalje mejl. Artefakt možeš da preuzmeš sa stranice tog pokretanja (Actions → Backup bundle → Artifacts) i vratiš sa `git clone backup.bundle`.

Ograničenja recepta B:

- Artefakti se čuvaju najviše 90 dana.
- Ostaju **na GitHub-u**, pa ne pomažu ako izgubiš nalog. Ovo štiti od force push-a, obrisane grane ili greške, ne od gubitka naloga.

### Zamke sa zakazanim workflow-ima

- **Zakazani workflow-i se gase** u javnim repoima ako nema aktivnosti 60 dana. GitHub pošalje mejl upozorenja, ali ga je lako prevideti. Ručni `workflow_dispatch` ili bilo koji commit ih ponovo pokreće.
- **Vreme je u UTC**, ne po tvom satu.
- **Zakazano pokretanje kasni** kad je GitHub opterećen, ponekad i desetine minuta. Za backup to nije problem.

## Moj sistem

Ovo je ono što sada stvarno radi kod mene:

| Šta | Kako | Koliko često |
|---|---|---|
| Svi moji repoi (bez forkova) na privatni GitLab | GitHub Actions, jedan backup repo sa skriptom | Svake noći |
| Svi repoi (i forkovi) na eksterni SSD | `git-mirror.sh` | Ručno, a launchd je spreman za svakodnevno |
| Provera oporavka | `provera-oporavka.sh`, mora da kaže `problema: 0` | Posle svakog mirror-a |
| Kopija na stari USB | Jedna skripta na Desktop-u: rsync sa SSD-a, provera i zip-ovi | Kad priključim USB |
| Demo repo iz ovog članka | Recept A, mirror na GitLab | Na svaki push |

Kako je to izgledalo u praksi, sa svim greškama usput, opisujem u četvrtom delu.

## Zaključak

Backup koji zavisi od tvog pamćenja nije backup. Dve kratke skripte i jedan zakazan posao rade to umesto tebe. Provera oporavka ti kaže **kad nešto ne radi**, pre nego što ti backup zatreba.

Pravilo za kraj: **proveravaj ono što ćeš stvarno raditi u katastrofi.** Ne „da li fajl postoji“, nego „mogu li odavde da vratim projekat i da ga pokrenem“.

## O autoru

**Srđan Ljuština**, sistem inženjer, programer i tehnički pisac. Pravi mobilne i desktop aplikacije pod imenom srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-3) (navike za 66 dana), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-3) (GPS koordinate) i [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-3) (prognoza za 5 dana).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-3) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

{% endraw %}

---

**Navigacija kroz seriju:** deo 3 od 4 | Prethodni: [← GitHub kao backup i alat za oporavak](github_serija_2_backup_oporavak.md) | Sledeći: [Backup 53 repoa za jedno popodne →](github_serija_4_53_repoa.md)

**Svi delovi serije:**
- [Deo 1: GitHub osnove za programera koji radi sam](github_serija_1_osnove.md)
- [Deo 2: GitHub kao backup i alat za oporavak](github_serija_2_backup_oporavak.md)
- **Deo 3: Automatski backup GitHub repoa i automatska provera oporavka** (ovaj članak)
- [Deo 4: Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo.](github_serija_4_53_repoa.md)
