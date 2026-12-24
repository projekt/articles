---
title: "Šta su programske paradigme? | Serija o programiranju u Dart-u"
description: "Osnove programskih paradigmi u Dart-u: imperativni, objektno orijentisani, funkcionalni, deklarativni i proceduralni pristup, sa praktičnim primerima."
keywords: "programske paradigme, Dart, programiranje, razvoj softvera, stilovi programiranja, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "01_what_are_programming_paradigms"
article_series: "Programske paradigme"
article_number: 1
reading_time: "4 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_1_sta_su_paradigme/"
---

🌐 [English](../01_what_are_programming_paradigms.md) \| **Srpski**

# Serija Programske paradigme – članak 1: Šta su programske paradigme?

**⏱️ Kratko čitanje: 4 minuta**

**Navigacija kroz seriju:** članak 1 od 7 | Sledeći: [Imperativno programiranje →](paradigme_2_imperativno.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Uvod](#uvod)
2. [Šta su programske paradigme?](#sta-su-programske-paradigme)
3. [Pregled programskih paradigmi](#pregled-programskih-paradigmi)
4. [Glavne karakteristike](#glavne-karakteristike)

---

## Uvod {#uvod}

Programske paradigme su osnovni pristupi pisanju softvera koji oblikuju način na koji programeri razmišljaju o problemima i rešavaju ih. Kao što arhitekta drugačije pristupa projektu u zavisnosti od toga da li gradi neboder, most ili kuću, tako i programeri koriste različite paradigme u zavisnosti od problema. Ovaj članak predstavlja glavne programske paradigme sa praktičnim primerima u Dart-u i poređenjima iz svakodnevnog života.

## Šta su programske paradigme? {#sta-su-programske-paradigme}

Programska paradigma je stil ili metodologija za strukturisanje i organizovanje koda. Daje okvir za razmišljanje o dizajnu programa: kako izražavaš logiku, kako upravljaš podacima i kako vodiš tok izvršavanja. Kad razumeš paradigme, lakše biraš pravi alat za svaki posao i pišeš efikasniji kod koji se lakše održava.

### Pregled programskih paradigmi {#pregled-programskih-paradigmi}

```
╔═══════════════════════════════════════════════════════════╗
║              PORODICA PROGRAMSKIH PARADIGMI               ║
╚═══════════════════════════════════════════════════════════╝
                              │
            ┌─────────────────┴─────────────────┐
            │                                   │
   ┌────────▼────────┐                 ┌────────▼────────┐
   │  IMPERATIVNO    │                 │  DEKLARATIVNO   │
   │  Fokus: KAKO    │                 │  Fokus: ŠTA     │
   │  Reci mi        │                 │  Opiši          │
   │  korake         │                 │  rezultat       │
   └────────┬────────┘                 └────────┬────────┘
            │                                   │
     ┌──────┴──────┐                            │
     │             │                            │
┌────▼─────┐ ┌─────▼────┐               ┌───────▼───────┐
│PROCEDURAL│ │   OOP    │               │ FUNKCIONALNO  │
│Višekratne│ │Modeluje  │               │  Transformiše │
│rutine    │ │entitete  │               │  podatke      │
└──────────┘ └──────────┘               └───────────────┘
```

*Proceduralno i objektno orijentisano programiranje su imperativni stilovi; funkcionalno programiranje je deklarativni stil. Moderni jezici kao što je Dart kombinuju sve njih, a o tome je upravo [članak 7](paradigme_7_rezime.md).*

## Glavne karakteristike {#glavne-karakteristike}

```
╔════════════╦════════════╦═════════════╦══════════════╦═════════════╗
║ Paradigma  ║ Glavni     ║ Rad sa      ║ Tok          ║ Najbolja za ║
║            ║ fokus      ║ podacima    ║ izvršavanja  ║             ║
╠════════════╬════════════╬═════════════╬══════════════╬═════════════╣
║            ║            ║             ║              ║             ║
║IMPERATIVNO ║    KAKO    ║ Promenljivo ║  Eksplicitni ║ Algoritmi,  ║
║            ║  (koraci)  ║   stanje    ║    koraci    ║   skripte   ║
║            ║            ║             ║              ║             ║
╠════════════╬════════════╬═════════════╬══════════════╬═════════════╣
║            ║            ║             ║              ║             ║
║    OOP     ║  OBJEKTI   ║Enkapsulirano║   Pozivi     ║  Složeni    ║
║            ║ (entiteti) ║   stanje    ║   metoda     ║  sistemi    ║
║            ║            ║             ║              ║             ║
╠════════════╬════════════╬═════════════╬══════════════╬═════════════╣
║            ║            ║             ║              ║             ║
║FUNKCIONALNO║  FUNKCIJE  ║Nepromenljivi║  Kompozicija ║  Obrada     ║
║            ║(pretvaraju)║   podaci    ║   funkcija   ║  podataka   ║
║            ║            ║             ║              ║             ║
╠════════════╬════════════╬═════════════╬══════════════╬═════════════╣
║            ║            ║             ║              ║             ║
║DEKLARATIVNO║    ŠTA     ║ Apstraktno  ║  Implicitan  ║ UI, upiti,  ║
║            ║ (rezultat) ║             ║              ║konfiguracije║
║            ║            ║             ║              ║             ║
╠════════════╬════════════╬═════════════╬══════════════╬═════════════╣
║            ║            ║             ║              ║             ║
║PROCEDURALNO║ PROCEDURE  ║  Deljeno    ║   Pozivi     ║ Uzastopni   ║
║            ║  (rutine)  ║   stanje    ║   funkcija   ║  zadaci     ║
║            ║            ║             ║              ║             ║
╚════════════╩════════════╩═════════════╩══════════════╩═════════════╝
```

Svaka paradigma nudi poseban pogled na to kako strukturisati i rešavati probleme u kodu. U sledećim člancima detaljno obrađujemo svaku paradigmu, sa poređenjima iz svakodnevnog života i praktičnim primerima u Dart-u.

---

## Dodatno čitanje

**Dart:**
- [Dart Language Tour](https://dart.dev/guides/language/language-tour) – zvanična Dart dokumentacija
- [Effective Dart](https://dart.dev/guides/language/effective-dart) – dobre prakse za Dart kod

**Programske paradigme:**
- [Wikipedia: Programming Paradigms](https://en.wikipedia.org/wiki/Programming_paradigm) – sveobuhvatan pregled
- [Paradigms of Computer Programming](https://www.info.ucl.ac.be/~pvr/book.html) – akademski pogled

**Zajednica:**
- [Dart subreddit](https://www.reddit.com/r/dartlang/) – diskusije zajednice
- [Dart na Stack Overflow-u](https://stackoverflow.com/questions/tagged/dart) – pitanja i odgovori

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** članak 1 od 7 | Sledeći: [Imperativno programiranje →](paradigme_2_imperativno.md)

**Ostali članci u seriji:**
- **Članak 1: Šta su programske paradigme?** (ovaj članak)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
