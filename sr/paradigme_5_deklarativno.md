---
title: "Deklarativno programiranje u Dart-u | Programske paradigme"
description: "Deklarativno programiranje u Flutter-u i Dart-u: deklarativni UI i razlika između „šta“ i „kako“, sa praktičnim primerima."
keywords: "deklarativno programiranje, Flutter, Dart UI, Flutter widgeti, deklarativni UI, programske paradigme, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "05_declarative_programming"
article_series: "Programske paradigme"
article_number: 5
reading_time: "6 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_5_deklarativno/"
---

🌐 [English](../05_declarative_programming.md) \| **Srpski**

# Serija Programske paradigme – članak 5: Deklarativno programiranje

**⏱️ Čitanje: 6 minuta**

**Navigacija kroz seriju:** [← Funkcionalno programiranje](paradigme_4_funkcionalno.md) | članak 5 od 7 | Sledeći: [Proceduralno programiranje →](paradigme_6_proceduralno.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Koncept](#koncept)
2. [Poređenje iz života](#poredjenje-iz-zivota)
3. [Primer u Dart-u](#primer-u-dartu)
4. [Deklarativno i imperativno – poređenje](#deklarativno-i-imperativno)
5. [Primeri iz prakse](#primeri-iz-prakse)

---

## Koncept {#koncept}

Deklarativno programiranje se fokusira na to *šta* želiš da postigneš, a ne *kako* to da postigneš. Opišeš željeni rezultat, a sistem sam smisli korake.

## Poređenje iz života {#poredjenje-iz-zivota}

Kad naručuješ hranu u restoranu, koristiš deklarativni stil:
- **Deklarativno**: „Hoću srednju picu sa pepperonijem“
- **Imperativno**: „Uzmi testo, namaži sos, dodaj sir, dodaj pepperoni, peci na 230 °C 12 minuta“

Ti kažeš šta želiš; kuvar rešava kako.

## Primer u Dart-u {#primer-u-dartu}

```dart
void main() {
  List<Map<String, dynamic>> users = [
    {'name': 'Alice', 'age': 28, 'country': 'USA'},
    {'name': 'Bob', 'age': 30, 'country': 'UK'},
    {'name': 'Charlie', 'age': 22, 'country': 'USA'},
    {'name': 'Diana', 'age': 28, 'country': 'Canada'},
  ];

  // Deklarativni pristup: opiši šta želiš
  var usersOver25InUSA = users
      .where((user) => user['age'] > 25)
      .where((user) => user['country'] == 'USA')
      .toList();

  print('Korisnici stariji od 25 iz SAD: $usersOver25InUSA');
  // [{name: Alice, age: 28, country: USA}]

  // Poređenje sa imperativnim pristupom
  List<Map<String, dynamic>> result = [];
  for (var user in users) {
    if (user['age'] > 25 && user['country'] == 'USA') {
      result.add(user);
    }
  }
  print('Imperativni rezultat: $result');
}

// Deklarativno pravljenje widgeta u Flutter-u (UI okvir za Dart)
class UserProfile extends StatelessWidget {
  final String name;
  final int age;

  UserProfile({required this.name, required this.age});

  @override
  Widget build(BuildContext context) {
    // Opisujemo kako UI treba da izgleda
    return Column(
      children: [
        Text('Ime: $name'),
        Text('Godine: $age'),
        ElevatedButton(
          onPressed: () {},
          child: Text('Prikaži profil'),
        ),
      ],
    );
  }
}
```

## Deklarativno i imperativno – poređenje {#deklarativno-i-imperativno}

```
╔═══════════════════════════════════════════════════════════════╗
║           IMPERATIVNO (kako to uraditi)                       ║
╠═══════════════════════════════════════════════════════════════╣
║  „Reci mi KAKO da skuvam kafu, korak po korak“                ║
║                                                               ║
║  1. Uzmi šolju                                                ║
║  2. Stavi mlevenu kafu u filter                               ║
║  3. Sipaj vodu u aparat                                       ║
║  4. Uključi aparat                                            ║
║  5. Sačekaj da se skuva                                       ║
║  6. Sipaj u šolju                                             ║
║                                                               ║
║  Fokus: eksplicitan tok i promene stanja                      ║
║  Ti navodiš: baš svaki korak                                  ║
║  Kontrola: velika (ti upravljaš svime)                        ║
╚═══════════════════════════════════════════════════════════════╝

╔═══════════════════════════════════════════════════════════════╗
║          DEKLARATIVNO (šta želiš)                             ║
╠═══════════════════════════════════════════════════════════════╣
║  „Hoću šolju kafe“                                            ║
║                                                               ║
║  Rezultat: dobiješ kafu                                       ║
║  (detalji izvođenja su sakriveni)                             ║
║                                                               ║
║  Fokus: željeni ishod, ne proces                              ║
║  Ti navodiš: šta želiš (rezultat)                             ║
║  Kontrola: mala (sistem rešava „kako“)                        ║
╚═══════════════════════════════════════════════════════════════╝
```

### Poređenje koda

```
╔═══════════════════════════════════════════════════════════════╗
║                    IMPERATIVNI KOD                            ║
╚═══════════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────┐
│ List result = [];                         │  Napravi praznu listu
│ for (user in users) {                     │  Ručno prolaženje
│   if (user.age > 25 &&                    │  Eksplicitni uslovi
│       user.country == 'USA') {            │
│     result.add(user);                     │  Ručno dodavanje
│   }                                       │
│ }                                         │
│                                           │
│ Ručno prolaženje, eksplicitni uslovi      │
│ ~7 redova koda                            │
│ Ti kontrolišeš: petlju, uslove, izmene    │
└───────────────────────────────────────────┘
              │
              ▼
     Koraci jasno definisani
     Puna kontrola nad procesom

╔═══════════════════════════════════════════════════════════════╗
║                   DEKLARATIVNI KOD                            ║
╚═══════════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────┐
│ users                                     │  Kreni od podataka
│   .where(age > 25)                        │  Filtriraj po godinama
│   .where(country == 'USA')                │  Filtriraj po zemlji
│                                           │
│ Opiši kriterijume, ne proces              │
│ ~2 reda koda                              │
│ Sistem rešava: kako da prođe i filtrira   │
└───────────────────────────────────────────┘
              │
              ▼
     Šta želimo, a ne kako
     Sistem rešava izvođenje
```

## Primeri iz prakse {#primeri-iz-prakse}

```
╔═══════════════════════════════════════════════════════════════╗
║         DEKLARATIVNI PRIMERI IZ SVAKODNEVNOG RADA             ║
╚═══════════════════════════════════════════════════════════════╝

HTML:
┌─────────────────────────────────────┐
│ <button>Click Me</button>           │
│                                     │
│ ↑ Šta želiš (dugme)                 │
│   Ne kako da se nacrta              │
└─────────────────────────────────────┘

 SQL:
┌─────────────────────────────────────┐
│ SELECT * FROM users WHERE age > 25  │
│                                     │
│ ↑ Koje podatke želiš                │
│   Ne kako da se dohvate             │
└─────────────────────────────────────┘

CSS:
┌─────────────────────────────────────┐
│ .button { color: blue; }            │
│                                     │
│ ↑ Koji stil želiš                   │
│   Ne kako da se primeni             │
└─────────────────────────────────────┘

React/Flutter:
┌─────────────────────────────────────┐
│ Widget build() {                    │
│   return Text('Hello');             │
│ }                                   │
│                                     │
│ ↑ Kakav UI želiš                    │
│   Ne kako da se iscrta              │
└─────────────────────────────────────┘

Poređenje sa restoranom:
┌─────────────────────────────────────┐
│ DEKLARATIVNO:                       │
│ „Hoću picu sa pepperonijem“         │
│                                     │
│ IMPERATIVNO:                        │
│ „Uzmi testo, razvuci ga, namaži     │
│  sos, dodaj sir, dodaj pepperoni,   │
│  peci na 230 °C 12 minuta“          │
└─────────────────────────────────────┘
```

Deklarativno programiranje je posebno moćno za razvoj korisničkog interfejsa, upite nad bazom i konfiguraciju. Pošto se fokusira na to šta želiš, a ne kako da to dobiješ, deklarativni kod je obično kraći, čitljiviji i lakši za održavanje. Flutter-ov sistem widgeta je odličan primer deklarativnog pravljenja UI-ja u Dart-u.

---

## Dodatno čitanje

**Deklarativno programiranje:**
- [Declarative UI](https://docs.flutter.dev/get-started/flutter-for/declarative) – pristup koji koristi Flutter
- [Declarative vs Imperative](https://codeburst.io/declarative-vs-imperative-programming-a8a7c93d9ad2) – detaljno poređenje

**Flutter i Dart:**
- [Building Layouts in Flutter](https://docs.flutter.dev/development/ui/layout) – uputstvo za deklarativni UI
- [Widget Catalog](https://docs.flutter.dev/development/ui/widgets) – katalog Flutter widgeta
- [State Management](https://docs.flutter.dev/development/data-and-backend/state-mgmt/intro) – upravljanje stanjem aplikacije

**Srodne tehnologije:**
- [SwiftUI](https://developer.apple.com/xcode/swiftui/) – Apple-ov deklarativni UI okvir
- [React](https://reactjs.org/) – deklarativni UI za veb
- [SQL Tutorial](https://www.sqltutorial.org/) – deklarativni jezik za upite

**Članci:**
- [The Case for Declarative Programming](https://increment.com/frontend/case-for-declarative-programming/) – objašnjene prednosti

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Funkcionalno programiranje](paradigme_4_funkcionalno.md) | članak 5 od 7 | Sledeći: [Proceduralno programiranje →](paradigme_6_proceduralno.md)

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- **Članak 5: Deklarativno programiranje** (ovaj članak)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
