---
title: "Kako izabrati pravu paradigmu | Programske paradigme"
description: "Kako izabrati programsku paradigmu: poređenje imperativnog, OOP, funkcionalnog i deklarativnog pristupa, stablo odlučivanja i primeri iz prakse."
keywords: "poređenje programskih paradigmi, više paradigmi, softverska arhitektura, dobre prakse, Dart, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "07_summary"
article_series: "Programske paradigme"
article_number: 7
reading_time: "10 minuta"
canonical_url: "https://projekt.github.io/articles/sr/paradigme_7_rezime/"
---

🌐 [English](../07_summary.md) \| **Srpski**

# Serija Programske paradigme – članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse

**⏱️ Čitanje: 10 minuta**

**Navigacija kroz seriju:** [← Proceduralno programiranje](paradigme_6_proceduralno.md) | članak 7 od 7

---

**O ovoj seriji**

Ova serija članaka je moj put učenja osnovnih programerskih koncepata i njihove primene u jeziku Dart. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju slične teme.

---

## Sadržaj

1. [Poređenje paradigmi: isti problem, različiti pristupi](#poredjenje-paradigmi)
2. [Programiranje u više paradigmi u Dart-u](#vise-paradigmi-u-dartu)
3. [Kako izabrati pravu paradigmu](#kako-izabrati-pravu-paradigmu)
4. [Dobre prakse za rad u više paradigmi](#dobre-prakse)
5. [Zaključak](#zakljucak)

---

## Poređenje paradigmi: isti problem, različiti pristupi {#poredjenje-paradigmi}

Rešimo isti problem u različitim paradigmama da vidimo po čemu se razlikuju.

**Problem**: iz liste proizvoda izdvoji one jeftinije od 50 $ i izračunaj njihovu ukupnu cenu.

### Vizuelno poređenje

```
╔═══════════════════════════════════════════════════════════════╗
║          ISTI PROBLEM, 3 RAZLIČITA REŠENJA                    ║
╚═══════════════════════════════════════════════════════════════╝

Problem: nađi proizvode jeftinije od $50 i saberi im cene

Ulaz: [Book:$25, Laptop:$850, Mouse:$15, Keyboard:$45, Monitor:$200]

╔═══════════════════════════════════════════════════════════════╗
║            IMPERATIVNI PRISTUP                                ║
╠═══════════════════════════════════════════════════════════════╣
║ Korak 1: napravi praznu listu                                 ║
║ Korak 2: napravi promenljivu za zbir = 0                      ║
║ Korak 3: prođi kroz proizvode                                 ║
║   └─► Ako je cena < 50                                        ║
║       ├─► dodaj u listu                                       ║
║       └─► dodaj cenu na zbir                                  ║
║                                                               ║
║ Fokus: KAKO to uraditi (eksplicitna kontrola)                 ║
║ Redova koda: ~10                                              ║
║ Kontrola: (najveća – ti kontrolišeš sve)                      ║
║ Čitljivost: (srednja – logiku treba pratiti)                  ║
╚═══════════════════════════════════════════════════════════════╝

╔═══════════════════════════════════════════════════════════════╗
║         OBJEKTNO ORIJENTISANI PRISTUP                         ║
╠═══════════════════════════════════════════════════════════════╣
║ Klasa Product sa:                                             ║
║   • svojstvima: name, price                                   ║
║   • metodom: isAffordable() ✓                                 ║
║                                                               ║
║ Klasa ShoppingCart sa:                                        ║
║   • metodom: getAffordableProducts()                          ║
║   • metodom: calculateTotal()                                 ║
║                                                               ║
║ Fokus: OBJEKTI i njihovo ponašanje                            ║
║ Redova koda: ~25 (ali se lako ponovo koristi!)                ║
║ Kontrola: (srednja – logika je enkapsulirana)                 ║
║ Čitljivost: (visoka – kod sam sebe objašnjava)                ║
║ Ponovna upotreba: (odlična!)                                  ║
╚═══════════════════════════════════════════════════════════════╝

╔═══════════════════════════════════════════════════════════════╗
║           FUNKCIONALNI PRISTUP                                ║
╠═══════════════════════════════════════════════════════════════╣
║ products                                                      ║
║   .where(price < 50)      ← filtriraj                         ║
║   .map(get price)         ← transformiši                      ║
║   .reduce(sum)            ← saberi                            ║
║                                                               ║
║ Fokus: tok TRANSFORMACIJA                                     ║
║ Redova koda: ~3 (najkraće!)                                   ║
║ Kontrola: (mala – deklarativni stil)                          ║
║ Čitljivost: (odlična – namera je jasna)                       ║
║ Testiranje: (savršeno – čiste funkcije)                       ║
╚═══════════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────────────────────────┐
│                    IZLAZ (svi pristupi)                       │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  Povoljni proizvodi:                                          │
│     • Book: $25                                               │
│     • Mouse: $15                                              │
│     • Keyboard: $45                                           │
│                                                               │
│  Ukupno: $85                                                  │
│                                                               │
└───────────────────────────────────────────────────────────────┘

Pobednik zavisi od konteksta:
  • Treba ti brzina? → imperativno
  • Praviš sistem? → OOP
  • Obrađuješ podatke? → funkcionalno
```

### Imperativni pristup

```dart
void imperativeExample() {
  List<Map<String, dynamic>> products = [
    {'name': 'Book', 'price': 25.0},
    {'name': 'Laptop', 'price': 850.0},
    {'name': 'Mouse', 'price': 15.0},
    {'name': 'Keyboard', 'price': 45.0},
    {'name': 'Monitor', 'price': 200.0},
  ];

  // Uputstva korak po korak
  List<Map<String, dynamic>> affordableProducts = [];
  double totalPrice = 0.0;

  for (int i = 0; i < products.length; i++) {
    if (products[i]['price'] < 50) {
      affordableProducts.add(products[i]);
      totalPrice += products[i]['price'];
    }
  }

  print('Povoljni proizvodi: $affordableProducts');
  print('Ukupno: \$${totalPrice}');
}
```

### Objektno orijentisani pristup

```dart
class Product {
  String name;
  double price;

  Product(this.name, this.price);

  bool isAffordable() => price < 50;

  @override
  String toString() => '$name (\$$price)';
}

class ShoppingCart {
  List<Product> products = [];

  void addProduct(Product product) {
    products.add(product);
  }

  List<Product> getAffordableProducts() {
    return products.where((p) => p.isAffordable()).toList();
  }

  double calculateTotal(List<Product> items) {
    return items.fold(0.0, (sum, product) => sum + product.price);
  }
}

void ooExample() {
  ShoppingCart cart = ShoppingCart();
  cart.addProduct(Product('Book', 25.0));
  cart.addProduct(Product('Laptop', 850.0));
  cart.addProduct(Product('Mouse', 15.0));
  cart.addProduct(Product('Keyboard', 45.0));
  cart.addProduct(Product('Monitor', 200.0));

  List<Product> affordable = cart.getAffordableProducts();
  double total = cart.calculateTotal(affordable);

  print('Povoljni proizvodi: $affordable');
  print('Ukupno: \$${total}');
}
```

### Funkcionalni pristup

```dart
void functionalExample() {
  List<Map<String, dynamic>> products = [
    {'name': 'Book', 'price': 25.0},
    {'name': 'Laptop', 'price': 850.0},
    {'name': 'Mouse', 'price': 15.0},
    {'name': 'Keyboard', 'price': 45.0},
    {'name': 'Monitor', 'price': 200.0},
  ];

  // Funkcionalni tok
  var affordableProducts = products.where((p) => p['price'] < 50);
  var totalPrice = affordableProducts
      .map((p) => p['price'] as double)
      .reduce((a, b) => a + b);

  print('Povoljni proizvodi: ${affordableProducts.toList()}');
  print('Ukupno: \$${totalPrice}');
}
```

## Programiranje u više paradigmi u Dart-u {#vise-paradigmi-u-dartu}

Dart je jezik sa više paradigmi, što znači da podržava više stilova programiranja. Ta fleksibilnost ti dozvoljava da za svaku situaciju izabereš najbolji pristup.

```dart
// Kombinovanje paradigmi u Dart-u

// OOP: definiši klase
class Task {
  String title;
  bool isCompleted;
  int priority;

  Task(this.title, {this.isCompleted = false, this.priority = 1});

  void complete() {
    isCompleted = true;
  }
}

class TaskManager {
  List<Task> tasks = [];

  void addTask(Task task) {
    tasks.add(task);
  }

  // Funkcionalno: koristi funkcionalne metode
  List<Task> getHighPriorityTasks() {
    return tasks.where((task) => task.priority >= 3).toList();
  }

  List<Task> getPendingTasks() {
    return tasks.where((task) => !task.isCompleted).toList();
  }

  // Deklarativno: izrazi šta želimo
  void displayTaskSummary() {
    var pending = tasks.where((t) => !t.isCompleted).length;
    var completed = tasks.where((t) => t.isCompleted).length;

    print('Pregled zadataka:');
    print('Na čekanju: $pending');
    print('Završeno: $completed');
  }
}

void main() {
  TaskManager manager = TaskManager();

  // Imperativno: pravljenje zadataka korak po korak
  manager.addTask(Task('Napiši članak', priority: 3));
  manager.addTask(Task('Pregledaj kod', priority: 2));
  manager.addTask(Task('Pusti aplikaciju', priority: 4));
  manager.addTask(Task('Sastanak tima', priority: 1));

  // Neke zadatke završi imperativno
  manager.tasks[0].complete();
  manager.tasks[3].complete();

  // Funkcionalni pristup za filtriranje
  print('Zadaci visokog prioriteta:');
  manager.getHighPriorityTasks().forEach((task) {
    print('- ${task.title} (prioritet: ${task.priority})');
  });

  print('\n');
  manager.displayTaskSummary();
}
```

### Prednosti Dart-a kao jezika sa više paradigmi

```
              ┌──────────────────────┐
              │      DART            │
              │  jezik sa više       │
              │     paradigmi        │
              └──────────┬───────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│     OOP      │  │ FUNKCIONALNO │  │ DEKLARATIVNO │
├──────────────┤  ├──────────────┤  ├──────────────┤
│• Klase       │  │• map()       │  │• Flutter     │
│• Nasleđivanje│  │• filter()    │  │  widgeti     │
│• Interfejsi  │  │• reduce()    │  │• UI builderi │
│• Mixini      │  │• fold()      │  │              │
│• Apstraktne  │  │• where()     │  │              │
└──────────────┘  └──────────────┘  └──────────────┘

U Dart-u sve radi zajedno bez problema!
```

## Kako izabrati pravu paradigmu {#kako-izabrati-pravu-paradigmu}

### Stablo odlučivanja: koju paradigmu koristiti?

```
╔═══════════════════════════════════════════════════════════════╗
║        STABLO ODLUČIVANJA ZA PARADIGMU                        ║
║        „Koji pristup da koristim?“                            ║
╚═══════════════════════════════════════════════════════════════╝

                    Početak: analiziraj problem
                              │
                              ▼
                  ┌───────────────────────┐
                  │ Da li je u pitanju UI?│
                  │    (forme, rasporedi, │
                  │     komponente)       │
                  └───────┬───────────────┘
                      DA  │  NE
                  ┌───────┴──────┐
                  ▼              ▼
           ┌──────────┐    ┌─────────────────────┐
           │DEKLARATIV│    │ Složen sistem sa    │
           │          │    │ mnogo entiteta?     │
           │• Flutter │    │ (korisnici, artikli,│
           │• HTML/CSS│    │  porudžbine...)     │
           └──────────┘    └──────┬──────────────┘
                                DA │  NE
                            ┌──────┴──────┐
                            ▼             ▼
                    ┌────────────┐  ┌──────────────────┐
                    │ OOP        │  │ Obrada ili       │
                    │            │  │ transformacija?  │
                    │• Modeluje  │  │ (filter, map,    │
                    │  entitete  │  │  sabiranje)      │
                    │• Višekrat- │  └────┬─────────────┘
                    │  ne klase  │    DA │  NE
                    └────────────┘  ┌────┴──────┐
                                    ▼           ▼
                              ┌──────────┐  ┌────────────┐
                              │FUNKCIONAL│  │ Jednostavan│
                              │          │  │ uzastopni  │
                              │• Čiste   │  │ zadatak?   │
                              │  funkcije│  └─────┬──────┘
                              │• Tokovi  │     DA │  NE
                              └──────────┘  ┌─────┴──────┐
                                            ▼            ▼
                                     ┌──────────┐  ┌──────────┐
                                     │PROCEDURAL│  │IMPERATIV │
                                     │          │  │          │
                                     │• Ponovne │  │• Ekspl.  │
                                     │  rutine  │  │  kontrola│
                                     └──────────┘  └──────────┘

Legenda: deklarativno | OOP | funkcionalno | proceduralno | imperativno
```

### Kada koristiti koju paradigmu

**Objektno orijentisano programiranje:**
- Pravljenje složenih sistema sa mnogo međusobno povezanih delova
- Kad treba modelovati stvarne entitete
- Kad je korisna ponovna upotreba koda kroz nasleđivanje
- Primeri: razvoj igara, GUI aplikacije, simulacije

**Funkcionalno programiranje:**
- Tokovi za transformaciju i obradu podataka
- Kad su nepromenljivost i predvidljivost važni
- Konkurentna ili paralelna obrada
- Primeri: analiza podataka, obrada tokova (stream), finansijski proračuni

**Imperativno / proceduralno programiranje:**
- Jednostavne skripte i pomoćni alati
- Delovi kritični za performanse gde treba eksplicitna kontrola
- Kad je algoritam po prirodi uzastopan
- Primeri: sistemske skripte, paketna (batch) obrada, implementacija algoritama

**Deklarativno programiranje:**
- Razvoj korisničkog interfejsa
- Upiti nad bazom
- Konfiguracija i podešavanje
- Primeri: Flutter UI, HTML/CSS, SQL upiti

### Primena u stvarnim projektima

```
Razvoj mobilne aplikacije
┌────────────────────────────────┐
│ UI sloj        → DEKLARATIVNO  │ (Flutter widgeti)
│ Poslovna logika → OOP          │ (klase i objekti)
│ Transformacije → FUNKCIONALNO  │ (map, filter, reduce)
│ Izmene stanja  → IMPERATIVNO   │ (eksplicitne promene)
└────────────────────────────────┘

Tok obrade u data science-u
┌────────────────────────────────┐
│ Učitavanje    → PROCEDURALNO   │ (korak po korak)
│ Čišćenje      → FUNKCIONALNO   │ (transformacije)
│ Analiza       → FUNKCIONALNO   │ (tokovi)
│ Vizuelizacija → DEKLARATIVNO   │ (podešavanja grafikona)
└────────────────────────────────┘

Razvoj igara
┌────────────────────────────────┐
│ Entiteti igre  → OOP           │ (klase Player, Enemy)
│ Petlja igre   → IMPERATIVNO    │ (ažuriranje svakog frejma)
│ Ponašanje AI  → FUNKCIONALNO   │ (stabla odlučivanja)
│ UI meniji     → DEKLARATIVNO   │ (rasporedi menija)
└────────────────────────────────┘

Veb backend API
┌────────────────────────────────┐
│ Modeli        → OOP            │ (klase User, Product)
│ Rute          → DEKLARATIVNO   │ (definicije ruta)
│ Poslovna logika → FUNKCIONALNO │ (čiste funkcije)
│ Baza          → DEKLARATIVNO   │ (SQL upiti)
└────────────────────────────────┘
```

## Dobre prakse za rad u više paradigmi {#dobre-prakse}

1. **Biraj prema problemu**: ne teraj paradigmu na silu; neka te problem vodi
2. **Budi dosledan unutar modula**: mešanje paradigmi u istoj funkciji zbunjuje
3. **Kad god možeš, biraj nepromenljivost**: lakše je razumeti kod
4. **OOP za strukturu, funkcionalno za logiku**: kombinuj njihove prednosti
5. **Drži funkcije čistim kad god možeš**: čiste funkcije se lakše testiraju i debaguju
6. **Dokumentuj izbor paradigme**: pomozi drugima da razumeju tvoj pristup

### Smernice

```
RADI:
┌─────────────────────────────────────────────────────┐
│ • OOP koristi za modelovanje domena (User, Product) │
│ • Funkcionalne metode koristi za transformacije     │
│ • Deklarativni stil koristi za UI                   │
│ • Funkcije neka budu male i fokusirane              │
│ • Paradigmu biraj prema domenu problema             │
└─────────────────────────────────────────────────────┘

NE RADI:
┌─────────────────────────────────────────────────────┐
│ • Ne mešaj paradigme unutar jedne funkcije          │
│ • Ne teraj OOP kad bi obične funkcije bile dovoljne │
│ • Ne pravi sve promenljivim u funkcionalnom kodu    │
│ • Ne pravi nepotrebne hijerarhije klasa             │
│ • Ne koristi imperativni stil za pravljenje UI-ja   │
└─────────────────────────────────────────────────────┘
```

### Kako organizovati kod

```
Struktura projekta sa više paradigmi:

lib/
├── models/              (OOP)
│   ├── user.dart       ← klase sa svojstvima/metodama
│   └── product.dart
│
├── utils/              (funkcionalno)
│   ├── validators.dart ← čiste funkcije
│   └── formatters.dart
│
├── services/           (mešovito)
│   ├── api_service.dart     ← OOP struktura
│   └── data_processor.dart  ← funkcionalna logika
│
├── ui/                 (deklarativno)
│   ├── screens/        ← Flutter widgeti
│   └── components/
│
└── main.dart           (ulazna tačka)

Svaki sloj koristi paradigmu koja mu najbolje odgovara!
```

## Zaključak {#zakljucak}

Programske paradigme nisu suprotstavljene filozofije, već alati koji se dopunjuju u tvom programerskom priboru. Moderni jezici kao što je Dart podržavaju više paradigmi, pa za svaki izazov možeš da izabereš najpogodniji pristup.

Kao što zanatliji trebaju različiti alati za različite poslove, dobar programer zna kada da koristi objektno orijentisani dizajn za strukturu, funkcionalno programiranje za transformaciju podataka, imperativno programiranje za preciznu kontrolu i deklarativno programiranje za jasnoću.

Ključ majstorstva nije u tome da izabereš jednu paradigmu umesto ostalih, već da razumeš prednosti svake i znaš kada da je primeniš. Dok napreduješ kao programer, eksperimentiši sa različitim paradigmama, uočavaj obrasce u dobrom kodu i razvij osećaj za to koji pristup najbolje odgovara tvojim potrebama.

Zapamti: najbolji kod nije onaj koji kruto prati jednu paradigmu, već onaj koji je jasan, lak za održavanje i uspešno rešava problem pravom kombinacijom pristupa.

---

## Dodatno čitanje

**Programiranje u više paradigmi:**
- [Dart Language Overview](https://dart.dev/overview) – kako Dart podržava više paradigmi
- [Programming Paradigms for Dummies](https://www.info.ucl.ac.be/~pvr/paradigmsDIAGRAMeng108.pdf) – sveobuhvatno poređenje

**Softverska arhitektura:**
- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) – obavezno štivo
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) – Robert C. Martin
- [Software Design Patterns](https://refactoring.guru/design-patterns/catalog) – praktični obrasci

**Dart i Flutter:**
- [Flutter Architecture Samples](https://github.com/brianegan/flutter_architecture_samples) – različiti pristupi
- [Effective Dart: Style](https://dart.dev/guides/language/effective-dart/style) – Dart konvencije
- [Flutter Best Practices](https://docs.flutter.dev/perf/best-practices) – performanse i organizacija

**Napredne teme:**
- [Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html) – strateški dizajn
- [Reactive Programming](https://www.reactivemanifesto.org/) – moderna paradigma
- [Event-Driven Architecture](https://martinfowler.com/articles/201701-event-driven.html) – dizajn sistema

**Zajednica i vežbanje:**
- [Exercism Dart Track](https://exercism.org/tracks/dart) – zadaci za vežbu uz mentore
- [Dart Academy](https://dart.academy/) – uputstva i članci
- [Flutter Community](https://flutter.dev/community) – uključi se

**Knjige:**
- [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.oreilly.com/library/view/design-patterns-elements/0201633612/) – „Gang of Four“
- [Structure and Interpretation of Computer Programs](https://mitpress.mit.edu/sites/default/files/sicp/index.html) – SICP (besplatno na internetu)
- [Programming Language Pragmatics](https://www.cs.rochester.edu/~scott/pragmatics/) – akademski pogled

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Navigacija kroz seriju:** [← Proceduralno programiranje](paradigme_6_proceduralno.md) | članak 7 od 7

**Ostali članci u seriji:**
- [Članak 1: Šta su programske paradigme?](paradigme_1_sta_su_paradigme.md)
- [Članak 2: Imperativno programiranje](paradigme_2_imperativno.md)
- [Članak 3: Objektno orijentisano programiranje (OOP)](paradigme_3_oop.md)
- [Članak 4: Funkcionalno programiranje](paradigme_4_funkcionalno.md)
- [Članak 5: Deklarativno programiranje](paradigme_5_deklarativno.md)
- [Članak 6: Proceduralno programiranje](paradigme_6_proceduralno.md)
- **Članak 7: Kako izabrati pravu paradigmu – rezime i dobre prakse** (ovaj članak)
