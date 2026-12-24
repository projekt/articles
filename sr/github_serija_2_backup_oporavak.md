---
title: "GitHub kao backup i alat za oporavak (deo 2 od 4)"
description: "Recepti za oporavak koje stvarno koristim: vraćanje obrisanih fajlova, „izgubljeni“ commit-i preko reflog-a, tagovi za verzije i zašto sam GitHub nije backup (pravilo 3-2-1)."
keywords: "GitHub backup, git restore, git reflog, git revert, pravilo 3-2-1, git mirror, git bundle"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "sr-Latn"
translation_key: "github_series_2_backup_recovery"
article_series: "GitHub za solo programere"
article_number: 2
reading_time: "9 minuta"
canonical_url: "https://projekt.github.io/articles/sr/github_serija_2_backup_oporavak/"
---

🌐 [English](../github_series_2_backup_recovery.md) \| **Srpski**

# GitHub za solo programere – deo 2: GitHub kao backup i alat za oporavak

**⏱️ Čitanje: 9 minuta**

## Uvod

Nedavno sam uporedio sve projekte na svojim diskovima sa onim što je na GitHub-u, siguran da je sve tamo. Nije bilo. Jedan projekat za posao imao je 12 commit-a i nikad nije imao vezu sa GitHub-om. Rana verzija aplikacije [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2) imala je 6 commit-a koji nikad nisu otišli na GitHub. Jedan kvar diska i tih nekoliko nedelja rada bi nestalo bez traga, a ja ne bih ni znao šta sam izgubio. Tada sam shvatio da „imam GitHub“ i „moj rad je na GitHub-u“ nisu ista rečenica.

Većina programera GitHub vidi kao mesto gde se „kači kod“. Ja ga koristim kao **vremeplov** i **sef**: svaka verzija svakog fajla, na sigurnom mestu van mog računara, dostupna za par sekundi. U ovom članku su recepti koje stvarno koristim, ali i **granice**: kada GitHub *nije* backup i šta onda.

*Ako ti Git i GitHub nisu poznati, pročitaj prvo [GitHub osnove za programera koji radi sam](github_serija_1_osnove.md).*

## Zašto GitHub radi kao backup

1. **Istorija:** svaki commit je snimak celog projekta. Ne čuvaš samo poslednju verziju, nego sve.
2. **Lokacija:** kopija je van tvoje kuće. Požar, krađa ili kvar diska je ne dotiču.
3. **Brz oporavak:** novi računar je spreman za rad za par minuta:
   ```bash
   git clone git@github.com:korisnik/moja-aplikacija.git
   ```
4. **Više računara:** isti projekat na laptopu i desktopu, sinhronizovan sa `push` i `pull`.

Moje pravilo je kratko: **GitHub je izvor istine.** Posao nije završen dok nije commit-ovan i push-ovan. To važi i za ono što nije kod: tekstovi za Google Play i App Store, opisi verzija i prevodi čuvaju se u repou aplikacije, a ne u nekom dokumentu na desktopu.

## Probaj sam: jedan fajl, ceo život

Pre recepata, hajde da sve to vidimo na najmanjem mogućem primeru. Jedan fajl, `sentence.txt`, sa jednom rečenicom. Menjaćemo je, vraćati stare verzije, obrisati fajl i vratiti ga nazad.

Repo je javan, pa možeš da ga otvoriš i ponoviš sve korake: [github.com/projekt/git-recovery-demo](https://github.com/projekt/git-recovery-demo).

### Korak 1: prva rečenica

Napravimo projekat, fajl sa rečenicom i prvi commit:

![git init, prva rečenica u sentence.txt i prvi commit](../assets/github-series/13-pocetak.png)

### Korak 2: menjamo rečenicu

Rečenicu menjamo još dva puta, svaki put sa commit-om. `git log` pokazuje sve tri verzije, a `git diff` tačno šta se promenilo između poslednje dve:

![Tri verzije rečenice u git log i razlika u git diff](../assets/github-series/14-verzije.png)

### Korak 3: pogled u prošlost

Hoćeš da vidiš prvu rečenicu, a da ništa ne menjaš? `git show` je prikaže direktno iz istorije:

![git show HEAD~2:sentence.txt prikazuje prvu rečenicu](../assets/github-series/15-pogled-u-proslost.png)

### Korak 4: vraćanje stare verzije

`git restore --source` vraća fajl kakav je bio u bilo kom commit-u. Ako se predomisliš, `git restore` bez `--source` vraća poslednju verziju:

![git restore vraća prvu rečenicu, pa nazad na poslednju](../assets/github-series/16-restore.png)

Ako je ceo commit bio greška, `git revert` pravi **novi** commit koji ga poništava. Ništa se ne briše iz istorije, i treća verzija je i dalje tu:

![git revert poništava treću verziju novim commit-om](../assets/github-series/17-revert.png)

### Korak 5: tag i GitHub

Verziju koja nam se sviđa označimo tagom i pošaljemo sve na GitHub:

![git tag v1.0 i git push sa tagovima](../assets/github-series/18-tag-push.png)

Na GitHub-u se vidi cela istorija, svaki commit sa svojom porukom:

![Istorija commit-ova na GitHub-u](../assets/github-series/23-github-istorija.png)

Klik na commit pokazuje tačno šta je promenjeno, crveno staro, zeleno novo:

![Izmena rečenice u commit-u na GitHub-u](../assets/github-series/24-github-izmena.png)

### Korak 6: brišemo fajl

Sada ono čega se svi plašimo: brišemo fajl, commit, push. Fajla više nema ni na računaru ni na GitHub-u. Ali `git log -- sentence.txt` pokazuje da istorija fajla i dalje postoji:

![git rm, fajl je nestao, ali istorija ostaje](../assets/github-series/19-brisanje.png)

GitHub čuva i sam commit brisanja, zajedno sa sadržajem koji je obrisan:

![Commit brisanja na GitHub-u sa obrisanom rečenicom](../assets/github-series/25-github-brisanje.png)

### Korak 7: vraćamo obrisani fajl

Fajl vraćamo iz commit-a **pre** brisanja (`HEAD~1`) i šaljemo na GitHub. Brisanje i vraćanje ostaju zapisani u istoriji:

![git restore vraća obrisani fajl, commit i push](../assets/github-series/20-vracanje.png)

### Bonus: „katastrofa“

Najgore što možeš da uradiš lokalno je `git reset --hard`, jer naizgled briše commit-ove. U primeru je nestalo poslednja tri. Ali `git reflog` pamti gde je sve bilo, i jedna komanda ih vraća:

![git reset --hard briše tri commit-a, git reflog ih vraća](../assets/github-series/21-reflog.png)

### Bonus: GitHub kao backup

Na kraju, dokaz da je GitHub stvarno backup: novi `git clone` na drugom mestu i fajl je tu, u poslednjoj verziji:

![git clone sa GitHub-a vraća ceo projekat](../assets/github-series/22-clone.png)

Sedam koraka, jedan fajl, tri verzije, jedno brisanje i jedna „katastrofa“. Ništa nije izgubljeno.

## Recepti za oporavak

### 1. Obrisao sam fajl, a još nisam commit-ovao

```bash
git restore putanja/do/fajla.dart
```

### 2. Fajl je obrisan u nekom ranijem commit-u

Prvo nađi commit u kojem je obrisan:

```bash
git log --diff-filter=D --oneline -- putanja/do/fajla.dart
```

Pa ga vrati iz commit-a **pre** toga (oznaka `^`):

```bash
git restore --source=<commit>^ -- putanja/do/fajla.dart
```

### 3. Hoću verziju fajla od prošle nedelje

```bash
git log --oneline -- lib/main.dart          # nađi commit
git restore --source=<commit> -- lib/main.dart
```

Ako hoćeš samo da *pogledaš* staru verziju, bez menjanja:

```bash
git show <commit>:lib/main.dart
```

### 4. Poslednji commit je pokvario aplikaciju

Najbezbedniji način je `revert`. On pravi **novi** commit koji poništava stari, a istorija ostaje netaknuta:

```bash
git revert <commit>
git push
```

### 5. „Izgubio“ sam commit (reset, rebase, obrisana grana)

Ovo je recept koji spašava živote. Git pamti gde je `HEAD` bio u poslednjih 90 dana (podrazumevano):

```bash
git reflog
```

Izlaz izgleda ovako:

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
9f8e7d6 HEAD@{1}: commit: Dodat ekran za statistiku   ← ovo hoćeš nazad
```

Vrati ga u novu granu:

```bash
git branch spaseno 9f8e7d6
```

**Važno:** `reflog` postoji **samo lokalno**, ne na GitHub-u. Ako obrišeš ceo folder projekta, reflog nestaje s njim.

### 6. Pre rizične operacije: napravi backup granu

Pre `rebase`-a, velikog čišćenja ili eksperimenta sa istorijom:

```bash
git branch backup-pre-2026-12-04
git push origin backup-pre-2026-12-04     # opciono, da bude i na GitHub-u
```

Košta jednu sekundu. Meni je to spasilo stari rad: posle jednog `rebase`-a moj lokalni `main` je imao duplirane commit-e i više se nije slagao sa GitHub-om. Pre nego što sam ga poravnao sa GitHub-om, sačuvao sam ga u grani `backup-main-pre-2026-12-04`. Grana i danas postoji, za svaki slučaj, a `main` je čist.

### 7. Označi verzije koje si objavio

Za svaku verziju koju pustiš korisnicima napravi tag:

```bash
git tag -a v1.0.2 -m "MakeHabit 1.0.2 – Google Play"
git push origin v1.0.2
```

Kad korisnik prijavi grešku u verziji 1.0.2, tačno znaš koji kod je u toj verziji:

```bash
git switch --detach v1.0.2
```

## Šta NE ide na GitHub, ni kao backup

| Šta | Zašto | Gde onda |
|---|---|---|
| Lozinke, API ključevi, tokeni | Jednom u istoriji = kompromitovano | Menadžer lozinki, fajl van repoa |
| Ključ za potpisivanje aplikacije (`.jks`, `.p12`) | Ko ga ima, može da potpiše „tvoju“ aplikaciju | Šifrovan backup + menadžer lozinki |
| Veliki binarni fajlovi (>100 MB) | GitHub ih odbija | **GitHub Releases** (APK/AAB/ZIP do 2 GB po fajlu) ili Git LFS |
| Baze sa ličnim podacima korisnika | Zakon o zaštiti podataka | Šifrovan backup na odvojenom mestu |

Primer: gotove verzije aplikacije Where Am I za Linux, macOS i Windows nisu u repou, nego kao fajlovi uz svaki Release, zajedno sa sha256 kontrolnim zbirom:

![GitHub Releases za Where Am I sa fajlovima za Linux, macOS i Windows](../assets/github-series/11-releases-whereami.png)

**Ako je tajna ipak otišla na GitHub:**
1. **Odmah** promeni lozinku ili ključ. To je jedino što stvarno pomaže.
2. Tek onda očisti istoriju (`git filter-repo`) i uradi force push.
3. Uključi **secret scanning / push protection** u podešavanjima repoa, da te GitHub upozori sledeći put.

   Settings → Advanced Security → **Secret Protection** → **Push protection: On**. GitHub tada odbije push koji sadrži poznat tip ključa ili tokena:

   ![Secret Protection i Push protection uključeni u podešavanjima repoa](../assets/github-series/12-push-protection.png)

## „Backup“ fajlovi nisu backup

Na serverima se često vide fajlovi kao `index.php.backup`, `config.php.old`, `stranica.html.2020` ili `sajt.tar.gz` u web folderu. To nije backup, to je **rupa u bezbednosti**. Web server takve fajlove često vraća kao običan tekst, sa svim lozinkama koje su u njima.

Pravi backup koda je **istorija u Git-u**. Na serveru treba da bude samo ono što radi, ništa više.

I meni je lakše da, kad promenim fajl na serveru, njegov backup čuvam kao `*.old` ili `*.backup`, ali to je no-no. Ironično, napravio sam i aplikaciju za menjanje navika ([MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-series-2)), a ovu još nisam promenio.

## Gde GitHub NIJE backup

GitHub je odličan, ali **nije jedina kopija**:

- **Izgubljen nalog:** izgubiš 2FA telefon bez recovery kodova i ostaješ bez naloga i bez svih repoa.
- **Obrisan repo:** greškom ili zbog napada. Repo se može vratiti samo kratko (oko 90 dana), i to ne uvek.
- **Force push** preko `main`-a briše istoriju na GitHub-u.
- **Issues, Pull Requests, Wiki i podešavanja** nisu deo `git clone`-a.

### Pravilo 3-2-1

- **3** kopije podataka,
- na **2** različita medija,
- **1** van kuće.

Za kod to izgleda ovako:

1. Radna kopija na računaru.
2. GitHub (van kuće).
3. **Mirror** na eksternom disku:

```bash
git clone --mirror git@github.com:korisnik/moja-aplikacija.git
# kasnije, osvežavanje:
cd moja-aplikacija.git && git remote update --prune
```

Ili jedan fajl koji sadrži ceo repo, sa svim granama i tagovima:

```bash
git bundle create moja-aplikacija-2026-12-23.bundle --all
# oporavak:
git clone moja-aplikacija-2026-12-23.bundle moja-aplikacija
```

### Svi repoi odjednom

Sa GitHub CLI (`gh`) napraviš mirror svih svojih repoa:

```bash
gh repo list korisnik --limit 200 --json nameWithOwner -q '.[].nameWithOwner' |
while read r; do
  d="$(basename "$r").git"
  if [ -d "$d" ]; then git -C "$d" remote update --prune
  else git clone --mirror "git@github.com:$r.git" "$d"; fi
done
```

Pokreni ga jednom nedeljno, npr. preko `cron`-a ili podsetnika, i eksterni disk uvek ima svežu kopiju.

### Ne zaboravi

- **Recovery kodove** za GitHub odštampaj ili čuvaj offline.
- **Proveri oporavak:** backup koji nikad nisi probao da vratiš nije backup. Jednom mesečno kloniraj jedan repo iz mirror-a ili bundle-a u privremeni folder i pokreni build.

## Moj sistem ukratko

Kako to izgleda kod mene:

| Šta | Gde |
|---|---|
| Kod aplikacija | GitHub (privatni repoi) + mirror na eksternom disku |
| Objavljene verzije | Tag-ovi + GitHub Releases |
| Članci | Javni repo (GitHub Pages) + privatni repo za nacrte |
| Tajne i ključevi | Van repoa: menadžer lozinki, šifrovan backup |
| GitHub nalog | 2FA + odštampani recovery kodovi |

## Zaključak

GitHub ti daje istoriju svake promene i kopiju van kuće, što je dovoljno za 95% situacija. Za preostalih 5% napravi **drugu kopiju na svom disku** i čuvaj **recovery kodove**. Pet minuta podešavanja danas može da ti spase mesece rada.

## O autoru

**Srđan Ljuština**, sistem inženjer, programer i tehnički pisac. Pravi mobilne i desktop aplikacije pod imenom srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-2) (navike za 66 dana), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-2) (GPS koordinate) i [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-2) (prognoza za 5 dana).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-2) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

---

**Navigacija kroz seriju:** deo 2 od 4 | Prethodni: [← GitHub osnove](github_serija_1_osnove.md) | Sledeći: [Automatski backup i provera oporavka →](github_serija_3_automatski_backup.md)

**Svi delovi serije:**
- [Deo 1: GitHub osnove za programera koji radi sam](github_serija_1_osnove.md)
- **Deo 2: GitHub kao backup i alat za oporavak** (ovaj članak)
- [Deo 3: Automatski backup GitHub repoa i automatska provera oporavka](github_serija_3_automatski_backup.md)
- [Deo 4: Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo.](github_serija_4_53_repoa.md)
