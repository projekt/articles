---
title: "GitHub osnove za programera koji radi sam (deo 1 od 4)"
description: "Minimum koji programeru koji radi sam treba za svakodnevni rad sa Git-om i GitHub-om: pet pojmova, četiri komande, dobar .gitignore i zaštićen nalog."
keywords: "Git, GitHub, gitignore, osnove Git-a, kontrola verzija, SSH ključ, 2FA, srpski"
author: "Srđan Ljuština"
date: "2026-12-24"
lang: "sr-Latn"
translation_key: "github_series_1_basics"
article_series: "GitHub za solo programere"
article_number: 1
reading_time: "6 minuta"
canonical_url: "https://projekt.github.io/articles/sr/github_serija_1_osnove/"
---

🌐 [English](../github_series_1_basics.md) \| **Srpski**

# GitHub za solo programere – deo 1: GitHub osnove za programera koji radi sam

**⏱️ Čitanje: 6 minuta**

## Uvod

Kad radiš sam, lako je pomisliti da ti Git i GitHub ne trebaju, jer „to je za timove“. Ja sam godinama radio sa folderima tipa `projekat_final`, `projekat_final2` i `projekat_stvarno_final`. U jednom momentu je postalo iscrpljujuće i nisam mogao da se snađem. Ima previše projekata koji počinju kao ideje i razvijaju se do produkcione, komercijalne verzije, a još je više onih koji ne završe tako. Disk počinje da se puni, nešto obrišem, pa mi kasnije zatreba. Sve to postaje zamorno, a backupi su sve veći. Da ne pominjem zamenu računara ili nešto slično.

U ovom članku je minimum koji programeru koji radi sam treba da bi Git i GitHub koristio svaki dan, bez komplikacija. U sledećem delu pokazujem kako GitHub postaje backup i alat za oporavak.

## Git i GitHub nisu isto

- **Git** je program na tvom računaru. Pamti istoriju svake promene u projektu i radi i bez interneta.
- **GitHub** je servis na internetu koji čuva kopiju tvog Git repozitorijuma. Uz to nudi web pregled, Issues, Releases, GitHub Pages i Actions.

Git možeš da koristiš bez GitHub-a, ali GitHub bez Git-a ne možeš. Za programera koji radi sam, GitHub je prvenstveno **kopija tvog rada van tvog računara**.

## Pet pojmova koji su dovoljni za početak

| Pojam | Šta znači |
|---|---|
| **Repozitorijum (repo)** | Folder projekta čiju istoriju Git prati |
| **Commit** | Snimak stanja projekta sa porukom šta je promenjeno |
| **Push** | Slanje tvojih commit-a na GitHub |
| **Pull** | Preuzimanje promena sa GitHub-a, npr. sa drugog računara |
| **Grana (branch)** | Odvojena linija rada; `main` je glavna |

## Prvi repo za 5 minuta

```bash
cd ~/projekti/moja-aplikacija
git init
git add .
git commit -m "Prva verzija"
```

![Prvi repo: git init, git add i git commit](../assets/github-series/sr/01-prvi-repo.png)

Na GitHub-u napravi prazan repo (bez README-a), pa poveži lokalni projekat sa njim:

```bash
git remote add origin git@github.com:korisnik/moja-aplikacija.git
git branch -M main
git push -u origin main
```

Od sada je dnevni rad uvek isti:

```bash
git status                 # šta je promenjeno
git add .                  # pripremi promene
git commit -m "Dodat ekran za podešavanja"
git push                   # pošalji na GitHub
```

`git status` pokazuje šta je promenjeno (crveno = još nije pripremljeno za commit):

![git status sa izmenjenim i novim fajlom](../assets/github-series/sr/02-git-status.png)

Posle `git add` i `git commit` promene su snimljene:

![git add i git commit](../assets/github-series/sr/03-commit.png)

**Savet:** commit-uj često i piši poruke koje ćeš razumeti za šest meseci. „Popravka“ ne znači ništa, a „Popravljen pad aplikacije kad nema interneta“ znači.

## Grane: probaj bez straha

Kad hoćeš nešto da probaš, a ne želiš da pokvariš ono što radi:

```bash
git switch -c nova-funkcija    # nova grana
# ... radiš, commit-uješ ...
git switch main
git merge nova-funkcija        # ako je dobro
git branch -d nova-funkcija    # obriši granu
```

![Rad sa granom i istorija posle spajanja](../assets/github-series/sr/04-grane.png)

Ako ideja ne valja, samo se vratiš na `main` i obrišeš granu. Ništa nije pokvareno.

## .gitignore: šta NIKAD ne ide u repo

Ovo je najvažniji deo članka. U repo ne idu:

- **lozinke, API ključevi, tokeni**: `.env`, `secrets.json`, `config.php` sa lozinkom za bazu;
- **ključevi za potpisivanje aplikacija**: `key.properties`, `*.jks`, `*.keystore`, `*.p12`;
- **build fajlovi**: `build/`, `.dart_tool/`, `node_modules/`, `vendor/`;
- **sistemski otpad**: `.DS_Store`, `._*` (macOS), `Thumbs.db`;
- **podešavanja editora**: `.idea/`, `.vscode/` (osim ako ih namerno deliš).

Primer `.gitignore` fajla:

```gitignore
# tajne
.env
secrets.json
key.properties
*.jks
*.keystore

# build
build/
.dart_tool/
node_modules/

# sistem
.DS_Store
._*
```

Bez `.gitignore`-a Git nudi da u repo uđu i tajne i build fajlovi:

![git status bez .gitignore: secrets.json, build/ i .DS_Store](../assets/github-series/sr/05-bez-gitignore.png)

Sa `.gitignore`-om ih više ne vidi, a `git check-ignore -v` pokazuje koje pravilo ih isključuje:

![git status i git check-ignore posle .gitignore](../assets/github-series/sr/06-sa-gitignore.png)

**Pravilo:** ako je tajna jednom ušla u commit i otišla na GitHub, smatraj je **kompromitovanom**. Promeni lozinku ili ključ. Brisanje fajla u novom commit-u nije dovoljno, jer je tajna i dalje u istoriji.

Ako imaš fajl sa lozinkama, tajnom konfiguracijom, tokenima i sličnim, ubaci ga u `.gitignore` i čuvaj ga u direktorijumu koji nije javan.

## Javni ili privatni repo

- **Javni:** kod koji želiš da pokažeš, npr. primeri iz članaka ili open source alati. Dobar je i za portfolio.

- **Privatni:** sve ostalo: aplikacije koje prodaješ, nacrti, poslovni kod, beleške.

Ja imam par: javni repo sa objavljenim člancima i privatni sa nacrtima i šablonima.
Na primer, moj javni repo je: https://github.com/projekt/articles

![Javni repo articles na GitHub-u](../assets/github-series/08-javni-repo.png)

Taj repo je ujedno i sajt: https://projekt.github.io/articles/

![Isti repo kao sajt na GitHub Pages](../assets/github-series/09-sajt-github-pages.png)

Primer privatnog repoa (ime sam na slici zamaglio). Označen je kao **Private** i vidim ga samo ja (drugima GitHub za njega vraća 404). I ime privatnog repoa je informacija, pa nema potrebe da se javno prikazuje.

![Privatni repo (oznaka Private, ime zamagljeno)](../assets/github-series/10-privatni-repo.png)

## Zaštiti nalog

Tvoj GitHub nalog sada čuva sav tvoj rad, pa ga zaštiti kao bankovni račun:

1. **Dvofaktorska autentifikacija (2FA):** aplikacija za kodove ili sigurnosni ključ.
2. **Recovery kodovi:** odštampaj ih ili sačuvaj van računara. Bez njih, ako izgubiš telefon, možeš zauvek da izgubiš nalog.
3. **SSH ključ** umesto lozinke za push:
   ```bash
   ssh-keygen -t ed25519 -C "moj-laptop"
   ```
   Na pitanje za fajl samo pritisni Enter, a za **passphrase** upiši lozinku za ključ (ne ostavljaj prazno: ako neko dođe do fajla, bez nje ne može da ga koristi).

   ![ssh-keygen pravi novi SSH ključ](../assets/github-series/sr/07-ssh-keygen.png)

   Javni ključ (`.pub`) dodaj na GitHub → Settings → SSH and GPG keys.

## Najčešće greške početnika

- **Commit-ovanje tajni:** vidi gore.
- **Ogromni fajlovi u repou:** GitHub odbija fajlove veće od 100 MB. Video, APK i baze podataka ne idu u repo.
- **Rad direktno na `main`-u kod rizičnih promena:** napravi granu.
- **Retki commit-i:** jedan commit nedeljno sa porukom „razne izmene“ ne pomaže nikome, pa ni tebi.
- **Repo na disku koji ne podržava Git kako treba:** svoje repoe držim na eksternom disku formatiranom kao exFAT. macOS na takvom disku uz svaki fajl pravi skriveni `._` fajl, i to i unutar `.git` foldera, pa Git počne da prijavljuje greške u fajlovima koji nisu oštećeni. Pre `git add` u takvom folderu pokrećem `dot_clean -m .`, a `._*` stoji i u `.gitignore`-u. Više o tome u četvrtom delu.

## Zaključak

Za svakodnevni rad dovoljno je pet pojmova, četiri komande i dobar `.gitignore`. Dobiješ istoriju svake promene i kopiju rada van računara.

U **sledećem delu** pokazujem kako GitHub koristim kao **backup i alat za oporavak**: kako da vratiš obrisan fajl, kako da „izgubljen“ commit nađeš za minut, i zašto sam GitHub nije dovoljan backup.

## O autoru

**Srđan Ljuština**, sistem inženjer, programer i tehnički pisac. Pravi mobilne i desktop aplikacije pod imenom srdapp: [MakeHabit](https://makehabit.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-1) (navike za 66 dana), [Where Am I](https://whereami.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-1) (GPS koordinate) i [Weather Conditions](https://weather.srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-1) (prognoza za 5 dana).

🌐 [srdapp.rs](https://srdapp.rs/?utm_source=github-pages&utm_medium=article&utm_campaign=github-serija-1) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

---

**Navigacija kroz seriju:** deo 1 od 4 | Sledeći: [GitHub kao backup i alat za oporavak →](github_serija_2_backup_oporavak.md)

**Svi delovi serije:**
- **Deo 1: GitHub osnove za programera koji radi sam** (ovaj članak)
- [Deo 2: GitHub kao backup i alat za oporavak](github_serija_2_backup_oporavak.md)
- [Deo 3: Automatski backup GitHub repoa i automatska provera oporavka](github_serija_3_automatski_backup.md)
- [Deo 4: Za jedno popodne sam napravio backup 53 repoa. Evo svega što je puklo.](github_serija_4_53_repoa.md)
