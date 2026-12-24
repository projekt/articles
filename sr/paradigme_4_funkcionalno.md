---
title: "Funkcionalno programiranje u Dart-u | Programske paradigme"
description: "Funkcionalno programiranje u Dart-u: čiste funkcije, nepromenljivost, funkcije višeg reda, map, filter i reduce."
keywords: "funkcionalno programiranje, Dart, čiste funkcije, nepromenljivost, funkcije višeg reda, map filter reduce, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "04_functional_programming"
article_series: "Programske paradigme"
article_number: 4
reading_time: "7 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_4_funkcionalno/"
---

🌐 [English](../04_functional_programming.md) \| **Srpski**

# Serija Programske paradigme – članak 4: Funkcionalno programiranje

**⏱️ Čitanje: 7 minuta**

**Navigacija kroz seriju:** [← Objektno orijentisano programiranje](paradigme_3_oop.md) | članak 4 od 7 | Sledeći: [Deklarativno programiranje →](paradigme_5_deklarativno.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Koncept](#koncept)
2. [Poređenje iz života](#poredjenje-iz-zivota)
3. [Primer u Dart-u](#primer-u-dartu)
4. [Funkcionalni tok transformacija](#funkcionalni-tok-transformacija)
5. [Čiste i nečiste funkcije](#ciste-i-neciste-funkcije)
6. [Nepromenljivost](#nepromenljivost)
7. [Funkcije višeg reda](#funkcije-viseg-reda)

---

## Koncept {#koncept}

Funkcionalno programiranje posmatra izračunavanje kao izračunavanje matematičkih funkcija. Naglasak je na nepromenljivosti (podaci koji se ne menjaju) i izbegavanju sporednih efekata (promena stanja van funkcije).

## Poređenje iz života {#poredjenje-iz-zivota}

Zamisli automat za pića. Ubaciš novac i šifru pića i dobiješ piće. Automat ne pamti tvoje prethodne kupovine i ne menja ponašanje na osnovu ranijih interakcija. Svaka kupovina je nezavisna:
- **Ulaz**: novac + izbor
- **Izlaz**: piće
- **Bez sporednih efekata**: osnovna funkcija automata se ne menja zbog istorije

## Primer u Dart-u {#primer-u-dartu}

```dart
void main() {
  // Funkcionalni pristup: zbir kvadrata
  List<int> numbers = [1, 2, 3, 4, 5];

  // Funkcionalne metode: map i reduce
  int sum = numbers
      .map((n) => n * n)           // Svaki broj pretvori u njegov kvadrat
      .reduce((a, b) => a + b);    // Saberi sve kvadrate u zbir
  // Napomena: reduce() baca grešku na praznoj listi – ako lista može biti prazna, koristi .fold(0, (a, b) => a + b)

  print('Zbir kvadrata: $sum');    // Ispis: 55

  // Primer čiste funkcije
  int multiply(int a, int b) {
    return a * b;  // Za isti ulaz uvek vraća isti izlaz
  }

  // Funkcija višeg reda (funkcija koja prima funkcije kao parametre)
  List<int> applyOperation(List<int> numbers, int Function(int) operation) {
    return numbers.map(operation).toList();
  }

  List<int> doubled = applyOperation(numbers, (n) => n * 2);
  print('Udvostručeno: $doubled');  // [2, 4, 6, 8, 10]

  // Primer nepromenljivosti
  final originalList = [1, 2, 3];
  final newList = [...originalList, 4];  // Pravi novu listu umesto da menja postojeću

  print('Original: $originalList');  // [1, 2, 3] - nepromenjena
  print('Nova: $newList');           // [1, 2, 3, 4]
  // Napomena: `final` samo sprečava ponovnu dodelu – sama lista i dalje može da se menja.
  // Za zaista nepromenljivu listu koristi const listu ili List.unmodifiable(...).
}

// Čista funkcija - bez sporednih efekata
int calculateDiscount(int price, double discountRate) {
  return (price * (1 - discountRate)).round();
}

// Nečista funkcija - ima sporedne efekte (menja spoljno stanje)
int counter = 0;
void incrementCounter() {
  counter++;  // Sporedni efekat: menja spoljnu promenljivu
}
```

## Funkcionalni tok transformacija {#funkcionalni-tok-transformacija}

```
╔═══════════════════════════════════════════════════════════╗
║         FUNKCIONALNI TOK TRANSFORMACIJA                   ║
╚═══════════════════════════════════════════════════════════╝

Ulazni podaci: [1, 2, 3, 4, 5]
     │
     │ map(n => n²)
     ▼
┌─────────────────────┐
│  TRANSFORMACIJA     │
│  ───────────────    │
│  [1, 4, 9, 16, 25]  │  ← Svaki element na kvadrat
└──────────┬──────────┘
           │
           │ reduce((a, b) => a + b)
           ▼
┌─────────────────────┐
│  SABIRANJE          │
│  ───────────────    │
│  1 + 4 = 5          │
│  5 + 9 = 14         │
│  14 + 16 = 30       │
│  30 + 25 = 55       │
└──────────┬──────────┘
           │
           ▼
    Rezultat: 55

Čiste funkcije → predvidljivi rezultati → bez sporednih efekata
```

## Čiste i nečiste funkcije {#ciste-i-neciste-funkcije}

```
╔═══════════════════════════════════════════════════════════════╗
║                  ČISTA FUNKCIJA                               ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  int add(int a, int b) {                                      ║
║    return a + b;     // Isti ulaz → isti izlaz ✓              ║
║  }                   // Bez sporednih efekata ✓               ║
║                                                               ║
║  Osobine:                                                     ║
║  ✓ Deterministička (100% predvidljiva)                        ║
║  ✓ Bez sporednih efekata (ne menja spoljno stanje)            ║
║  ✓ Lako se testira (ulaz → izlaz, to je sve!)                 ║
║  ✓ Rezultat može da se kešira (memoizacija radi savršeno)     ║
║  ✓ Bezbedna za niti (pogodna za paralelno izvršavanje)        ║
║                                                               ║
║  Primer: add(2, 3) UVEK vraća 5                               ║
╚═══════════════════════════════════════════════════════════════╝

╔═══════════════════════════════════════════════════════════════╗
║                  NEČISTA FUNKCIJA                             ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  int counter = 0;                                             ║
║  void increment() {                                           ║
║    counter++;        // Menja spoljno stanje ✗                ║
║    print(counter);   // Ima sporedni efekat (I/O) ✗           ║
║  }                                                            ║
║                                                               ║
║  Problemi:                                                    ║
║  ✗ Nepredvidljivi rezultati (zavise od spoljnog stanja)       ║
║  ✗ Teško se testira (mora da se pripremi spoljno stanje)      ║
║  ✗ Može da izazove greške u konkurentnom kodu (race)          ║
║  ✗ Teško je razumeti je (skrivene zavisnosti)                 ║
║  ✗ Rezultat ne može bezbedno da se kešira                     ║
║                                                               ║
║  Primer: increment() svaki put vraća drugu vrednost           ║
╚═══════════════════════════════════════════════════════════════╝
```

## Nepromenljivost {#nepromenljivost}

```
╔═══════════════════════════════════════════════════════════════╗
║           PROMENLJIVO i NEPROMENLJIVO                         ║
╚═══════════════════════════════════════════════════════════════╝

Promenljiv pristup (imperativno):
┌──────────────────┐
│ List: [1, 2, 3]  │ ← Originalni objekat
│ Memory: 0x1000   │
└────────┬─────────┘
         │ .add(4)  ← Menja na licu mesta
         ▼
┌──────────────────┐
│ List: [1,2,3,4]  │ ← Isti objekat, promenjen!
│ Memory: 0x1000   │ ← Ista adresa u memoriji
└──────────────────┘

 Problem: druge reference su takođe pogođene!
   Ako je neko drugi imao referencu na ovu listu,
   neočekivano će videti promenu.

Nepromenljiv pristup (funkcionalno):
┌──────────────────┐
│ List: [1, 2, 3]  │ ─────────► I dalje [1, 2, 3] ✓
│ Memory: 0x1000   │            Original nepromenjen!
└────────┬─────────┘
         │ [...list, 4]  ← Pravi novu
         ▼
┌──────────────────┐
│ New: [1,2,3,4]   │ ← Napravljen novi objekat ✓
│ Memory: 0x2000   │ ← Druga adresa u memoriji
└──────────────────┘

Prednost: predvidljivo, bezbedno, bez iznenađenja!
   Originalni podaci ostaju sačuvani, lakše je razumeti kod.
```

## Funkcije višeg reda {#funkcije-viseg-reda}

```
╔═══════════════════════════════════════════════════════════════╗
║            FUNKCIJE VIŠEG REDA                                ║
╚═══════════════════════════════════════════════════════════════╝

Funkcija višeg reda je funkcija koja:
  1. prima funkcije kao parametre, ILI
  2. vraća funkciju kao rezultat

┌─────────────────────────────────────────────────────────┐
│         Primer funkcije višeg reda                       │
│                                                          │
│  applyOperation(numbers, operation)                      │
│         │              │                                 │
│    Podaci       Funkcija                                 │
│    za obradu       koja se primenjuje                    │
└─────────┬───────────────┬──────────────────────────────┘
          │               │
          ▼               ▼
    [1,2,3,4,5]      (n) => n * 2
          │               │
          └───────┬───────┘
                  │
                  ▼
          ┌───────────────┐
          │  Primeni na   │
          │  sve elemente │
          └───────┬───────┘
                  │
                  ▼
         [2, 4, 6, 8, 10]

Prednosti:
✓ Ponovna upotreba koda (ista funkcija, različite operacije)
✓ Apstrakcija (odvaja „šta uraditi“ od „kako to uraditi“)
✓ Kompozicija (kombinuješ funkcije u složeniju logiku)

Primeri operacija koje možeš da proslediš:
• (n) => n * 2        (udvostruči)
• (n) => n * n        (kvadrat)
• (n) => n + 10       (dodaj 10)
```

Funkcionalno programiranje dolazi do izražaja u obradi i transformaciji podataka. Naglasak na čistim funkcijama i nepromenljivosti čini kod predvidljivijim, lakšim za testiranje i pogodnim za paralelno izvršavanje.

---

## Dodatno čitanje

**Funkcionalno programiranje:**
- [Functional Programming in Dart](https://dart.dev/guides/language/effective-dart/usage#prefer-using-higher-order-methods) – zvanične smernice
- [Functional Programming Principles](https://www.freecodecamp.org/news/functional-programming-principles-in-javascript-1b8fc6c3563f/) – osnovni koncepti
- [Why Functional Programming Matters](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf) – klasičan rad

**Funkcionalne mogućnosti Dart-a:**
- [Iterable Collections](https://dart.dev/codelabs/iterables) – map, where, reduce
- [Functions in Dart](https://dart.dev/guides/language/language-tour#functions) – funkcije kao vrednosti

**Napredne teme:**
- [Immutability in Practice](https://www.sitepoint.com/immutability-javascript/) – prednosti i tehnike
- [Function Composition](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-function-composition-20dfb109a1a0) – pravljenje složenih funkcija

**Knjige:**
- [Functional Programming in JavaScript](https://www.manning.com/books/functional-programming-in-javascript) – praktičan pristup
- [Professor Frisby's Mostly Adequate Guide to FP](https://mostly-adequate.gitbook.io/mostly-adequate-guide/) – besplatna knjiga na internetu

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Objektno orijentisano programiranje](paradigme_3_oop.md) | članak 4 od 7 | Sledeći: [Deklarativno programiranje →](paradigme_5_deklarativno.md)

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- **Članak 4: Funkcionalno programiranje** (ovaj članak)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
