---
title: "Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo. (deo 4 od 4)"
description: "Pravi backup 53 repoa na GitLab, SSD i stari USB: pogrešno nalepljen token, macOS ._ fajlovi, bash 3.2 i 25.000 sitnih fajlova."
keywords: "GitHub backup, GitLab, exFAT, macOS, bash 3.2, git archive, iskustva sa backup-om"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "sr-Latn"
translation_key: "github_series_4_53_repos"
article_series: "GitHub za solo programere"
article_number: 4
reading_time: "10 minuta"
canonical_url: "https://projekt.github.io/articles/sr/github_serija_4_53_repoa/"
---

🌐 [English](../github_series_4_53_repos.md) \| **Srpski**

# GitHub za solo programere – deo 4: Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo.

**⏱️ Čitanje: 10 minuta**

{% raw %}
## Uvod

U prva tri dela sam pisao kako bi backup trebalo da izgleda. U ovom delu pišem šta se desilo kad sam to zaista uradio, na svim svojim projektima, za jedno popodne.

Polazna tačka: **sve je bilo samo na GitHubu.** 53 repoa (37 mojih i 16 forkova), od aplikacija koje su u prodavnicama do starih kurseva i forkova. Jedna kopija, jedan nalog, jedna lozinka između mene i gubitka svega.

Među tih 53 repoa su i aplikacije koje ljudi svakodnevno koriste: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4) i [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4). Izgubiti njihov kod ne bi bila neprijatnost, nego kraj tih aplikacija.

Cilj je bilo pravilo **3-2-1**: tri kopije, na dva različita medija, od toga jedna van kuće. Na kraju dana imao sam četiri:

| Kopija | Gde | Kako se osvežava |
|---|---|---|
| 1. Original | GitHub | Svaki `git push` |
| 2. Drugi servis | Privatni GitLab | GitHub Action, svake noći |
| 3. Brzi disk | Eksterni SSD (exFAT) | `git-mirror.sh` |
| 4. Stari USB | USB fleš od 15 GB (NTFS) | Jedan dupli klik |

Zvuči jednostavno. Svaki od ova četiri koraka je ipak imao bar jedno iznenađenje.

Zašto baš sada? Povećan broj hakerskih napada, povećan obim posla i, naravno, potreba da demonstriram prethodne članke.

---

## Korak 1: svi repoi na privatni GitLab

U trećem delu sam pokazao Recept A: GitHub Action koji jedan repo šalje na GitLab. Za 50 repoa ne želiš 50 workflow-a. Zato sam napravio **jedan privatni repo** samo za backup, sa jednom skriptom i jednim workflow-om:

```yaml
# .github/workflows/backup.yml
on:
  schedule:
    - cron: '0 2 * * *'     # svake noći u 02:00 UTC
  workflow_dispatch:         # i ručno, dugmetom
jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./mirror-all.sh
        env:
          GH_TOKEN: ${{ secrets.GH_BACKUP_TOKEN }}
          GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}
          GH_OWNER: moj-nalog
          GITLAB_GROUP: moja-grupa
```

Skripta `mirror-all.sh` radi tri stvari za svaki repo:

1. klonira ga sa GitHuba (`git clone --mirror`);
2. pošalje sve grane i tagove na GitLab. Ako projekat tamo ne postoji, GitLab ga sam napravi, i to kao **privatan**, jer je takva cela grupa;
3. **uporedi** spisak grana i tagova na GitHubu i GitLabu. Ako se razlikuju, prijavi `RAZLIKA`.

Treća tačka je najvažnija. „Push je prošao“ ne znači „sve je stiglo“.

Za ovo trebaju dva tokena: jedan za GitHub (da čita i privatne repoe), drugi za GitLab (da piše). Oba sam sam napravio u podešavanjima i sam ih nalepio u GitHub secrets.

### Iznenađenje: 37 od 37 pada

Prvo pokretanje: **svih 37 repoa pada** sa istom porukom:

```
remote: HTTP Basic: Access denied
fatal: Authentication failed for 'https://gitlab.com/...'
```

Token je bio napravljen, imao je dobra prava (`write_repository`), nije istekao. U GitLabu, na stranici sa tokenima, pisalo je:

> **Last used: Never**

To je bio ključ. Token koji nikad nije korišćen, a workflow je upravo pokušao 37 puta, znači samo jedno: **u secret nije nalepljen taj token.** Nalepio sam nešto drugo iz clipboard-a.

Rešenje: *Rotate* tokena u GitLabu, pa odmah `gh secret set GITLAB_TOKEN` i nalepiti novu vrednost. Drugo pokretanje: **37/37 OK.**

**Pouka:** kad autentikacija ne radi, prvo pogledaj **„Last used“** na tokenu. Ako piše *Never*, problem nije u pravima nego u tome šta si nalepio.

![Prvo pokretanje: svih 37 repoa pada sa Access denied](../assets/github-series/sr/30-access-denied.png)

![Posle rotacije tokena: Ukupno OK: 37, problema: 0](../assets/github-series/sr/31-gitlab-ok.png)

Trajalo je dugo (oko pola sata). Nije mi se dešavalo ranije, ali sve ima svoj prvi put.

### Šta ide na GitLab, a šta ne

Odlučio sam: **samo moji repoi, bez forkova.** Forkovi su tuđ kod. Ako GitHub nestane, original i dalje postoji kod autora. U komandi je to jedan parametar:

```bash
gh repo list "$GH_OWNER" --source --limit 500
```

`--source` znači „bez forkova“. Tako je na GitLab otišlo 37 repoa, oko 750 MB.

Jedna stvar na koju sam pazio: **token ističe.** GitLab ne dozvoljava token bez roka. Stavio sam podsetnik u kalendar mesec dana pre isteka. Kad token istekne, backup tiho prestaje da radi, a Action postaje crven. Ako ne gledaš mejlove od GitHuba, nećeš ni primetiti.

---

## Korak 2: lokalni mirror na eksterni SSD

GitLab je kopija „van kuće“. Hteo sam i kopiju koja ne zavisi od interneta: eksterni SSD, formatiran kao **exFAT** (da radi i na Mac-u i na Windows-u).

Skriptu `git-mirror.sh` iz trećeg dela sam pustio na svih 53 repoa, ovog puta **sa forkovima**. Lokalno nema razloga za štednju.

Tri iznenađenja, sva vezana za macOS.

### Iznenađenje 1: „non-monotonic index“

Posle prvog kloniranja, `git fsck` je javljao grešku za pack fajl koji sigurno nije bio oštećen:

```
error: non-monotonic index .git/objects/pack/._pack-3f2a….idx
```

Pogledaj ime fajla: **`._pack-…`**. To nije Git-ov fajl. macOS na diskovima koji nisu APFS ili HFS+ (dakle i na exFAT-u) uz svaki fajl pravi skriveni „blizanac“ sa prefiksom `._`, u koji čuva dodatne atribute. To radi **i unutar `.git` foldera.** Git vidi `._pack-….idx`, misli da je to indeks, pokuša da ga pročita i pukne.

Rešenje: pre i posle svake operacije obrisati te fajlove.

```bash
cisti() { find "$1" -name '._*' -delete 2>/dev/null; }
```

Za radne kopije (ne mirror) na exFAT disku postoji i ugrađena komanda: `dot_clean -m .` u folderu projekta.

**Pouka:** ako držiš Git repoe na exFAT disku i koristiš Mac, `._` fajlovi će ti pre ili kasnije pokvariti repo. Ne znaš da postoje dok ne pukne.

### Iznenađenje 2: bash iz 2007. godine

Dodao sam opciju „sa forkovima ili bez“, koja se svodi na prazan ili neprazan niz argumenata:

```bash
IZVOR=(); [ "$FORKOVI" = 1 ] || IZVOR=(--source)
gh repo list ... "${IZVOR[@]}"
```

Na Linuxu radi. Na Mac-u:

```
IZVOR[@]: unbound variable
```

macOS i danas ima **bash 3.2** kao `/bin/bash`, zbog licence. U toj verziji prazan niz pod `set -u` važi kao nedefinisana promenljiva. Rešenje je ružno, ali radi svuda:

```bash
gh repo list ... ${IZVOR[@]+"${IZVOR[@]}"}
```

### Iznenađenje 3: nema `timeout`

Hteo sam da ograničim koliko dugo jedan `git fetch` sme da čeka. Na Linuxu: `timeout 30 git fetch`. Na Mac-u: `command not found`. `timeout` je deo GNU coreutils, a macOS ga nema.

Za Git postoji zaobilaznica koja radi svuda: ograniči samo SSH vezu.

```bash
GIT_SSH_COMMAND="ssh -o ConnectTimeout=10" git fetch
```

### Rezultat

```
gotovo, gresaka: 0
```

**53 repoa, 3,2 GB.** Provera oporavka (`fsck` + probni klon + poređenje sa GitHubom za svaki repo) traje oko 4 minuta i završava se rečenicom koju jedinu treba gledati:

```
provera gotova, problema: 0
```

Sledećeg jutra, dok sam pravio slike za ovaj članak, provera je pokazala **problema: 2**. Dva mirror-a su bila zastarela: jedan repo koji se menja svaki dan i jedan u koji sam commitovao posle poslednjeg mirror-a. Ništa nije bilo pokvareno, ali bez provere ne bih znao da backup kasni. Jedno osvežavanje i opet je bilo `problema: 0`.

![Provera otkriva dva zastarela mirror-a; posle osvežavanja problema: 0](../assets/github-series/sr/32-provera-zastareo.png)

Zato provera poredi sa GitHubom, a ne samo „da li se repo otvara“. Backup koji je ispravan, ali star nedelju dana, i dalje može da te košta nedelju dana rada.

---

## Korak 3: stari USB i 25.000 malih fajlova

Četvrta kopija: stari USB fleš od 15 GB, formatiran kao **NTFS**. Mac na njega piše preko drajvera treće strane. Mislio sam: ovo je isti posao kao SSD, samo sporiji.

### Mirror: bolje nego očekivano

```
CILJ=/Volumes/usb/github ~/bin/git-mirror.sh
…
gotovo, gresaka: 0          (12 min 53 s)
```

Zanimljivo: isti mirror na NTFS-u zauzima **1,6 GB**, a na exFAT-u 3,2 GB. exFAT na većim diskovima ima velike blokove, pa svaki mali fajl troši više mesta nego što mu treba. NTFS je tu štedljiviji.

### Radne kopije: katastrofa

Mirror (bare repo) nema „normalne“ fajlove. To je baza koju Git ume da pročita, ali ti ne možeš da otvoriš `README.md` duplim klikom. Hteo sam još jedan folder sa **običnim radnim kopijama**, da backup može da otvori i neko ko ne zna Git.

Posle **sat vremena:** 16 od 53 repoa. Skripta je stajala na jednom repou koji ima **25.503 sitna fajla**, a sam je zauzimao samo 30 MB. Disk je bio toliko zauzet da je i obično `ls` tog foldera čekalo pola minuta.

Ovo nije problem Gita ni skripte. **USB fleš + NTFS drajver + desetine hiljada malih fajlova = nekoliko fajlova u sekundi.** Ni `rsync` ne bi pomogao, jer bi upisivao iste fajlove.

### Rešenje: jedan zip po repou

Git ume da iz mirror-a napravi zip trenutnog stanja, isto ono što dobiješ na GitHubu kad klikneš **Code → Download ZIP**:

```bash
git -C repo.git archive --format=zip --prefix=repo/ -o repo.zip HEAD
```

Za svih 53 repoa: **53 fajla, 1,8 GB, 7 minuta.** Umesto stotina hiljada malih fajlova, disk piše 53 velika, a to ume brzo.

Zip čuva samo trenutno stanje glavne grane, bez istorije. To je u redu, jer je cela istorija u mirror-u odmah pored.

![Isti USB: radne kopije 16/53 posle sat vremena, zip-ovi 53/53 za 7 minuta](../assets/github-series/sr/33-zip-vs-radne-kopije.png)

**Pouka:** brzina diska nije jedan broj. Disk koji kopira jedan film od 2 GB za minut može satima da kopira 2 GB sitnih fajlova. Kad backup ide na spor medij, **pakuj.**

### Sve na jedan dupli klik

Za USB sam napravio `.command` fajl na Desktopu. Dupli klik u Finderu i on redom:

1. pita da li prvo da osveži SSD sa GitHuba;
2. `rsync`-om prebaci mirror-e sa SSD-a na USB (nekoliko velikih pack fajlova po repou, pa ide brzo);
3. pusti proveru oporavka na USB-u;
4. napravi nove zip-ove.

Dve odluke u toj skripti su namerne:

- `rsync --delete` radi **samo unutar jednog repoa**, da se ne gomilaju stari pack fajlovi. Repo koji nestane sa SSD-a **ostaje** na USB-u. Backup ne sme da briše samo zato što je izvor nešto izgubio.
- Sa izvora (SSD) skripta ne briše ništa, nikad.

---

## Šta sam naučio

1. **„Push je prošao“ nije provera.** Proveri da li se spisak grana i tagova slaže na oba kraja.
2. **„Last used: Never“** na tokenu znači da si nalepio pogrešnu vrednost.
3. **Token ističe.** Stavi podsetnik pre roka, ne posle.
4. **exFAT + Mac = `._` fajlovi** i u `.git` folderu. Čisti ih pre i posle.
5. **macOS nije Linux:** bash 3.2, nema `timeout`. Testiraj skripte tamo gde će raditi.
6. **Sitni fajlovi ubijaju spore diskove.** Na USB šalji mirror-e i zip-ove, ne radne kopije.
7. **Jedna komanda za proveru, jedna rečenica za čitanje.** Ako moraš da čitaš ceo izlaz da bi znao da li je sve u redu, nećeš ga čitati.

## Kontrolna lista: pre nego što poveruješ da backup radi

- ☐ Backup se pokreće sam (launchd, cron ili Action), ne zavisi od pamćenja.
- ☐ Postoji bar jedna kopija **van** GitHuba i bar jedna **van kuće**.
- ☐ Posle backup-a se poredi stanje na oba kraja (grane, tagovi ili poslednji commit).
- ☐ Bar jednom si **stvarno vratio** projekat iz backup-a i pokrenuo ga.
- ☐ Znaš kad ističu tokeni i imaš podsetnik.
- ☐ Na exFAT/NTFS disku skripta čisti `._` fajlove.
- ☐ Jedna komanda kaže „problema: 0“ ili ne.

## Zaključak

Za jedno popodne prešao sam sa jedne kopije na četiri. Ni jedan korak nije bio težak, ali **svaki je imao zamku koju nijedno uputstvo nije pominjalo**: pogrešno nalepljen token, skriveni macOS fajlovi, bash iz 2007. godine, USB koji se guši na sitnim fajlovima.

Zato je poruka cele serije ista kao na početku: **backup koji nisi probao da vratiš nije backup.** Ja sam svoj probao 53 puta, na dva diska. Sada znam da radi.

Koliko kopija tvog koda postoji? Proveri večeras.

## O autoru

**Srđan Ljuština**, sistem inženjer, programer i tehnički pisac. Pravi mobilne i desktop aplikacije pod imenom srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4) (navike za 66 dana), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4) (GPS koordinate) i [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4) (prognoza za 5 dana).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-4) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

{% endraw %}

---

**Navigacija kroz seriju:** deo 4 od 4 | Prethodni: [← Automatski backup i provera oporavka](github_serija_3_automatski_backup.md)

**Svi delovi serije:**
- [Deo 1: GitHub osnove za programera koji radi sam](github_serija_1_osnove.md)
- [Deo 2: GitHub kao backup i alat za oporavak](github_serija_2_backup_oporavak.md)
- [Deo 3: Automatski backup GitHub repoa i automatska provera oporavka](github_serija_3_automatski_backup.md)
- **Deo 4: Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo.** (ovaj članak)
