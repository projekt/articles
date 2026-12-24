---
title: "Git i GitHub | Kompletan vodič kroz kontrolu verzija"
description: "Vodič kroz Git i GitHub: osnove kontrole verzija, tokovi rada, strategije grananja, saradnja kroz pull request-ove i dobre prakse za programere."
keywords: "Git, GitHub, kontrola verzija, git komande, grananje, spajanje, pull request, saradnja, repozitorijum, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "git_github_complete_guide"
reading_time: "25 minuta"
canonical_url: "https://projekt.github.io/articles/sr/git_github_vodic/"
---

🌐 [English](../git_github_complete_guide.md) \| **Srpski**

# Git i GitHub: kompletan vodič kroz savremenu kontrolu verzija

**⏱️ Detaljno čitanje: 25 minuta**

Sveobuhvatan vodič sa dijagramima, primerima iz prakse i dobrim praksama

---

**O ovom članku**

Ovaj članak je moj put učenja i savladavanja Git-a i GitHub-a, osnovnih alata savremenog razvoja softvera. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju kontrolu verzija i zajednički razvoj.

---

## Sadržaj

1. [Ukratko](#ukratko)
   - [Pregled](#pregled)
   - [Glavne poruke](#glavne-poruke)
   - [Šta ćeš naučiti](#sta-ces-nauciti)
   - [Kome je namenjen](#kome-je-namenjen)
2. [Uvod](#uvod)
3. [Šta je kontrola verzija](#kontrola-verzija)
   - [Zašto je kontrola verzija važna](#zasto-je-vazna)
   - [Poređenje iz života](#poredjenje-iz-zivota)
4. [Osnove Git-a](#osnove-gita)
   - [Šta je Git?](#sta-je-git)
   - [Osnovni pojmovi Git-a](#osnovni-pojmovi)
   - [Tri stanja](#tri-stanja)
5. [Osnovne Git komande](#osnovne-komande)
   - [Pravljenje repozitorijuma](#pravljenje-repozitorijuma)
   - [Komande za osnovni tok rada](#osnovni-tok-rada)
   - [Grane i spajanje](#grane-i-spajanje)
   - [Rad sa udaljenim repoom](#udaljeni-repo)
6. [GitHub: Git u oblaku](#github-git-u-oblaku)
   - [Šta je GitHub?](#sta-je-github)
   - [GitHub i Git](#github-i-git)
   - [Glavne mogućnosti GitHub-a](#mogucnosti-githuba)
7. [Strategije grananja](#strategije-grananja)
   - [Feature branch tok rada](#feature-branch)
   - [Git Flow](#git-flow)
   - [GitHub Flow](#github-flow)
8. [Tokovi saradnje](#tokovi-saradnje)
   - [Pull request-ovi](#pull-requestovi)
   - [Pregled koda (code review)](#pregled-koda)
   - [Rešavanje konflikata pri spajanju](#konflikti)
9. [Dijagrami](#dijagrami)
   - [Dijagram 1: Git tok rada](#dijagram-1)
   - [Dijagram 2: model grananja](#dijagram-2)
   - [Dijagram 3: tok pull request-a](#dijagram-3)
10. [Dobre prakse](#dobre-prakse)
    - [Commit poruke](#commit-poruke)
    - [Imenovanje grana](#imenovanje-grana)
    - [Organizacija repozitorijuma](#organizacija-repozitorijuma)
11. [Česti scenariji i rešenja](#cesti-scenariji)
    - [Poništavanje izmena](#ponistavanje-izmena)
    - [Sklanjanje posla (stash)](#stash)
    - [Cherry-pick commit-a](#cherry-pick)
12. [Napredne teme](#napredne-teme)
    - [Rebase](#rebase)
    - [Git hook-ovi](#git-hookovi)
    - [Submoduli](#submoduli)
13. [Zaključak](#zakljucak)
14. [Dodatno čitanje](#dodatno-citanje)

---

## Ukratko {#ukratko}

### Pregled {#pregled}

Ovaj vodič obrađuje Git i GitHub, neophodne alate savremenog razvoja softvera. Git daje moćnu kontrolu verzija koja beleži svaku izmenu u kodu, a GitHub proširuje Git mogućnostima za saradnju, pa timski rad teče lako i efikasno.

### Glavne poruke {#glavne-poruke}

- **Osnove kontrole verzija:** Git beleži svaku izmenu, pa možeš da poništiš greške, porediš verzije i čuvaš kompletnu istoriju projekta

- **Distribuirana arhitektura:** svaki programer ima kompletnu kopiju repozitorijuma, pa može da radi bez mreže, a nema ni jedne tačke otkaza

- **Snaga grananja:** lake grane u Git-u omogućavaju paralelan razvoj, eksperimentisanje i uredan razvoj novih mogućnosti

- **Laka saradnja:** pull request-ovi, pregled koda i praćenje zadataka (issues) na GitHub-u olakšavaju timski rad i podižu kvalitet koda

- **Industrijski standard:** Git i GitHub koriste milioni programera i praktično svi savremeni softverski projekti

- **Dobre prakse su važne:** konvencije za commit-ove, grane i tokove rada daju profesionalan kod koji se lako održava

### Šta ćeš naučiti {#sta-ces-nauciti}

- **Osnove Git-a:** osnovne pojmove, komande i tokove rada
- **Upravljanje repozitorijumom:** pravljenje, kloniranje i održavanje repoa
- **Strategije grananja:** feature grane, Git Flow i GitHub Flow
- **Saradnju:** pull request-ove, pregled koda i timske tokove rada
- **Rešavanje problema:** konflikte, poništavanje izmena i napredne scenarije
- **Dobre prakse:** profesionalne konvencije i obrasce

### Kome je namenjen {#kome-je-namenjen}

- **Početnicima:** koji se prvi put sreću sa kontrolom verzija ili Git-om
- **Studentima:** koji uče osnove razvoja softvera
- **Profesionalnim programerima:** koji žele dublje znanje Git-a
- **Vođama timova:** koji uvode tokove rada i dobre prakse
- **Svima:** koji rade na softverskim projektima, sami ili u timu

---

## Uvod {#uvod}

Zamisli da radiš na dokumentu i slučajno obrišeš važan pasus. Ili da sa kolegama radiš na istom fajlu i izgubiš trag ko je šta menjao. A sad zamisli vremeplov koji beleži svaku izmenu, vraća te na bilo koju raniju verziju i bez muke spaja rad svih članova tima. Upravo to Git i GitHub daju razvoju softvera.

Git je iz korena promenio način rada programera: umesto haotičnog kopiranja fajlova i imena kao što je `final_version_v2_REALLY_FINAL.txt`, dobili smo uredan i moćan sistem koji beleži svaku izmenu, dozvoljava eksperimentisanje bez straha i olakšava saradnju.

---

## Šta je kontrola verzija {#kontrola-verzija}

### Zašto je kontrola verzija važna {#zasto-je-vazna}

Kontrola verzija rešava osnovne probleme razvoja softvera:

**Problem 1: praćenje izmena**
- ❌ Bez kontrole verzija: koji red je promenjen? Kada? Zašto?
- ✅ Sa kontrolom verzija: kompletna istorija svake izmene, sa razlogom

**Problem 2: saradnja**
- ❌ Bez kontrole verzija: pregažene tuđe izmene, prilozi u mejlovima, zbrka
- ✅ Sa kontrolom verzija: paralelan rad i automatsko spajanje

**Problem 3: backup i oporavak**
- ❌ Bez kontrole verzija: izgubljen rad, ručni backup, nema vraćanja
- ✅ Sa kontrolom verzija: svaka verzija sačuvana, lako vraćanje na bilo koju tačku

**Problem 4: eksperimentisanje**
- ❌ Bez kontrole verzija: strah da ćeš pokvariti kod koji radi
- ✅ Sa kontrolom verzija: napraviš granu, slobodno eksperimentišeš, pa odbaciš ili spojiš

### Poređenje iz života {#poredjenje-iz-zivota}

Git je kao napredan **sistem „čuvanja pozicije“ u video igrama**, samo za kod:

- **Čuvanja (commit-ovi):** kao što u igri čuvaš napredak, commit čuva stanje koda
- **Više mesta za čuvanje (grane):** probaš različite strategije, a glavni napredak ne gubiš
- **Učitavanje ranije pozicije (checkout):** vratiš se na bilo koje ranije stanje
- **Spajanje:** uspešne eksperimente spojiš u glavnu igru
- **Igra za više igrača (GitHub):** deliš sačuvane pozicije i sarađuješ sa drugim igračima

---

## Osnove Git-a {#osnove-gita}

### Šta je Git? {#sta-je-git}

Git je **distribuirani sistem za kontrolu verzija (DVCS)** koji je Linus Torvalds napravio 2005. Za razliku od starijih centralizovanih sistema, Git svakom programeru daje kompletnu kopiju repozitorijuma, sa celom istorijom.

```
╔═══════════════════════════════════════════════════════════╗
║            🎯 CENTRALIZOVANO I DISTRIBUIRANO 🎯          ║
╚═══════════════════════════════════════════════════════════╝

CENTRALIZOVANO (stari način)         DISTRIBUIRANO (Git)

     [Centralni server]               [GitHub/remote]
           │                               │
           │                        ┌──────┼──────┐
     ┌─────┼─────┐                  │      │      │
     │     │     │                  │      │      │
  [Dev A][Dev B][Dev C]         [Dev A][Dev B][Dev C]
                                (cela)  (cela)  (cela)
  ❌ Jedna tačka otkaza            ✅ Svaka kopija je kompletna
  ❌ Za rad treba mreža            ✅ Rad bez mreže
  ❌ Spore operacije               ✅ Brze lokalne operacije
```

### Osnovni pojmovi Git-a {#osnovni-pojmovi}

**1. Repozitorijum (repo)**
Repozitorijum je direktorijum sa fajlovima projekta i kompletnom istorijom svih izmena.

```bash
# Repozitorijum sadrži:
project/
├── .git/              # Interna baza Git-a (NE DIRAJ!)
├── src/               # Tvoji fajlovi
├── README.md
└── .gitignore
```

**2. Commit**
Commit je snimak projekta u određenom trenutku. Zamisli ga kao tačku čuvanja.

```
Svaki commit sadrži:
- Snimak svih fajlova
- Podatke o autoru
- Vreme
- Commit poruku (opis)
- Referencu na roditeljski commit
- Jedinstveni SHA-1 heš (ID)
```

**3. Grana (branch)**
Grana je nezavisna linija razvoja. Podrazumevana grana se obično zove `main` ili `master`.

```
        grana main
    A --- B --- C --- D
               \
                E --- F (feature grana)
```

**4. Remote**
Remote je verzija tvog repozitorijuma koja se nalazi negde drugde (na primer na GitHub-u).

### Tri stanja {#tri-stanja}

Fajlovi u Git-u mogu biti u tri glavna stanja:

```
╔══════════════════════════════════════════════════════════╗
║                🎯 TRI STANJA U GIT-u 🎯                 ║
╚══════════════════════════════════════════════════════════╝

1️⃣ RADNI DIREKTORIJUM         2️⃣ STAGING AREA           3️⃣ REPOZITORIJUM
   (izmenjeno)                   (pripremljeno)            (commit-ovano)

   📝 file.txt                   📋 Pripremljeno           💾 Sačuvano
   Ti menjaš                     Spremno za commit         Trajni zapis

   [Menjaš fajlove] ─git add─> [Pripremiš izmene] ─git commit─> [U istoriju]

                 <──git restore──              <──git checkout──
                    [Odbaci]                     [Vremeplov]
```

**1. Radni direktorijum (working directory):** tvoji fajlovi u kojima praviš izmene

**2. Staging area (index):** pregled sledećeg commit-a; ti biraš šta ulazi u njega

**3. Repozitorijum (commit-ovano):** trajni zapis u bazi Git-a

---

## Osnovne Git komande {#osnovne-komande}

### Pravljenje repozitorijuma {#pravljenje-repozitorijuma}

**Novi repozitorijum:**
```bash
# Napravi novi Git repozitorijum
git init

# Ovo pravi direktorijum .git sa svim Git metapodacima
```

**Kloniranje postojećeg repozitorijuma:**
```bash
# Kloniraj sa GitHub-a ili drugog remote-a
git clone https://github.com/username/repository.git

# Kloniraj u direktorijum sa drugim imenom
git clone https://github.com/username/repository.git my-project
```

**Provera stanja repozitorijuma:**
```bash
# Koji fajlovi su izmenjeni, pripremljeni ili se ne prate
git status

# Kraći ispis
git status -s
```

### Komande za osnovni tok rada {#osnovni-tok-rada}

**Osnovni Git tok rada:**

```
╔════════════════════════════════════════════════════════╗
║           🔄 OSNOVNI GIT TOK RADA 🔄                  ║
╚════════════════════════════════════════════════════════╝

1. Izmeni fajlove
   📝 Menjaj, pravi, briši fajlove

2. Pripremi izmene (stage)
   $ git add filename.txt        # Pripremi određeni fajl
   $ git add .                   # Pripremi sve izmene

3. Commit-uj pripremljene izmene
   $ git commit -m "Add new feature"

4. Pošalji na remote (GitHub)
   $ git push origin main
```

**Dodavanje fajlova u staging:**
```bash
# Pripremi određeni fajl
git add file.txt

# Pripremi sve fajlove u direktorijumu
git add .

# Pripremi sve izmenjene fajlove (ne i nove, nepraćene)
git add -u

# Interaktivno pripremanje, deo po deo
git add -p
```

**Commit izmena:**
```bash
# Commit sa porukom u komandi
git commit -m "Fix bug in user authentication"

# Commit sa detaljnom porukom u editoru
git commit

# Pripremi i commit-uj sve praćene fajlove jednom komandom
git commit -am "Quick fix for styling issue"
```

**Pregled istorije:**
```bash
# Istorija commit-ova
git log

# Kratak prikaz, jedan red po commit-u
git log --oneline

# Vizuelni dijagram grana
git log --graph --oneline --all

# Istorija određenog fajla
git log filename.txt

# Izmene u svakom commit-u
git log -p
```

**Pregled izmena:**
```bash
# Izmene koje nisu pripremljene
git diff

# Pripremljene izmene
git diff --staged

# Poređenje grana
git diff main feature-branch

# Izmene u određenom commit-u
git show commit-hash
```

### Grane i spajanje {#grane-i-spajanje}

**Upravljanje granama:**

```bash
# Spisak svih grana
git branch

# Napravi novu granu
git branch feature-login

# Pređi na granu
git checkout feature-login

# Napravi granu i pređi na nju jednom komandom
git checkout -b feature-login

# Savremeni način (Git 2.23+)
git switch feature-login
git switch -c feature-login

# Obriši granu
git branch -d feature-login

# Prisilno obriši granu koja nije spojena
git branch -D feature-login

# Preimenuj trenutnu granu
git branch -m new-name
```

**Spajanje (merge):**

```bash
# Spoji feature granu u trenutnu granu
git checkout main
git merge feature-login

# Spajanje sa commit porukom
git merge feature-login -m "Integrate login feature"

# Prekini spajanje ako ima konflikata
git merge --abort
```

**Vrste spajanja, vizuelno:**

```
╔═══════════════════════════════════════════════════════╗
║            🎯 VRSTE SPAJANJA 🎯                      ║
╚═══════════════════════════════════════════════════════╝

FAST-FORWARD MERGE (bez konflikata, linearna istorija)

    main:     A --- B --- C
                           \
    feature:                D --- E

    Posle spajanja:
    main:     A --- B --- C --- D --- E

────────────────────────────────────────────────────────

THREE-WAY MERGE (istorije su se razišle)

    main:     A --- B --- C --- F
                       \       /
    feature:            D --- E

    Posle spajanja:
    main:     A --- B --- C --- F --- M
                       \           /
    feature:            D --- E ---

    M = merge commit koji spaja obe grane
```

### Rad sa udaljenim repoom {#udaljeni-repo}

**Remote repozitorijumi:**

```bash
# Prikaži remote repozitorijume
git remote -v

# Dodaj remote
git remote add origin https://github.com/username/repo.git

# Promeni URL remote-a
git remote set-url origin https://github.com/username/new-repo.git

# Ukloni remote
git remote remove origin

# Preimenuj remote
git remote rename origin upstream
```

**Push i pull:**

```bash
# Pošalji na remote
git push origin main

# Pošalji i podesi praćenje (upstream)
git push -u origin main

# Pošalji sve grane
git push --all

# Prisilan push (OPASNO!)
git push --force

# Bezbedniji prisilan push
git push --force-with-lease

# Preuzmi izmene sa remote-a
git pull origin main

# Pull sa rebase umesto merge
git pull --rebase

# Preuzmi izmene bez spajanja
git fetch origin

# Prikaži udaljene grane
git branch -r
```

---

## GitHub: Git u oblaku {#github-git-u-oblaku}

### Šta je GitHub? {#sta-je-github}

GitHub je veb platforma koja čuva Git repozitorijume i daje alate za saradnju:

```
╔════════════════════════════════════════════════════════╗
║              🎯 MOGUĆNOSTI GITHUB-a 🎯                ║
╚════════════════════════════════════════════════════════╝

📦 Hosting repozitorijuma    🔍 Pregled koda
   Kod u oblaku                 Pull request-ovi i pregledi

👥 Saradnja                  📊 Upravljanje projektom
   Timovi, dozvole              Issues, table, milestones

🔄 CI/CD integracija         📚 Dokumentacija
   GitHub Actions               README, wiki, Pages

🌟 Društveno programiranje   🔒 Bezbednost
   Zvezdice, forkovi, praćenje  Dependabot, code scanning

📈 Analitika                 🤖 Automatizacija
   Insights, saobraćaj          Actions, webhooks, aplikacije
```

### GitHub i Git {#github-i-git}

```
╔═══════════════════════════════════════════════════════╗
║              GIT i GITHUB                            ║
╠═══════════════════════════════════════════════════════╣
║ GIT                    │  GITHUB                     ║
╠════════════════════════╪═════════════════════════════╣
║ Alat za kontrolu verz. │  Platforma za hosting       ║
║ Komandna linija        │  Veb + CLI                  ║
║ Radi lokalno           │  U oblaku                   ║
║ Prati izmene           │  Dodaje saradnju            ║
║ Besplatan, otvoren kod │  Besplatno + plaćeni planovi║
║ Instalira se na računar│  Usluga sa nalogom          ║
╚════════════════════════╧═════════════════════════════╝
```

### Glavne mogućnosti GitHub-a {#mogucnosti-githuba}

**1. Pull request-ovi**

Pull request (PR) je zahtev da se tvoje izmene spoje u drugu granu:

```
╔═══════════════════════════════════════════════════════╗
║           🎯 TOK PULL REQUEST-a 🎯                   ║
╚═══════════════════════════════════════════════════════╝

1. Programer pravi feature granu
   $ git checkout -b feature-new-button

2. Pravi izmene i commit-uje
   $ git add .
   $ git commit -m "Add new button component"

3. Šalje na GitHub
   $ git push origin feature-new-button

4. Otvara pull request na GitHub-u
   📝 Opisuje izmene
   👥 Traži recenzente

5. Tim pregleda kod
   💬 Komentari na kod
   ✅ Odobrava ili traži izmene

6. Posle odobrenja, spaja PR
   🎉 Nova mogućnost je u glavnoj grani

7. Briše feature granu
   🗑️ Čišćenje spojene grane
```

**2. Issues**

Issues služe za praćenje grešaka, novih mogućnosti i zadataka:

```markdown
# Primer issue-a

Naslov: Podrška za tamnu temu

Opis:
Kao korisnik, želim da biram između svetle i tamne teme
da bih aplikaciju udobno koristio noću.

Kriterijumi prihvatanja:
- [ ] Prekidač teme u podešavanjima
- [ ] Izbor teme se pamti
- [ ] Sve komponente podržavaju tamnu temu

Labels: enhancement, UI
Assignees: @developer
Milestone: v2.0
```

**3. GitHub Actions**

Automatizacija tokova rada (CI/CD):

```yaml
# .github/workflows/test.yml
name: Run Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```

---

## Strategije grananja {#strategije-grananja}

### Feature branch tok rada {#feature-branch}

Najjednostavniji tok rada za male timove:

```
╔═══════════════════════════════════════════════════════╗
║        🎯 FEATURE BRANCH TOK RADA 🎯                 ║
╚═══════════════════════════════════════════════════════╝

main:     A --- B --- C --------------- G --- H
                   \                   /
feature-x:          D --- E --- F ----


Postupak:
1. Napravi feature granu od main
2. Razvijaj uz commit-ove
3. Otvori pull request
4. Pregled koda i testiranje
5. Spoji nazad u main
6. Obriši feature granu
```

**Komande:**
```bash
# Početak rada na novoj mogućnosti
git checkout main
git pull origin main
git checkout -b feature-user-profile

# Razvoj
git add .
git commit -m "Add user profile page"
git push origin feature-user-profile

# Posle odobrenja PR-a
git checkout main
git merge feature-user-profile
git push origin main
git branch -d feature-user-profile
```

### Git Flow {#git-flow}

Strukturisaniji tok rada za veće projekte:

```
╔═══════════════════════════════════════════════════════╗
║              🎯 GIT FLOW MODEL 🎯                    ║
╚═══════════════════════════════════════════════════════╝

main:       A -------------------- F -------- J
            │                      │          │
            │                   [v1.0]     [v1.1]
            │                      │          │
develop:    A --- B --- C --- D -- F -- G -- J
                   \         /         \    /
feature-1:          B1 --- B2           /  /
                             \    /    /  /
feature-2:                    C1 --- C2  /
                                        /
hotfix:                               H


Vrste grana:
- main: kod spreman za produkciju
- develop: grana za integraciju novih mogućnosti
- feature/*: nove mogućnosti
- release/*: priprema izdanja
- hotfix/*: hitne ispravke u produkciji
```

### GitHub Flow {#github-flow}

Pojednostavljen tok rada, popularan uz kontinuirano puštanje u rad (continuous deployment):

```
╔═══════════════════════════════════════════════════════╗
║            🎯 GITHUB FLOW 🎯                         ║
╚═══════════════════════════════════════════════════════╝

main:  A --- B --- C --- E --- F --- H --- I
                    \       /     \     /
feature:             D ----      G ---

Pravila:
1. main uvek može da se pusti u rad
2. Pravi grane sa opisnim imenima
3. Često commit-uj u granu
4. Rano otvori PR
5. Za testiranje pusti u rad iz grane
6. Spajaj tek posle pregleda
7. Pusti u rad odmah posle spajanja
```

---

## Tokovi saradnje {#tokovi-saradnje}

### Pull request-ovi {#pull-requestovi}

**Kako napraviti dobar pull request:**

```markdown
# Dobar šablon za PR

## Opis
Kratak rezime izmena i zašto su potrebne.

## Izmene
- Dodata prijava korisnika
- Ažurirani API endpoint-i
- Ispravljeni problemi sa prikazom na mobilnom

## Testiranje
- [ ] Unit testovi prolaze
- [ ] Urađeno ručno testiranje
- [ ] Testirano na mobilnim uređajima

## Snimci ekrana
[Dodaj relevantne snimke ekrana]

## Povezani issues
Closes #123
Related to #456

## Kontrolna lista
- [ ] Kod prati smernice stila
- [ ] Dokumentacija ažurirana
- [ ] Nema console log-ova ni koda za debagovanje
- [ ] Unazad kompatibilno
```

### Pregled koda (code review) {#pregled-koda}

**Dobre prakse za pregled:**

```
╔═══════════════════════════════════════════════════════╗
║        🎯 DOBRE PRAKSE ZA PREGLED KODA 🎯            ║
╚═══════════════════════════════════════════════════════╝

ŠTA PREGLEDATI:
✅ Ispravnost: da li radi?
✅ Dizajn: da li je dobro strukturisan?
✅ Čitljivost: da li je jasan?
✅ Testovi: da li postoje?
✅ Dokumentacija: da li je dokumentovano?
✅ Performanse: ima li uskih grla?
✅ Bezbednost: ima li ranjivosti?

KAKO PREGLEDATI:
💬 Budi pristojan i konstruktivan
🎯 Fokus na kodu, ne na osobi
💡 Predloži alternative
❓ Pitaj umesto da naređuješ
✅ Odobri kad je spremno, ne kad je savršeno
🔍 Pregledaj u razumnim delovima
```

**Primeri komentara u pregledu:**

```
✅ Dobro:
„Razmisli o Map-i ovde, za pretragu O(1) umesto
array.find() koji je O(n). To bi ubrzalo rad
sa velikim skupovima podataka.“

❌ Loše:
„Ovo je pogrešno. Koristi Map.“

────────────────────────────────────────────────────────

✅ Dobro:
„Lepo rešenje! Da li si razmislio šta se dešava ako je
unos korisnika null? Ovde bi mogla da zatreba provera.“

❌ Loše:
„Zaboravio si proveru na null.“
```

### Rešavanje konflikata pri spajanju {#konflikti}

Konflikt nastaje kad je isti deo koda izmenjen u obe grane:

```bash
# Pokušaj spajanja
$ git merge feature-branch
Auto-merging file.txt
CONFLICT (content): Merge conflict in file.txt
Automatic merge failed; fix conflicts and then commit the result.
```

**Oznake konflikta u fajlu:**

```javascript
// file.txt
function calculate(x, y) {
<<<<<<< HEAD (trenutna grana)
  return x + y;
=======
  return x * y;
>>>>>>> feature-branch (grana koja se spaja)
}
```

**Rešavanje konflikata:**

```bash
# 1. Prikaži fajlove sa konfliktom
git status

# 2. Otvori i izmeni fajlove sa konfliktom
# Ukloni oznake konflikta, izaberi ili kombinuj kod

# 3. Označi kao rešeno
git add file.txt

# 4. Završi spajanje
git commit -m "Merge feature-branch and resolve conflicts"

# Druga mogućnost: alat za spajanje
git mergetool
```

**Kako sprečiti konflikte:**

```
╔═══════════════════════════════════════════════════════╗
║        🎯 KAKO SPREČITI KONFLIKTE 🎯                 ║
╚═══════════════════════════════════════════════════════╝

1. 🔄 Često radi pull
   Drži svoju granu usklađenu sa main

2. 💬 Komuniciraj
   Dogovori se sa timom ko šta menja

3. 📦 Mali commit-ovi
   Commit-uj često; manje izmene = manje konflikata

4. ⚡ Kratkotrajne grane
   Brzo spajaj feature grane

5. 🎯 Jedna odgovornost
   Jedna mogućnost po grani

6. 🤝 Redovno radi rebase
   git rebase main (istorija ostaje uredna)
```

---

## Dijagrami {#dijagrami}

### Dijagram 1: Git tok rada {#dijagram-1}

```
╔══════════════════════════════════════════════════════════════╗
║              🎯 KOMPLETAN GIT TOK RADA 🎯                   ║
╚══════════════════════════════════════════════════════════════╝

RADNI DIREKTORIJUM         STAGING AREA         LOKALNI REPO        REMOTE REPO
   (izmenjeno)             (pripremljeno)       (commit-ovano)      (GitHub)

  📝 menjaš fajlove
       │
       │ git add
       ├─────────────────> 📋 pripremljeno
       │                      │
       │                      │ git commit
       │                      ├─────────────> 💾 commit-ovano
       │                      │                    │
       │                      │                    │ git push
       │                      │                    └──────────> ☁️ GitHub
       │                      │                                  │
       │                      │                    git fetch     │
       │                      │                 <────────────────┘
       │                      │
       │                      │                    git pull
       │ git checkout/restore │                 <────────────────
       <─────────────────────┘

KOMANDE:
• git add: pripremi izmene
• git commit: sačuvaj u lokalni repo
• git push: pošalji na remote
• git pull: preuzmi i spoji sa remote-a
• git fetch: preuzmi bez spajanja
• git checkout/restore: odbaci izmene
```

### Dijagram 2: model grananja {#dijagram-2}

```
╔══════════════════════════════════════════════════════════════╗
║           🎯 GRANANJE I SPAJANJE 🎯                         ║
╚══════════════════════════════════════════════════════════════╝

Vreme ─────────────────────────────────────────────────────>

main:        A ─── B ─── C ─────────── H ─── I ─── J
             │           │             │
             │           │          [merge]
             │           │             │
feature-1:   │     D ─── E ─── F ─────┘
             │     │
          [branch] │
                   │
feature-2:         └─── G ─────────────────────> (još otvorena)


Legenda:
─── : commit-ovi
│   : tačka grananja
└── : pravljenje grane
┘   : tačka spajanja

Svako slovo (A, B, C...) je jedan commit
```

### Dijagram 3: tok pull request-a {#dijagram-3}

```
╔══════════════════════════════════════════════════════════════╗
║         🎯 SARADNJA KROZ PULL REQUEST 🎯                    ║
╚══════════════════════════════════════════════════════════════╝

PROGRAMER                    GITHUB                    TIM

1. Napravi granu
   git checkout -b
   feature-login
       │
       ├─────────────────>
       │
2. Commit-uj                 Pojavljuje se
   git commit                nova grana
       │                        │
       │                        │
3. Push grane                ┌───┴───┐
   git push              ───>│Grana  │
       │                     └───┬───┘
       │                         │
4. Otvori PR             ┌───────┴────────┐
       │              ───>│  Pull Request  │───>  5. Pregled
       │                 │   #123          │         koda
       │                 │ feature-login   │
       │                 └────────┬────────┘         │
       │                          │                  │
       │                          │        6. Komentar/odobrenje
       │                          │<──────────────────┘
       │                          │
7. Ispravi po komentarima 8. Testovi prolaze?
   git commit              ┌────┴─────┐
       │                   │   ✓ CI   │
       ├────────────────>  └────┬─────┘
       │                        │
       │                        │
       │                  9. Spoji PR
       │                   [Merge]
       │                        │
       │                   ┌────▼─────┐
       │                   │   main   │
       │                   │ ažuriran │
       │                   └──────────┘
       │
10. Obriši granu
    Čišćenje
```

---

## Dobre prakse {#dobre-prakse}

### Commit poruke {#commit-poruke}

**Kako izgleda dobra commit poruka:**

```
Kratak rezime (50 znakova ili manje)

Detaljno objašnjenje ako je potrebno. Prelamaj na 72 znaka.
Objasni ŠTA je promenjeno i ZAŠTO, a ne KAKO (kod pokazuje kako).

- Stavke sa crticom su u redu
- Zapovedni način: "Add feature", a ne "Added feature"
- Upućuj na issue-e: Fixes #123, Relates to #456
```

**Primeri** (commit poruke se obično pišu na engleskom):

```
✅ Dobro:
Add user authentication with JWT tokens

Implement JWT-based authentication to secure API endpoints.
Users can now log in and receive a token that expires after
24 hours. This replaces the old session-based auth which was
causing scaling issues.

Fixes #234
```

```
❌ Loše:
fixed stuff

updated some files and changed things
```

**Format Conventional Commits:**

```
type(scope): subject

feat(auth): add JWT token authentication
fix(ui): correct button alignment on mobile
docs(readme): update installation instructions
style(css): format code according to style guide
refactor(api): simplify error handling logic
test(auth): add unit tests for login flow
chore(deps): update dependencies to latest versions
```

### Imenovanje grana {#imenovanje-grana}

**Konvencije za imena grana:**

```
╔═══════════════════════════════════════════════════════╗
║          🎯 OBRASCI ZA IMENA GRANA 🎯                ║
╚═══════════════════════════════════════════════════════╝

OBRAZAC: <vrsta>/<kratak-opis>

VRSTE:
feature/    Nove mogućnosti
bugfix/     Ispravke grešaka
hotfix/     Hitne ispravke u produkciji
release/    Priprema izdanja
docs/       Dokumentacija
test/       Testiranje
refactor/   Prerada koda

PRIMERI:
✅ feature/user-authentication
✅ bugfix/login-redirect-issue
✅ hotfix/critical-security-patch
✅ docs/api-documentation
✅ test/add-integration-tests

❌ my-branch
❌ test
❌ new-feature-branch-v2-final
```

### Organizacija repozitorijuma {#organizacija-repozitorijuma}

**Neophodni fajlovi:**

```
project/
├── .gitignore              # Fajlovi koje Git treba da ignoriše
├── README.md               # Dokumentacija projekta
├── LICENSE                 # Licenca
├── .github/
│   ├── workflows/          # GitHub Actions
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE.md
├── docs/                   # Dodatna dokumentacija
├── src/                    # Izvorni kod
└── tests/                  # Testovi
```

**Primer .gitignore fajla:**

```
# .gitignore

# Zavisnosti
node_modules/
vendor/

# Rezultati build-a
dist/
build/
*.o
*.exe

# Okruženje
.env
.env.local

# IDE
.vscode/
.idea/
*.swp

# Operativni sistem
.DS_Store
Thumbs.db

# Logovi
*.log
logs/

# Privremeni fajlovi
tmp/
temp/
```

**Šablon za README.md:**

```markdown
# Ime projekta

Kratak opis onoga što projekat radi.

## Mogućnosti

- Mogućnost 1
- Mogućnost 2
- Mogućnost 3

## Instalacija

\`\`\`bash
npm install
\`\`\`

## Upotreba

\`\`\`bash
npm start
\`\`\`

## Doprinos

Detalji su u CONTRIBUTING.md.

## Licenca

Projekat je licenciran pod MIT licencom.
```

---

## Česti scenariji i rešenja {#cesti-scenariji}

### Poništavanje izmena {#ponistavanje-izmena}

**Scenario 1: poništi izmene koje nisu pripremljene**

```bash
# Odbaci izmene u radnom direktorijumu
git restore file.txt

# Ili starija sintaksa
git checkout -- file.txt

# Odbaci sve izmene
git restore .
```

**Scenario 2: izbaci fajlove iz staging-a**

```bash
# Izbaci određeni fajl iz staging-a (izmene ostaju)
git restore --staged file.txt

# Ili starija sintaksa
git reset HEAD file.txt

# Izbaci sve fajlove iz staging-a
git restore --staged .
```

**Scenario 3: poništi poslednji commit (izmene ostaju)**

```bash
# Poništi commit, izmene ostaju pripremljene
git reset --soft HEAD~1

# Poništi commit, izmene ostaju ali nisu pripremljene
git reset HEAD~1

# Poništi commit i odbaci izmene
git reset --hard HEAD~1
```

**Scenario 4: izmeni poslednji commit (amend)**

```bash
# Promeni poruku poslednjeg commit-a
git commit --amend -m "New message"

# Dodaj zaboravljene fajlove u poslednji commit
git add forgotten-file.txt
git commit --amend --no-edit
```

**Scenario 5: revert commit-a (bezbedno za javne grane)**

```bash
# Napravi novi commit koji poništava izmene
git revert commit-hash

# Revert bez commit-a (prvo pregledaj)
git revert --no-commit commit-hash
```

### Sklanjanje posla (stash) {#stash}

Privremeno sačuvaj rad bez commit-a:

```bash
# Skloni trenutne izmene
git stash

# Skloni uz opis (starija komanda: git stash save "...")
git stash push -m "Work in progress on login feature"

# Spisak sklonjenih izmena
git stash list

# Vrati poslednje sklonjene izmene
git stash apply

# Vrati i ukloni iz stash-a
git stash pop

# Vrati određeni stash
git stash apply stash@{2}

# Obriši određeni stash
git stash drop stash@{0}

# Obriši sve stash-eve
git stash clear

# Skloni i fajlove koji se ne prate
git stash -u
```

**Primer upotrebe:**

```bash
# Radiš na novoj mogućnosti, a treba hitno ispraviti grešku
git stash                   # Sačuvaj trenutni rad
git checkout main           # Pređi na main
git checkout -b hotfix-123  # Napravi hotfix granu
# ... ispravi grešku ...
git commit -m "Fix critical bug"
git checkout feature-branch # Nazad na feature granu
git stash pop              # Nastavi rad
```

### Cherry-pick commit-a {#cherry-pick}

Primeni određene commit-ove iz jedne grane na drugu:

```bash
# Primeni određeni commit na trenutnu granu
git cherry-pick commit-hash

# Cherry-pick više commit-ova
git cherry-pick commit1 commit2 commit3

# Cherry-pick bez commit-a
git cherry-pick --no-commit commit-hash
```

**Vizuelni primer:**

```
main:     A --- B --- C --- E
                   \
feature:            D --- F --- G

# Hoćemo commit F na main
git checkout main
git cherry-pick F

main:     A --- B --- C --- E --- F'
                   \
feature:            D --- F --- G

# F' je kopija F
```

---

## Napredne teme {#napredne-teme}

### Rebase {#rebase}

Rebase prepisuje istoriju tako što premešta commit-ove na novu osnovu:

```
╔═══════════════════════════════════════════════════════╗
║             🎯 MERGE i REBASE 🎯                     ║
╚═══════════════════════════════════════════════════════╝

MERGE (čuva istoriju)

main:     A --- B --- C ------- M
                   \           /
feature:            D --- E ---

Rezultat: novi merge commit M

────────────────────────────────────────────────────────

REBASE (prepisuje istoriju)

main:     A --- B --- C
                   \
feature:            D --- E

Posle rebase-a:

main:     A --- B --- C --- D' --- E'

Rezultat: linearna istorija, commit-ovi D i E prepisani
```

**Komande za rebase:**

```bash
# Rebase feature grane na main
git checkout feature-branch
git rebase main

# Interaktivni rebase (izmena commit-ova)
git rebase -i HEAD~3

# Nastavi posle rešavanja konflikata
git rebase --continue

# Prekini rebase
git rebase --abort
```

**⚠️ Zlatno pravilo rebase-a:**

```
╔═══════════════════════════════════════════════════════╗
║        ⚠️  NIKAD NE RADI REBASE JAVNE ISTORIJE ⚠️    ║
╠═══════════════════════════════════════════════════════╣
║                                                       ║
║  ✅ Rebase SME:                                       ║
║     • Lokalne grane                                   ║
║     • Grane na kojima radiš samo ti                   ║
║     • Pre slanja na remote                            ║
║                                                       ║
║  ❌ Rebase NE SME:                                    ║
║     • Grana main ili master                           ║
║     • Deljene grane koje koriste drugi                ║
║     • Commit-ovi već poslati u javni repo             ║
║                                                       ║
║  Zašto? Rebase prepisuje istoriju commit-ova,        ║
║  pa pravi probleme drugima koji imaju te commit-ove. ║
╚═══════════════════════════════════════════════════════╝
```

### Git hook-ovi {#git-hookovi}

Automatizuj tokove rada pomoću Git hook-ova:

```bash
# Hook-ovi su skripte u .git/hooks/

# Česti hook-ovi:
.git/hooks/
├── pre-commit        # Pre commit-a
├── prepare-commit-msg # Izmena commit poruke
├── commit-msg        # Provera commit poruke
├── post-commit       # Posle commit-a
├── pre-push          # Pre push-a
└── post-merge        # Posle spajanja
```

**Primer pre-commit hook-a:**

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Pokreni testove pre commit-a
npm test

# Proveri da li postoji console.log
if grep -r "console.log" src/; then
    echo "Greška: u kodu postoji console.log!"
    exit 1
fi

# Formatiraj kod
npm run format

exit 0
```

### Submoduli {#submoduli}

Uključi druge Git repozitorijume kao poddirektorijume:

```bash
# Dodaj submodul
git submodule add https://github.com/user/repo.git path/to/submodule

# Kloniraj repo sa submodulima
git clone --recursive https://github.com/user/main-repo.git

# Ažuriraj submodule
git submodule update --init --recursive

# Preuzmi izmene u submodulima
git submodule update --remote
```

---

## Zaključak {#zakljucak}

Dobro poznavanje Git-a i GitHub-a je neophodno za savremeni razvoj softvera. Od osnovne kontrole verzija do naprednih tokova saradnje, ovi alati programerima omogućavaju efikasan rad, kvalitetan kod i laku saradnju sa timovima širom sveta.

### Pregled glavnih poruka

**Osnove Git-a:**
- Git daje kompletnu istoriju verzija i praćenje izmena
- Tri stanja (radni direktorijum, staging, commit) daju preciznu kontrolu
- Grane omogućavaju paralelan razvoj bez smetanja

**Saradnja:**
- GitHub proširuje Git moćnim alatima za saradnju
- Pull request-ovi olakšavaju pregled koda i koordinaciju tima
- Jasna komunikacija i dobre prakse sprečavaju konflikte

**Dobre prakse:**
- Piši jasne, opisne commit poruke
- Koristi smislena imena grana
- Neka commit-ovi budu mali i fokusirani
- Pažljivo pregledaj kod
- Prati konvencije tima

**Rešavanje problema:**
- Git ima alate za bezbedno poništavanje grešaka
- Konflikti su normalni i rešivi
- Stash pomaže kad moraš da pređeš na drugi posao
- Kad razumeš svoj tok rada, izbegavaš probleme

### Sledeći koraci

1. **Vežbaj svaki dan:** koristi Git za sve projekte, i lične
2. **Istraži GitHub:** doprinosi otvorenom kodu, čitaj tuđi kod
3. **Nauči napredne mogućnosti:** rebase, cherry-pick, bisect
4. **Uvedi tokove rada:** definiši konvencije i procese tima
5. **Automatizuj:** hook-ovi i CI/CD za efikasnost

Zapamti: Git se savladava vežbom. Ne boj se grešaka – Git i postoji da bi ti pomogao da se od njih oporaviš!

---

## Dodatno čitanje {#dodatno-citanje}

### Zvanična dokumentacija
- [Git Official Documentation](https://git-scm.com/doc) – sveobuhvatna Git referenca
- [GitHub Guides](https://guides.github.com/) – uputstva za GitHub mogućnosti
- [Pro Git Book](https://git-scm.com/book/en/v2) – kompletna besplatna knjiga o Git-u

### Interaktivno učenje
- [Learn Git Branching](https://learngitbranching.js.org/) – vizuelno interaktivno uputstvo za Git
- [GitHub Learning Lab](https://lab.github.com/) – praktični GitHub kursevi
- [Git Immersion](http://gitimmersion.com/) – obilazak Git-a korak po korak

### Dobre prakse
- [Conventional Commits](https://www.conventionalcommits.org/) – konvencija za commit poruke
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) – model grananja
- [GitHub Flow](https://guides.github.com/introduction/flow/) – pojednostavljen tok rada

### Napredne teme
- [Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) – automatizacija
- [Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain) – kako Git radi iznutra
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials) – sveobuhvatna uputstva

### Alati
- [GitHub Desktop](https://desktop.github.com/) – grafički interfejs za Git
- [GitKraken](https://www.gitkraken.com/) – vizuelni Git klijent
- [tig](https://jonas.github.io/tig/) – tekstualni interfejs za Git

---

**Srećno sa kontrolom verzija! 🚀**

*Ovaj članak je moj put učenja Git-a i GitHub-a. Nadam se da će ti pomoći da sa više samopouzdanja i bolje saradnje praviš kvalitetniji softver.*

---

📚 **Nastavak na srpskom:** praktična serija [GitHub za solo programere](github_serija_1_osnove.md) – osnove, backup i oporavak, automatski backup i primer backup-a 53 repoa.
