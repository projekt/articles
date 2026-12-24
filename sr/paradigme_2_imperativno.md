---
title: "Imperativno programiranje u Dart-u | Serija Programske paradigme"
description: "Imperativno programiranje u Dart-u: kontrola toka korak po korak, petlje i eksplicitno upravljanje stanjem. Praktični primeri i dobre prakse."
keywords: "imperativno programiranje, Dart, kontrola toka, petlje, stanje, programiranje, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "02_imperative_programming"
article_series: "Programske paradigme"
article_number: 2
reading_time: "4 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_2_imperativno/"
---

🌐 [English](../02_imperative_programming.md) \| **Srpski**

# Serija Programske paradigme – članak 2: Imperativno programiranje

**⏱️ Kratko čitanje: 4 minuta**

**Navigacija kroz seriju:** [← Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md) | članak 2 od 7 | Sledeći: [Objektno orijentisano programiranje →](paradigme_3_oop.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Koncept](#koncept)
2. [Poređenje iz života](#poredjenje-iz-zivota)
3. [Primer u Dart-u](#primer-u-dartu)
4. [Dijagram imperativnog toka](#dijagram-imperativnog-toka)

---

## Koncept {#koncept}

Imperativno programiranje je kao praćenje recepta korak po korak. Računaru daješ eksplicitna uputstva šta da radi i kojim redom, a fokus je na tome *kako* doći do rezultata.

## Poređenje iz života {#poredjenje-iz-zivota}

Zamisli da nekoga učiš da napravi sendvič:
1. Uzmi dve kriške hleba
2. Namaži puter na jednu krišku
3. Stavi sir na namazanu krišku
4. Preko stavi drugu krišku
5. Preseci sendvič dijagonalno

Svaki korak menja stanje (sendvič koji se pravi) dok ne dođeš do konačnog rezultata.

## Primer u Dart-u {#primer-u-dartu}

```dart
void main() {
  // Imperativni pristup: zbir kvadrata
  List<int> numbers = [1, 2, 3, 4, 5];
  int sum = 0;

  // Uputstva korak po korak
  for (int i = 0; i < numbers.length; i++) {
    int square = numbers[i] * numbers[i];
    sum = sum + square;
  }

  print('Zbir kvadrata: $sum'); // Ispis: 55
}
```

U ovom primeru računaru eksplicitno kažemo da:
- napravi promenljivu za zbir
- prođe kroz svaki broj
- izračuna kvadrat
- doda ga na zbir

## Dijagram imperativnog toka {#dijagram-imperativnog-toka}

```
╔══════════════════════════════════════════════════════════╗
║         IMPERATIVNI TOK IZVRŠAVANJA                      ║
╚══════════════════════════════════════════════════════════╝

                      POČETAK
                          │
                          ▼
                ┌─────────────────────┐
                │  INICIJALIZACIJA    │
                │  ─────────────────  │
                │  sum = 0            │
                │  i = 0              │
                │  numbers = [1..5]   │
                └──────────┬──────────┘
                           │
                           ▼
                    ┌──────────────┐
              ┌─────┤ USLOV        │
              │     │  i < length? │
              │     └──────┬───────┘
              │          DA│  │NE
              │            │  └─────────────┐
              │            ▼                │
              │     ┌──────────────┐        │
              │     │ IZRAČUNAJ    │        │
              │     │  ──────────  │        │
              │     │  square =    │        │
              │     │  numbers[i]² │        │
              │     └──────┬───────┘        │
              │            │                │
              │            ▼                │
              │     ┌──────────────┐        │
              │     │ SABERI       │        │
              │     │  ──────────  │        │
              │     │  sum = sum + │        │
              │     │     square   │        │
              │     └──────┬───────┘        │
              │            │                │
              │            ▼                │
              │     ┌──────────────┐        │
              │     │ UVEĆAJ       │        │
              │     │  ──────────  │        │
              │     │  i = i + 1   │        │
              │     └──────┬───────┘        │
              │            │                │
              └────────────┘                │
                                           │
                           ┌───────────────┘
                           ▼
                    ┌──────────────┐
                    │ ISPIS        │
                    │  ──────────  │
                    │ Ispiši zbir  │
                    │  sum = 55    │
                    └──────────────┘
                           │
                           ▼
                       KRAJ

Legenda: Početak | Odluka | Račun | Promena | Petlja | Ispis
```

Imperativno programiranje daje ti eksplicitnu kontrolu nad tokom izvršavanja, pa je idealno za algoritme i skripte gde ti treba precizna kontrola nad načinom na koji se operacije izvode. Cena je to što moraš da navedeš svaki detalj procesa, pa kod može da bude opširniji nego kod drugih paradigmi.

---

## Dodatno čitanje

**Imperativno programiranje:**
- [Imperative vs Declarative Programming](https://ui.dev/imperative-vs-declarative-programming) – jasno poređenje
- [Control Flow in Dart](https://dart.dev/guides/language/language-tour#control-flow-statements) – zvanično uputstvo

**Algoritmi i kontrola toka:**
- [Introduction to Algorithms](https://mitpress.mit.edu/books/introduction-algorithms-third-edition) – klasična referenca
- [Big-O Notation](https://www.bigocheatsheet.com/) – složenost algoritama

**Vežbanje:**
- [LeetCode](https://leetcode.com/) – zadaci iz algoritama
- [HackerRank](https://www.hackerrank.com/domains/algorithms) – programerski izazovi

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md) | članak 2 od 7 | Sledeći: [Objektno orijentisano programiranje →](paradigme_3_oop.md)

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- **Članak 2: Imperativno programiranje** (ovaj članak)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
