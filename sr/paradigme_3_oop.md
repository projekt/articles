---
title: "Objektno orijentisano programiranje (OOP) u Dart-u | Programske paradigme"
description: "OOP u Dart-u: klase, objekti, enkapsulacija, nasleđivanje, polimorfizam i apstrakcija. Vodič sa primerima iz prakse."
keywords: "OOP, objektno orijentisano programiranje, Dart, klase, nasleđivanje, polimorfizam, enkapsulacija, apstrakcija, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "03_oop"
article_series: "Programske paradigme"
article_number: 3
reading_time: "5 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_3_oop/"
---

🌐 [English](../03_oop.md) \| **Srpski**

# Serija Programske paradigme – članak 3: Objektno orijentisano programiranje (OOP)

**⏱️ Čitanje: 5 minuta**

**Navigacija kroz seriju:** [← Imperativno programiranje](paradigme_2_imperativno.md) | članak 3 od 7 | Sledeći: [Funkcionalno programiranje →](paradigme_4_funkcionalno.md)

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Koncept](#koncept)
2. [Poređenje iz života](#poredjenje-iz-zivota)
3. [Primer u Dart-u](#primer-u-dartu)
4. [Dijagram hijerarhije klasa](#dijagram-hijerarhije-klasa)
5. [Osnovni principi OOP-a](#osnovni-principi-oop-a)

---

## Koncept {#koncept}

Objektno orijentisano programiranje organizuje kod oko objekata koji spajaju podatke (svojstva) i ponašanje (metode). Zasniva se na konceptima kao što su enkapsulacija, nasleđivanje i polimorfizam.

## Poređenje iz života {#poredjenje-iz-zivota}

Zamisli fabriku automobila. Svaki automobil je objekat koji ima:
- **Svojstva**: boju, model, brzinu, nivo goriva
- **Metode**: accelerate() (ubrzaj), brake() (koči), refuel() (sipaj gorivo)
- **Enkapsulaciju**: vozač ne mora da zna kako motor radi iznutra
- **Nasleđivanje**: SportsCar (sportski automobil) nasleđuje osobine klase Car, ali dodaje turbo
- **Polimorfizam**: i Car i Motorcycle mogu da izvrše move(), ali svako to radi na svoj način

## Primer u Dart-u {#primer-u-dartu}

```dart
// Osnovna klasa
class Vehicle {
  String brand;
  int speed;

  Vehicle(this.brand, this.speed);

  void move() {
    print('$brand se kreće brzinom $speed km/h');
  }

  void stop() {
    speed = 0;
    print('$brand je stao');
  }
}

// Nasleđivanje
class Car extends Vehicle {
  int numberOfDoors;

  Car(String brand, int speed, this.numberOfDoors) : super(brand, speed);

  // Redefinisanje metode (polimorfizam)
  @override
  void move() {
    print('Automobil $brand sa $numberOfDoors vrata vozi brzinom $speed km/h');
  }

  void honk() {
    print('Bip bip!');
  }
}

class Motorcycle extends Vehicle {
  bool hasSidecar;

  Motorcycle(String brand, int speed, this.hasSidecar) : super(brand, speed);

  @override
  void move() {
    String sidecarInfo = hasSidecar ? 'sa prikolicom' : 'bez prikolice';
    print('Motor $brand $sidecarInfo vozi brzinom $speed km/h');
  }
}

void main() {
  Car myCar = Car('Toyota', 80, 4);
  Motorcycle myBike = Motorcycle('Harley', 100, false);

  myCar.move();      // Automobil Toyota sa 4 vrata vozi brzinom 80 km/h
  myCar.honk();      // Bip bip!
  myBike.move();     // Motor Harley bez prikolice vozi brzinom 100 km/h

  // Polimorfizam na delu
  List<Vehicle> vehicles = [myCar, myBike];
  for (var vehicle in vehicles) {
    vehicle.move();  // Svaki objekat poziva svoju verziju move()
  }
}
```

## Dijagram hijerarhije klasa {#dijagram-hijerarhije-klasa}

```
╔═══════════════════════════════════════════════════════════════╗
║              HIJERARHIJA KLASA U OOP-u                        ║
╚═══════════════════════════════════════════════════════════════╝

                    ┌─────────────────────────┐
                    │    Vehicle              │
                    │  (roditeljska klasa)    │
                    ╞═════════════════════════╡
                    │ SVOJSTVA:               │
                    │   • brand: String       │
                    │   • speed: int          │
                    ╞═════════════════════════╡
                    │ METODE:                 │
                    │   • move(): void        │
                    │   • stop(): void        │
                    └───────────┬─────────────┘
                                │
                    ┌───────────┴───────────┐
                    │    NASLEĐIVANJE         │
                    │      (extends)          │
                    └───────────┬───────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
        ┌───────▼──────────┐          ┌────────▼─────────┐
        │   Car            │          │  Motorcycle      │
        │  (potklasa)      │          │  (potklasa)      │
        ╞══════════════════╡          ╞══════════════════╡
        │ SVOJSTVA:        │          │ SVOJSTVA:        │
        │  • numberOfDoors │          │  • hasSidecar    │
        ╞══════════════════╡          ╞══════════════════╡
        │ METODE:          │          │ METODE:          │
        │  • move()        │          │  • move()        │
        │  • honk()        │          └──────────────────┘
        └──────────────────┘

   = Polimorfizam: isto ime metode, različita implementacija
```

## Osnovni principi OOP-a {#osnovni-principi-oop-a}

```
╔═══════════════════════════════════════════════════════════════╗
║                ČETIRI STUBA OOP-a                             ║
╚═══════════════════════════════════════════════════════════════╝

┏━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ 1. ENKAPSULACIJA       ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━┛
   ┌─────────────────────┐
│   ┌─────────────┐      │  Spaja podatke i metode
   │   │ Privatni    │   │  Skriva unutrašnje detalje
   │   │   podaci    │   │  Pokazuje samo ono što treba
│   └──────┬──────┘      │
   │          │          │
│   ┌──────▼──────┐      │
   │   │ Javne       │   │
   │   │   metode    │   │  ← Pristup spolja
│   └─────────────┘      │
   └─────────────────────┘

┏━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ 2. NASLEĐIVANJE        ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━┛
        Roditeljska klasa
        ↓ (DNK se prenosi)
        ├──► Potklasa 1 (nasleđuje svojstva)
        │
        └──► Potklasa 2 (nasleđuje svojstva)

┏━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ 3. POLIMORFIZAM        ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━┛
   Isti interfejs → različite implementacije

   vehicle.move()
        ├─► Car.move()        → "Vozi..."
        └─► Motorcycle.move() → "Vozi motor..."

┏━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ 4. APSTRAKCIJA         ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━┛
   Korisnik:   drive()
              ↓ (jednostavan interfejs)
   Skriveno:  motor
              menjač
              ubrizgavanje goriva
              unutrašnja mehanika
```

Objektno orijentisano programiranje je odlično za modelovanje složenih sistema sa mnogo međusobno povezanih delova. Kad se kod organizuje oko objekata koji predstavljaju stvarne entitete, velike baze koda se lakše održavaju, delovi se lakše ponovo koriste i kod je razumljiviji.

---

## Dodatno čitanje

**Objektno orijentisano programiranje:**
- [Object-Oriented Programming in Dart](https://dart.dev/guides/language/language-tour#classes) – zvanična dokumentacija
- [Design Patterns](https://refactoring.guru/design-patterns) – objašnjeni „Gang of Four“ obrasci
- [SOLID Principles](https://www.digitalocean.com/community/conceptual_articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) – dobre prakse u OOP-u

**OOP mogućnosti u Dart-u:**
- [Mixins in Dart](https://dart.dev/guides/language/language-tour#adding-features-to-a-class-mixins) – tehnika za ponovnu upotrebu koda
- [Extension Methods](https://dart.dev/guides/language/extension-methods) – proširivanje postojećih klasa

**Knjige:**
- [Head First Design Patterns](https://www.oreilly.com/library/view/head-first-design/0596007124/) – pristup prilagođen početnicima
- [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) – Robert C. Martin

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Imperativno programiranje](paradigme_2_imperativno.md) | članak 3 od 7 | Sledeći: [Funkcionalno programiranje →](paradigme_4_funkcionalno.md)

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- **Članak 3: Objektno orijentisano programiranje (OOP)** (ovaj članak)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- [Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse](paradigme_7_rezime.md)
