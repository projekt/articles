---
title: "Proceduralno programiranje u Dart-u | Programske paradigme"
description: "Proceduralno programiranje u Dart-u: funkcije za višekratnu upotrebu, procedure i strukturisana organizacija koda, sa praktičnim primerima."
keywords: "proceduralno programiranje, Dart funkcije, ponovna upotreba koda, strukturisano programiranje, procedure, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "06_procedural_programming"
article_series: "Programske paradigme"
article_number: 6
reading_time: "6 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_6_proceduralno/"
---

🌐 [English](../06_procedural_programming.md) \| **Srpski**

# Serija Programske paradigme – članak 6: Proceduralno programiranje

**⏱️ Čitanje: 6 minuta**

**Navigacija kroz seriju:** [← Deklarativno programiranje](paradigme_5_deklarativno.md) | članak 6 od 7 | Sledeći: [Kako izabrati pravu paradigmu →](paradigme_7_rezime.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Koncept](#koncept)
2. [Poređenje iz života](#poredjenje-iz-zivota)
3. [Primer u Dart-u](#primer-u-dartu)
4. [Tok proceduralnog programa](#tok-proceduralnog-programa)
5. [Proceduralno i OOP – poređenje](#proceduralno-i-oop)

---

## Koncept {#koncept}

Proceduralno programiranje je podvrsta imperativnog programiranja u kojoj se kod organizuje u procedure (funkcije) koje rade nad podacima. I dalje je pristup korak po korak, ali sa blokovima koda koji mogu ponovo da se koriste.

## Poređenje iz života {#poredjenje-iz-zivota}

Zamisli traku za sklapanje u fabrici. Svaka stanica (procedura) radi jedan određeni posao:
- Stanica 1: seče metal
- Stanica 2: savija metal
- Stanica 3: vari delove
- Stanica 4: farba proizvod
- Stanica 5: pakuje

Svaka stanica je nezavisna, ali doprinosi konačnom proizvodu.

## Primer u Dart-u {#primer-u-dartu}

```dart
// Proceduralni pristup obradi ocena učenika

void main() {
  List<int> grades = [85, 92, 78, 95, 88, 73, 90];

  displayGrades(grades);
  double avg = calculateAverage(grades);
  print('\nProsečna ocena: ${avg.toStringAsFixed(2)}');

  int highest = findHighest(grades);
  int lowest = findLowest(grades);
  print('Najviša: $highest, najniža: $lowest');

  String letterGrade = getLetterGrade(avg);
  print('Slovna ocena proseka odeljenja: $letterGrade');
}

// Procedura 1: prikaži sve ocene
void displayGrades(List<int> grades) {
  print('Ocene učenika:');
  for (int i = 0; i < grades.length; i++) {
    print('Učenik ${i + 1}: ${grades[i]}');
  }
}

// Procedura 2: izračunaj prosek
double calculateAverage(List<int> grades) {
  int sum = 0;
  for (int grade in grades) {
    sum += grade;
  }
  return sum / grades.length;
}

// Procedura 3: nađi najvišu ocenu
int findHighest(List<int> grades) {
  int highest = grades[0];
  for (int grade in grades) {
    if (grade > highest) {
      highest = grade;
    }
  }
  return highest;
}

// Procedura 4: nađi najnižu ocenu
int findLowest(List<int> grades) {
  int lowest = grades[0];
  for (int grade in grades) {
    if (grade < lowest) {
      lowest = grade;
    }
  }
  return lowest;
}

// Procedura 5: pretvori u slovnu ocenu
String getLetterGrade(double average) {
  if (average >= 90) return 'A';
  if (average >= 80) return 'B';
  if (average >= 70) return 'C';
  if (average >= 60) return 'D';
  return 'F';
}
```

## Tok proceduralnog programa {#tok-proceduralnog-programa}

```
╔═══════════════════════════════════════════════════════════════╗
║            TOK PROCEDURALNOG PROGRAMA                         ║
╚═══════════════════════════════════════════════════════════════╝

                    ┌────────────┐
                    │  main()    │
                    │  (ulaz)    │
                    └─────┬──────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
┌───────────────┐  ┌──────────────┐  ┌─────────────┐
│ display       │  │ calculate    │  │ find        │
│   Grades()    │  │   Average()  │  │   Highest() │
│ ─────────     │  │ ────────     │  │ ─────────   │
│ Ispiše sve    │  │ Zbir i deli  │  │ Uporedi sve │
└───────────────┘  └──────┬───────┘  └─────────────┘
                          │
                          ▼
                   ┌──────────────┐
                   │ getLetter    │
                   │   Grade()    │
                   │ ────────     │
                   │ A, B, C, D, F│
                   └──────────────┘

Suština: svaka procedura je jedinica za višekratnu upotrebu koja:
   ✓ radi jedan određeni posao
   ✓ može da se pozove više puta
   ✓ radi nad zajedničkim podacima (lista ocena)
   ✓ vraća rezultat ili izvršava radnju
```

### Struktura proceduralnog programa

```
╔═══════════════════════════════════════════════════════════════╗
║              PROCEDURALNA STRUKTURA                           ║
╚═══════════════════════════════════════════════════════════════╝

main()
  │
  ├─► Pozovi procedure_1(data)
  │     │
  │     └─► Obradi podatke
  │         └─► Vrati rezultat
  │
  ├─► Pozovi procedure_2(data)
  │     │
  │     └─► Obradi podatke
  │         └─► Vrati rezultat
  │
  └─► Pozovi procedure_3(data)
        │
        └─► Obradi podatke
            └─► Vrati rezultat

Glavne osobine:
┌─────────────────────────────────────────────┐
│ Dizajn odozgo nadole (top-down)             │
│ Strukturisano programiranje                 │
│ Podaci se prosleđuju između procedura       │
│ Procedure su nezavisne jedinice             │
│ Ponovna upotreba koda kroz funkcije         │
│ Uzastopni tok izvršavanja                   │
└─────────────────────────────────────────────┘

Poređenje iz života: traka za sklapanje
┌──────────┐    ┌──────────┐    ┌──────────┐
│Stanica 1 │───►│Stanica 2 │───►│Stanica 3 │
│  Seče    │    │  Savija  │    │   Vari   │
└──────────┘    └──────────┘    └──────────┘
Svaka stanica = jedna procedura sa jednim poslom
```

## Proceduralno i OOP – poređenje {#proceduralno-i-oop}

```
╔═══════════════════════════════════════════════════════════════╗
║             PROCEDURALNO PROGRAMIRANJE                        ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Podaci: [lista ocena] ◄──┐                                   ║
║                               │                               ║
║  Procedure:                   │ (sve procedure pristupaju     ║
║  ┌──────────────┐             │  istim podacima)              ║
║  │ displayGrades│────────────┤                               ║
║  └──────────────┘             │                               ║
║  ┌──────────────┐             │                               ║
║  │ calcAverage  │────────────┤                               ║
║  └──────────────┘             │                               ║
║  ┌──────────────┐             │                               ║
║  │ findHighest  │────────────┘                               ║
║  └──────────────┘                                             ║
║                                                               ║
║  Razdvajanje: podaci i funkcije su odvojeni                   ║
║  Struktura: dizajn odozgo nadole                              ║
╚═══════════════════════════════════════════════════════════════╝

Uporedi sa:

╔═══════════════════════════════════════════════════════════════╗
║              OBJEKTNO ORIJENTISANO                            ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  ┌────────────────────────────┐                               ║
║  │  GradeBook (objekat)       │                              ║
║  ├────────────────────────────┤                               ║
║  │ Podaci:                    │                              ║
║  │  • grades: List<int>       │                              ║
║  ├────────────────────────────┤                               ║
║  │ Metode:                    │                              ║
║  │  • display()               │                              ║
║  │  • calcAverage()           │                              ║
║  │  • findHighest()           │                              ║
║  └────────────────────────────┘                               ║
║                                                               ║
║  Enkapsulacija: podaci i metode zajedno                       ║
║  Struktura: dizajn zasnovan na objektima                      ║
╚═══════════════════════════════════════════════════════════════╝
```

Proceduralno programiranje je prirodan način da se uzastopni zadaci organizuju u procedure koje mogu ponovo da se koriste. Posebno je efikasno za pomoćne alate, skripte i algoritme gde obrada podataka prati jasan redosled koraka. Za male projekte je jednostavnije od OOP-a, ali kako složenost raste može postati teže za održavanje, jer su podaci i operacije nad njima odvojeni.

---

## Dodatno čitanje

**Proceduralno programiranje:**
- [Structured Programming](https://en.wikipedia.org/wiki/Structured_programming) – istorijski kontekst i principi
- [Functions in Dart](https://dart.dev/guides/language/language-tour#functions) – zvanično uputstvo

**Organizacija koda:**
- [Clean Code: Functions](https://medium.com/@sheyiogundijo/clean-code-in-a-nutshell-ac7aa5f80a99) – kako pisati dobre procedure
- [Modular Programming](https://en.wikipedia.org/wiki/Modular_programming) – organizovanje koda u module

**Srodni koncepti:**
- [Top-Down Design](https://www.cs.uic.edu/~jbell/CourseNotes/OO_SoftwareEngineering/TopDownDesign.html) – proceduralni pristup dizajnu
- [DRY Principle](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) – Don't Repeat Yourself (ne ponavljaj se)

**Jezici:**
- [C Programming](https://www.learn-c.org/) – klasičan proceduralni jezik
- [Pascal](https://www.freepascal.org/) – strukturisani proceduralni jezik

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Deklarativno programiranje](paradigme_5_deklarativno.md) | članak 6 od 7 | Sledeći: [Kako izabrati pravu paradigmu →](paradigme_7_rezime.md)

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- **Članak 6: Proceduralno programiranje** (ovaj članak)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
