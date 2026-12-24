---
title: "Sound null safety u Dart-u | Kompletan vodič sa primerima"
description: "Vodič kroz null safety u Dart-u: non-nullable tipovi, analiza toka, unapređenje tipa, migracija i primena u praksi. Pouzdanije Flutter aplikacije."
keywords: "Dart null safety, sound null safety, Flutter null safety, Dart programiranje, migracija na null safety, nullable tipovi, non-nullable, srpski"
author: "Srđan Ljuština"
date: "2024-11-26"
lang: "sr-Latn"
translation_key: "dart_null_safety_FINAL_with_TOC"
reading_time: "20 minuta"
canonical_url: "https://projekt.github.io/articles/sr/dart_null_safety/"
---

🌐 [English](../dart_null_safety_FINAL_with_TOC.md) \| **Srpski**

# Sound null safety u Dart-u: kako praviti pouzdane i brze aplikacije

**⏱️ Detaljno čitanje: 20 minuta**

Sveobuhvatan vodič sa dijagramima i primerima iz prakse

---

**O ovom članku**

Ovaj članak je moj put učenja i primene sistema sound null safety u Dart-u. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji istražuju ovu mogućnost jezika koja menja način pisanja koda.

---

## Sadržaj

1. [Ukratko](#ukratko)
   - [Pregled](#pregled)
   - [Glavne poruke](#glavne-poruke)
   - [Šta ćeš naučiti](#sta-ces-nauciti)
   - [Dijagrami u članku](#dijagrami-u-clanku)
   - [Kome je namenjen](#kome-je-namenjen)
2. [Sažetak](#sazetak)
3. [Uvod](#uvod)
4. [Problem null referenci](#problem-null-referenci)
   - [Tradicionalni pristup](#tradicionalni-pristup)
   - [Posledice u praksi](#posledice-u-praksi)
5. [Osnovni principi sound null safety](#osnovni-principi)
   - [Princip 1: podrazumevano ne može biti null](#princip-1)
   - [Princip 2: potpuna pouzdanost (soundness)](#princip-2)
6. [Osnovna sintaksa i operatori](#sintaksa-i-operatori)
   - [Deklaracija nullable tipa](#nullable-tip)
   - [Operator null assertion (!)](#operator-null-assertion)
   - [Operator ?? (null-coalescing)](#operator-null-coalescing)
   - [Ključna reč late](#kljucna-rec-late)
7. [Analiza toka i unapređenje tipa](#analiza-toka)
   - [Automatsko unapređenje tipa](#automatsko-unapredjenje-tipa)
   - [Pametna provera na null](#pametna-provera)
8. [Primeri iz prakse](#primeri-iz-prakse)
   - [Primer 1: korpa u internet prodavnici](#primer-1)
   - [Primer 2: sistem za prijavu korisnika](#primer-2)
   - [Primer 3: obrada odgovora API-ja](#primer-3)
9. [Dijagrami](#dijagrami)
   - [Dijagram 1: tok odlučivanja za null safety](#dijagram-1)
   - [Dijagram 2: pre i posle null safety](#dijagram-2)
   - [Dijagram 3: hijerarhija sistema tipova](#dijagram-3)
   - [Dijagram 4: analiza toka i kompajliranje](#dijagram-4)
   - [Pregledne tabele](#pregledne-tabele)
10. [Dobre prakse i obrasci dizajna](#dobre-prakse)
    - [Što manje koristi operator !](#sto-manje-operator-uzvicnik)
    - [Jasni ugovori API-ja](#jasni-ugovori-api-ja)
    - [Za podrazumevane vrednosti koristi ??](#podrazumevane-vrednosti)
    - [Granične slučajeve obradi eksplicitno](#granicni-slucajevi)
11. [Strategija migracije](#strategija-migracije)
    - [Postupak migracije](#postupak-migracije)
    - [Česti izazovi pri migraciji](#izazovi-pri-migraciji)
12. [Optimizacija performansi](#optimizacija-performansi)
    - [Uklonjene provere u toku izvršavanja](#uklonjene-provere)
    - [Manji izvršni fajl](#manji-izvrsni-fajl)
13. [Zaključak](#zakljucak)
14. [Dodatno čitanje](#dodatno-citanje)

## Ukratko {#ukratko}

### Pregled {#pregled}

Ovaj vodič obrađuje sound null safety u Dart-u, mogućnost koja uklanja jedan od najskupljih problema u programiranju: greške zbog null referenci. Pošto se provere na null premeštaju iz vremena izvršavanja u vreme kompajliranja, Dart programerima daje jače garancije bezbednosti i primetno bolje performanse.

### Glavne poruke {#glavne-poruke}

-   **Podrazumevano nije null:** promenljive ne mogu biti null osim ako nisu eksplicitno označene sa '?', pa je kod podrazumevano bezbedniji

-   **Bezbednost u vreme kompajliranja:** greške sa null referencama hvataju se tokom razvoja, a ne u produkciji

-   **Bolje performanse:** bez provera na null u toku izvršavanja izvršni fajlovi su manji, a izvršavanje brže

-   **Analiza toka:** pametno unapređenje tipa (type promotion) automatski pretvara nullable tipove posle provere na null

-   **Primenljivo u praksi:** praktični primeri pokazuju null safety u internet prodaji, prijavi korisnika i radu sa API-jem

-   **Potpuna migracija:** Dart 3 zahteva potpun null safety, pa je migracija neophodna za savremeni razvoj

### Šta ćeš naučiti {#sta-ces-nauciti}

-   Istorijski kontekst i „grešku od milijardu dolara“ – null reference

-   Dva osnovna principa: podrazumevano nije null i potpuna pouzdanost

-   Osnovne operatore: ?, !, ?? i ključnu reč late

-   Kako analiza toka prati stanje promenljivih i unapređuje tipove

-   Tri kompletna primera iz prakse

-   Dobre prakse za dizajn API-ja bezbednih od null-a

-   Strategiju migracije postojećeg koda korak po korak

-   Tehnike optimizacije performansi koje koriste null safety

### Dijagrami u članku {#dijagrami-u-clanku}

Vodič sadrži četiri dijagrama:

1.  **Tok odlučivanja:** kompletan dijagram za izbor pravog pristupa null safety-ju

2.  **Pre i posle:** vizuelno poređenje tradicionalnog i savremenog rada sa null vrednostima

3.  **Hijerarhija tipova:** kompletna struktura sistema tipova sa putevima unapređenja

4.  **Postupak kompajliranja:** ceo tok od analize do optimizacije

### Kome je namenjen {#kome-je-namenjen}

-   Dart i Flutter programerima koji prelaze na null safety

-   Softverskim arhitektama koji projektuju pouzdane sisteme sa strogim tipovima

-   Tehničkim vođama koji vode projekte migracije na null safety

-   Studentima i predavačima koji uče dizajn savremenih programskih jezika

-   Svima koje zanima kako da iz svog koda izbace greške sa null referencama

---

## Sažetak {#sazetak}

Greške sa null referencama decenijama muče razvoj softvera i koštaju milijarde kroz vreme za otklanjanje grešaka i padove sistema. Dart ovaj osnovni problem rešava kroz sound null safety, osobinu sistema tipova koja potencijalne padove u toku izvršavanja pretvara u greške pri kompajliranju. Ovaj članak obrađuje principe, implementaciju i praktičnu primenu null safety sistema u Dart-u i daje programerima sveobuhvatna uputstva za pisanje pouzdanijeg koda.

# Uvod {#uvod}

Toni Hor (Tony Hoare) je 1965. uveo null referencu u programski jezik ALGOL. Decenijama kasnije nazvao ju je svojom „greškom od milijardu dolara“, priznajući bezbroj grešaka, ranjivosti i padova sistema koje je izazvala. Sound null safety u Dart-u je savremeno rešenje ovog istorijskog problema i iz korena menja način na koji programeri rade sa vrednostima koje možda ne postoje.

Null safety, uveden kao jedna od najvećih promena od verzije Dart 2.0 (stigao je u Dart 2.12), prebacuje teret sprečavanja grešaka sa null referencama iz vremena izvršavanja u vreme kompajliranja. Zahvaljujući tome greške se hvataju ranije u razvoju, aplikacije su pouzdanije, a kompajler može da optimizuje kod pa su i performanse bolje.

# Problem null referenci {#problem-null-referenci}

## Tradicionalni pristup {#tradicionalni-pristup}

Pre null safety-ja, poziv metode nad null objektom izazivao je grešku u toku izvršavanja. Pogledaj ovaj tradicionalni Dart kod:

```dart
String getUserName(User user) {
  return user.name.toUpperCase();
}
```

Ako je parametar user null, ovaj kod u toku izvršavanja baca NoSuchMethodError. Aplikacija pada, korisnik može da izgubi podatke, a iskustvo korišćenja je narušeno. Još gore, ove greške se često pojavljuju u produkciji, gde su najskuplje.

## Posledice u praksi {#posledice-u-praksi}

Zamisli mobilnu bankarsku aplikaciju koja obrađuje transakciju:

```dart
void processTransaction(Transaction txn) {
  double fee = txn.account.calculateFee();
  txn.account.deduct(fee);
  txn.complete();
}
```

Bez null safety-ja, ako račun transakcije postane null zbog greške u mreži ili utrkivanja niti (race condition), aplikacija pada usred transakcije. Sistem ostaje u nekonzistentnom stanju i korisniku može biti skinut novac a da transakcija nije završena. Ovakvi padovi narušavaju poverenje korisnika i zahtevaju složene mehanizme za oporavak od grešaka.

# Osnovni principi sound null safety {#osnovni-principi}

Null safety sistem u Dart-u počiva na dva osnovna principa koji zajedno uklanjaju greške sa null referencama:

## Princip 1: podrazumevano ne može biti null {#princip-1}

Svaka promenljiva u Dart-u je non-nullable (ne može biti null), osim ako nije eksplicitno označena drugačije. Ova odluka proizlazi iz istraživanja koje pokazuje da su vrednosti koje nisu null najčešći slučaj u stvarnim API-jima. Kad je non-nullable podrazumevano, Dart podstiče bezbednije obrasce koda.

```dart
// Non-nullable - ne može biti null
String name = 'John';
int age = 30;

// Nullable - eksplicitno označeno sa ?
String? middleName = null;
int? optionalAge = null;
```

Ovaj pristup tera programera da svesno odluči kada je null prihvatljiva vrednost. Namera koda postaje jasna, a slučajnih dodela null-a je manje.

## Princip 2: potpuna pouzdanost (soundness) {#princip-2}

Sistem tipova u Dart-u daje garanciju: ako promenljiva ima non-nullable tip, u toku izvršavanja nikada ne može biti null. Ta pouzdanost (soundness) omogućava snažne optimizacije, jer kompajler može potpuno da veruje deklaracijama tipova.

Prednosti pouzdanosti su:

-   Manji izvršni fajlovi, jer nema provera na null

-   Brže izvršavanje, jer se preskaču nepotrebne provere u toku izvršavanja

-   Zagarantovana bezbednost pri pozivu metoda nad non-nullable objektima

-   Bolji alati za programere zahvaljujući preciznim informacijama o tipovima

Ova garancija važi samo za kod koji je u potpunosti null-safe. Programi sa mešanim verzijama, koji sadrže stari kod bez null safety-ja, i dalje mogu imati greške sa null referencama.

# Osnovna sintaksa i operatori {#sintaksa-i-operatori}

Dart ima nekoliko jezičkih mogućnosti za efikasan rad sa null safety-jem. Razumevanje ovih alata je ključno za pisanje pouzdanog koda.

## Deklaracija nullable tipa {#nullable-tip}

Upitnik označava da promenljiva može da sadrži null. Tako nastaje unija tipova: osnovni tip ili tip Null.

```dart
int? nullableNumber;    // Može biti int ili null
String? optionalText;   // Može biti String ili null
User? currentUser;      // Može biti User ili null

// Bez ?, ovo bi bile greške pri kompajliranju
// (za globalne promenljive i polja; lokalne moraju biti dodeljene pre upotrebe):
// int number;    // Greška: mora biti inicijalizovano
// String text;   // Greška: mora biti inicijalizovano
```

## Operator null assertion (!) {#operator-null-assertion}

Uzvičnik uklanja nullable deo tipa i tvrdi da vrednost sigurno nije null. Koristi ga štedljivo i samo kad logički možeš da garantuješ da vrednost nije null.

```dart
String? getUserEmail() {
  return currentUser?.email;
}

void sendEmail() {
  // ! tvrdi da email nije null
  String email = getUserEmail()!;
  emailService.send(email);
}
```

**Upozorenje:** ako je vrednost u toku izvršavanja null, operator ! baca TypeError. Prečesta upotreba ovog operatora obično ukazuje na loš dizajn i smatra se „mirisom koda“ (code smell).

Bolji pristup, sa pravom proverom na null:

```dart
void sendEmail() {
  String? email = getUserEmail();
  if (email != null) {
    // email se automatski unapređuje u String
    emailService.send(email);
  } else {
    showError('Email adresa nije dostupna');
  }
}
```

## Operator ?? (null-coalescing) {#operator-null-coalescing}

Dvostruki upitnik elegantno proverava null i daje podrazumevanu vrednost. Vraća levi izraz, osim ako je on null – tada vraća desni.

```dart
String displayName = user.nickname ?? user.fullName ?? 'Gost';

// Isto što i:
// String displayName;
// if (user.nickname != null) {
//   displayName = user.nickname;
// } else if (user.fullName != null) {
//   displayName = user.fullName;
// } else {
//   displayName = 'Gost';
// }
```

Ovaj operator je bolji od ternarnog operatora jer jasno pokazuje nameru i levi izraz izračunava samo jednom, pa nema sporednih efekata od višestrukog izračunavanja.

## Ključna reč late {#kljucna-rec-late}

Modifikator late omogućava odloženu inicijalizaciju non-nullable promenljivih, za slučajeve kad odmah inicijalizovati nije moguće ili nije poželjno.

```dart
class DatabaseConnection {
  late Database db;

  Future<void> initialize() async {
    db = await Database.connect();
  }

  void query(String sql) {
    // db mora biti inicijalizovan pre upotrebe
    db.execute(sql);
  }
}
```

Ključna reč late radi na tri načina:

-   Bez inicijalizatora: odlaže inicijalizaciju i ubacuje provere u toku izvršavanja (ako se pročita pre dodele, baca LateInitializationError)

-   Sa inicijalizatorom: inicijalizacija postaje lenja – izvršava se tek pri prvom pristupu

-   Sa final: dozvoljava jednu dodelu nepromenljive vrednosti u toku izvršavanja

Koristi late kao poslednje rešenje, kad možeš da garantuješ da je promenljiva inicijalizovana pre pristupa. Izbegavaj ga ako treba da proveravaš da li je inicijalizovana – tada je bolji nullable tip.

# Analiza toka i unapređenje tipa {#analiza-toka}

Dart kompajler radi naprednu analizu toka izvršavanja (flow analysis) i prati stanje promenljivih kroz kod. Ova analiza automatski unapređuje nullable tipove u non-nullable kad može da dokaže da je to bezbedno.

## Automatsko unapređenje tipa {#automatsko-unapredjenje-tipa}

Kad proveriš da nullable promenljiva nije null, Dart je u tom opsegu unapređuje (promotes) u njen non-nullable tip:

```dart
void processUser(String? name) {
  if (name != null) {
    // U ovom bloku name je unapređen u String
    print(name.toUpperCase());
    print(name.length);
  }
}
```

Unapređenje radi za lokalne promenljive, parametre i, od verzije Dart 3.2, za privatna final polja. Kompajler prati sve putanje kroz kod da bi bio siguran da promenljiva ne može biti null na mestu upotrebe.

## Pametna provera na null {#pametna-provera}

Analiza toka prepoznaje suvišne provere na null i daje upozorenja:

```dart
void example(String? input) {
  if (input != null) {
    // Upozorenje: nepotrebna provera na null
    String? result = input?.toUpperCase();

    // Ispravno: input je već unapređen
    String result = input.toUpperCase();
  }
}
```

Ova pametna analiza ispravnost proverenu u toku izvršavanja pretvara u ispravnost koja se dokazuje statički, pa većina postojećeg Dart koda koji proverava null radi bez problema i pod null safety-jem.

# Primeri iz prakse {#primeri-iz-prakse}

Teorija null safety-ja je važna, ali primena u realnim scenarijima pokazuje njegovu praktičnu vrednost.

## Primer 1: korpa u internet prodavnici {#primer-1}

Aplikacija za kupovinu preko interneta mora bezbedno da radi sa raznim opcionim podacima:

```dart
class ShoppingCart {
  List<Product> items = [];
  String? promoCode;
  Address? shippingAddress;

  double calculateTotal() {
    double subtotal = items.fold(0, (sum, item) => sum + item.price);

    // Primeni popust ako postoji promo kod
    double discount = promoCode != null
        ? calculateDiscount(promoCode, subtotal)
        : 0;

    // Dodaj dostavu prema adresi
    double shipping = shippingAddress?.country == 'US' ? 5.99 : 12.99;

    return subtotal - discount + shipping;
  }

  String getDeliveryMessage() {
    return shippingAddress != null
        ? 'Dostava na adresu ${shippingAddress.street}'
        : 'Dodaj adresu za dostavu';
  }
}
```

Ovaj dizajn čini opcione podatke eksplicitnim. Kompajler sprečava pristup nullable svojstvima bez provere i tako uklanja čitave klase grešaka u kojima adresa ili promo kod koji nedostaju izazivaju pad.

Napomena: polja klase (promoCode, shippingAddress) nisu lokalne promenljive, pa ih Dart ne unapređuje automatski. U pravom kodu ih prvo prepiši u lokalnu promenljivu (`final code = promoCode;`), kao u sledećem primeru.

## Primer 2: sistem za prijavu korisnika {#primer-2}

Sistemi za prijavu (autentifikaciju) često rade sa opcionim stanjem korisnika:

```dart
class AuthenticationService {
  User? _currentUser;

  bool get isAuthenticated => _currentUser != null;

  User get currentUser {
    final user = _currentUser;
    if (user == null) {
      throw StateError('Nema prijavljenog korisnika');
    }
    return user;
  }

  Future<void> login(String email, String password) async {
    final user = await authApi.authenticate(email, password);
    _currentUser = user;
  }

  void logout() {
    _currentUser = null;
  }

  String getUserDisplayName() {
    return _currentUser?.fullName ?? 'Gost';
  }
}
```

Nullable polje _currentUser čini stanje prijave eksplicitnim. Getter daje bezbedan pristup i baca jasnu grešku kad se pogrešno koristi, a getUserDisplayName lepo obrađuje neprijavljenog korisnika podrazumevanom vrednošću.

## Primer 3: obrada odgovora API-ja {#primer-3}

Mrežni API-ji često vraćaju delimične ili opcione podatke:

```dart
class UserProfile {
  final String id;
  final String username;
  final String? bio;          // Opciona biografija
  final String? avatarUrl;    // Opciona slika profila
  final DateTime? lastActive; // Možda nije dostupno

  UserProfile({
    required this.id,
    required this.username,
    this.bio,
    this.avatarUrl,
    this.lastActive,
  });

  String getDisplayBio() {
    return bio ?? 'Biografija nije dostupna';
  }

  String getActivityStatus() {
    final lastSeen = lastActive;
    if (lastSeen == null) return 'Aktivnost nepoznata';

    final difference = DateTime.now().difference(lastSeen);
    if (difference.inMinutes < 5) return 'Aktivan sada';
    if (difference.inHours < 1) return 'Nedavno aktivan';
    return 'Poslednji put viđen pre ${difference.inDays} dana';
  }
}
```

Ovaj obrazac jasno dokumentuje koja polja su opciona u ugovoru API-ja. Sistem tipova obezbeđuje da svaki pristup opcionim podacima ima odgovarajuću obradu null-a, pa nema pada kad API vrati nepotpun profil.

# Dijagrami {#dijagrami}

Sledeći dijagrami prikazuju ključne pojmove null safety sistema u Dart-u.

## Dijagram 1: tok odlučivanja za null safety {#dijagram-1}

Sledeći dijagram prikazuje kako se donose odluke pri radu sa null safety sistemom u Dart-u:

```
╔═══════════════════════════════════════════════════════════════╗
║          🎯 TOK ODLUČIVANJA ZA NULL SAFETY 🎯                ║
╚═══════════════════════════════════════════════════════════════╝

                       POČETAK
                          │
                          ▼
                ┌─────────────────────┐
                │ ❓ Može li vrednost │
                │    da ne postoji?   │
                └──────────┬──────────┘
                           │
                 ┌─────────┴─────────┐
                 │                   │
              NE │                   │ DA
                 │                   │
                 ▼                   ▼
        ┌────────────────┐   ┌─────────────────┐
        │ ✅ Koristi     │   │ ⚠️ Koristi      │
        │    non-        │   │    nullable     │
        │    nullable    │   │    tip          │
        │    (String)    │   └────────┬────────┘
        └────────┬───────┘            │
                 │                    │
                 │              ┌─────┴─────┐
                 │              │           │
                 │              ▼           ▼
                 │     ┌─────────────┐  ┌──────────────┐
                 │     │ ❓ Treba    │  │ ❓ Odložena  │
                 │     │ odmah       │  │ inicijal.?   │
                 │     │ pristup?    │  └──────┬───────┘
                 │     └──────┬──────┘         │
                 │            │               DA│
                 │      ┌─────┴─────┐          │
                 │      │           │          ▼
                 │     DA│           │NE   ┌────────────┐
                 │      │           │     │ ✅ Koristi │
                 │      ▼           ▼     │    late    │
                 │  ┌────────┐  ┌──────┐ │            │
                 │  │Bezbed. │  │Treba │ └────────────┘
                 │  │provera?│  │podraz.│
                 │  └───┬────┘  └───┬──┘
                 │     DA│        DA  │
                 │      │           │
                 │      ▼           ▼
                 │  ┌────────┐  ┌──────────┐
                 │  │✅ if   │  │✅ ??     │
                 │  │provera │  │operator  │
                 │  │na null │  │sa podraz.│
                 │  │+ unapr. │ │vrednošću │
                 │  └────────┘  └──────────┘
                 │
                 ▼
        ┌────────────────┐
        │ ⚠️ OPREZ:      │
        │ ! koristi samo │
        │ kad si 100%    │
        │ siguran da nije│
        │ null           │
        └────────────────┘

Legenda:
  ✅ = bezbedno, preporučeno (provera pri kompajliranju)
  ⚠️ = koristi oprezno (traži pažljivo razmatranje)
  ❓ = tačka odluke
```

Ovaj dijagram pokazuje kako da izabereš pristup prema tome da li vrednost može da ne postoji i kako joj pristupaš. Bezbedne putanje su označene sa ✅, a pristupi koji traže dodatni oprez sa ⚠️.

## Dijagram 2: pre i posle null safety {#dijagram-2}

Ovo poređenje pokazuje suštinsku razliku između tradicionalnog rada sa null vrednostima i pristupa koji donosi null safety u Dart-u:

```
╔═══════════════════════════════════════════════════════════════════════════════════╗
║                    🔴 PRE NULL SAFETY-JA i ✅ SA NULL SAFETY-JEM                 ║
╚═══════════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────┬─────────────────────────────────────┐
│     🔴 BEZ NULL SAFETY-JA           │     ✅ SA NULL SAFETY-JEM           │
│   (greške u toku izvršavanja)       │  (bezbednost pri kompajliranju)     │
├─────────────────────────────────────┼─────────────────────────────────────┤
│                                     │                                     │
│  String getUserName(User user) {    │  String getUserName(User user) {    │
│    return user.name.toUpperCase();  │    return user.name.toUpperCase();  │
│  }                                  │  }                                  │
│                                     │                                     │
│  ⚠️ Ako je user null:               │  ✅ Kompajler garantuje:            │
│  💥 NoSuchMethodError u RADU        │  ✓ user ne može biti null           │
│  💥 Aplikacija pada                 │  ✓ user.name ne može biti null      │
│  💥 Korisnik gubi podatke           │  ✓ toUpperCase() je bezbedan        │
│  💥 Loše korisničko iskustvo        │  ✓ Bez provera u toku rada          │
│                                     │                                     │
├─────────────────────────────────────┼─────────────────────────────────────┤
│                                     │                                     │
│  📝 PRIMER KODA:                    │  📝 PRIMER KODA:                    │
│                                     │                                     │
│  User? user = getUser();            │  User? user = getUser();            │
│  print(user.name);  // 💥 Pad!      │  print(user.name);  // ❌ GREŠKA!   │
│                                     │  // Ne kompajlira se ✓              │
│  // Bez upozorenja, pada tek        │                                     │
│  // kad je user null                │  // Null mora da se obradi:         │
│                                     │  if (user != null) {                │
│                                     │    print(user.name);  // ✅ OK      │
│                                     │  }                                  │
│                                     │                                     │
├─────────────────────────────────────┼─────────────────────────────────────┤
│                                     │                                     │
│  ⚙️ PONAŠANJE U RADU:               │  ⚙️ PONAŠANJE U RADU:               │
│                                     │                                     │
│  Svaki pristup traži proveru:       │  Provere na null uklonjene:         │
│  ┌──────────────────────┐          │  ┌──────────────────────┐          │
│  │ 1. Proveri null      │          │  │ Direktan pristup     │          │
│  │ 2. Baci ako je null  │          │  │ (proverio kompajler) │          │
│  │ 3. Pristupi svojstvu │          │  └──────────────────────┘          │
│  └──────────────────────┘          │                                     │
│                                     │                                     │
│  📊 Performanse:                    │  📊 Performanse:                    │
│  • Sporije (dodatne provere)        │  • Brže (bez provera) ⚡            │
│  • Veći izvršni fajl                │  • Manji izvršni fajl 📦            │
│  • Nepredvidljivi padovi 💥         │  • Predvidljiv, bezbedan kod ✅     │
│                                     │                                     │
├─────────────────────────────────────┼─────────────────────────────────────┤
│                                     │                                     │
│  🐛 OTKLANJANJE GREŠAKA:            │  🐛 OTKLANJANJE GREŠAKA:            │
│                                     │                                     │
│  • Greške se javljaju u produkciji  │  • Greške se hvataju u razvoju      │
│  • Stack trace tek posle pada       │  • IDE odmah ističe problem         │
│  • Teško se reprodukuju             │  • Lako se ispravi pre pokretanja   │
│  • Kasno otkriće = skupo            │  • Rano otkriće = jeftino           │
│                                     │                                     │
├─────────────────────────────────────┼─────────────────────────────────────┤
│                                     │                                     │
│  💰 CENA:                           │  💰 CENA:                           │
│                                     │                                     │
│  Visoka:                            │  Niska:                             │
│  • Padovi u produkciji              │  • Nema padova u produkciji         │
│  • Izgubljeno poverenje korisnika   │  • Bolje korisničko iskustvo        │
│  • Hitne ispravke                   │  • Razvoj koji sprečava greške      │
│  • Opterećenje podrške              │  • Puštanje u rad bez straha        │
│                                     │                                     │
└─────────────────────────────────────┴─────────────────────────────────────┘

                              ⬇️ MIGRACIJA ⬇️

        ┌───────────────────────────────────────────────┐
        │  Dart 3.0+ ZAHTEVA null safety                 │
        │  • Ažuriraj SDK na 2.12.0+                     │
        │  • Pokreni dart migrate (do Dart 2.19)         │
        │  • Označi nullable tipove sa ?                 │
        │  • Uživaj u bezbednosti pri kompajliranju! ✅  │
        └───────────────────────────────────────────────┘
```

Obrati pažnju kako se padovi u toku izvršavanja (levo) pretvaraju u garancije pri kompajliranju (desno), uz dodatnu prednost bržeg izvršavanja jer nema provera u toku rada.

## Dijagram 3: hijerarhija sistema tipova {#dijagram-3}

Za efikasan rad sa null safety-jem važno je razumeti hijerarhiju tipova u Dart-u:

```
╔═══════════════════════════════════════════════════════════════╗
║            🏗️ HIJERARHIJA TIPOVA U DART-U 🏗️                ║
╚═══════════════════════════════════════════════════════════════╝

                        ┌─────────────┐
                        │   Object?   │  ← Vrhovni tip (sve)
                        │  (nullable) │
                        └──────┬──────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
                ▼                             ▼
        ┌───────────────┐            ┌──────────────┐
        │    Object     │            │     Null     │
        │ (non-nullable)│            │  (poseban)   │
        └───────┬───────┘            └──────────────┘
                │
        ┌───────┴────────┬──────────────┬──────────┐
        │                │              │          │
        ▼                ▼              ▼          ▼
   ┌────────┐      ┌─────────┐    ┌──────┐   ┌──────┐
   │  int   │      │ String  │    │ bool │   │ ...  │
   │(sealed)│      │(sealed) │    │(sealed)  │      │
   └────────┘      └─────────┘    └──────┘   └──────┘

╔═══════════════════════════════════════════════════════════════╗
║              📊 SASTAV NULLABLE TIPA 📊                       ║
╚═══════════════════════════════════════════════════════════════╝

Non-nullable tip:                  Nullable tip:
┌─────────────┐                   ┌──────────────────────┐
│   String    │                   │      String?         │
│             │                   │                      │
│  "Hello"    │                   │   String | Null      │
│  "World"    │                   │  ──────────────────  │
│  "Dart"     │                   │   "Hello"            │
│             │                   │   "World"            │
│             │                   │   null  ←            │
└─────────────┘                   └──────────────────────┘
     Ne može                          Može biti null ✓
     biti null ✓

╔═══════════════════════════════════════════════════════════════╗
║            🔄 TOK UNAPREĐENJA TIPA 🔄                         ║
╚═══════════════════════════════════════════════════════════════╝

Korak 1: promenljiva deklarisana kao nullable
┌────────────────────────────┐
│ String? name = getName();  │
│                            │
│ Tip: String? (nullable)    │
└────────────┬───────────────┘
             │
             │ Provera na null
             ▼
Korak 2: urađena provera na null
┌────────────────────────────┐
│ if (name != null) {        │
│   // opseg provere         │
└────────────┬───────────────┘
             │
             │ ✅ Kompajler dokazuje da nije null
             ▼
Korak 3: tip unapređen u non-nullable
┌────────────────────────────┐
│   print(name.length);      │
│                            │
│   Tip: String (unapređen!) │
│   Bezbedne operacije ✓     │
└────────────────────────────┘

╔═══════════════════════════════════════════════════════════════╗
║              🎯 PRIMERI ODNOSA TIPOVA 🎯                      ║
╚═══════════════════════════════════════════════════════════════╝

Ispravne dodele:
✅ String name = "Hello";        // non-null u non-null
✅ String? maybeName = "Hello";  // non-null u nullable
✅ String? empty = null;         // null u nullable

Neispravne dodele:
❌ String name = null;           // null u non-null
   └─► Greška pri kompajliranju: null ne može u non-nullable

❌ String name = maybeName;      // nullable u non-null
   └─► Greška pri kompajliranju: prvo proveri ili unapredi

Pravila hijerarhije tipova:
┌───────────────────────────────────────────────────┐
│ String je podtip od String?                       │
│ String? NIJE podtip od String                     │
│ null može da se dodeli SAMO nullable tipovima     │
│ Non-nullable tipovi garantuju da nema null-a      │
└───────────────────────────────────────────────────┘

╔═══════════════════════════════════════════════════════════════╗
║              ⚡ USLOVI ZA UNAPREĐENJE ⚡                       ║
╚═══════════════════════════════════════════════════════════════╝

Unapređenje radi za:
✅ Lokalne promenljive
✅ Parametre
✅ Privatna final polja (Dart 3.2+)
✅ Direktne provere na null (if, assert, ??)
✅ Provere tipa (is String)

Unapređenje NE radi za:
❌ Javna polja (mogu da se promene spolja)
❌ Gettere (mogu da vrate različite vrednosti)
❌ Polja koja nisu final (mogu ponovo da se dodele)
❌ Nelokalne promenljive preko async granica

Primer:
┌─────────────────────────────────────────────────┐
│ String? name;                                   │
│ if (name != null) {                             │
│   print(name.length);  // ❌ Nema unapređenja   │
│   // Razlog: name nije final/lokalna           │
│ }                                               │
│                                                 │
│ // Rešenje: lokalna promenljiva                │
│ final localName = name;                         │
│ if (localName != null) {                        │
│   print(localName.length);  // ✅ Unapređuje se!│
│ }                                               │
└─────────────────────────────────────────────────┘
```

Ovaj dijagram pokazuje da je nullable tip unija osnovnog tipa i tipa Null, i kako unapređenje tipa omogućava bezbedan prelaz iz nullable u non-nullable tip posle provere na null.

## Dijagram 4: analiza toka i kompajliranje {#dijagram-4}

Kompajliranje sa analizom toka obezbeđuje bezbednost tipova:

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║              ⚙️ KOMPAJLIRANJE SA NULL SAFETY-JEM U DART-U ⚙️                 ║
╚═══════════════════════════════════════════════════════════════════════════════╝

                            📄 IZVORNI KOD
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │   1️⃣ LEKSIČKA ANALIZA   │
                    │   ─────────────────────  │
                    │   • Deli kod na tokene   │
                    │   • Prepoznaje ključne r.│
                    │   • Prepoznaje ?, !, ??  │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │   2️⃣ SINTAKSNA ANALIZA  │
                    │   ─────────────────────  │
                    │   • Pravi AST            │
                    │   • Parsira deklaracije  │
                    │   • Proverava strukturu  │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────────────────┐
                    │   3️⃣ ANALIZA I ZAKLJUČIVANJE TIPOVA │
                    │   ──────────────────────────────────  │
                    │   • Dodeljuje tipove izrazima        │
                    │   • Proverava kompatibilnost tipova  │
                    │   • Zaključuje generičke tipove      │
                    └─────────────┬───────────────────────┘
                                  │
                                  ▼
        ╔═════════════════════════════════════════════════════╗
        ║     4️⃣ ANALIZA TOKA (MOTOR NULL SAFETY-JA) 🔍     ║
        ╠═════════════════════════════════════════════════════╣
        ║                                                     ║
        ║  ┌────────────────────────────────────────────┐   ║
        ║  │  Prati stanje promenljivih kroz kod:       │   ║
        ║  │                                             │   ║
        ║  │  String? name = getName();                 │   ║
        ║  │  ↓ Stanje: nullable                        │   ║
        ║  │                                             │   ║
        ║  │  if (name != null) {                       │   ║
        ║  │    ↓ Stanje: unapređen u non-nullable      │   ║
        ║  │    print(name.length);  // ✅ Bezbedno     │   ║
        ║  │  }                                          │   ║
        ║  │  ↓ Stanje: ponovo nullable                 │   ║
        ║  │                                             │   ║
        ║  │  print(name?.length);  // Mora ?.          │   ║
        ║  └────────────────────────────────────────────┘   ║
        ║                                                     ║
        ║  Analiza prati:                                    ║
        ║  ✅ Provere na null (if, assert)                   ║
        ║  ✅ Rane povratke (return)                         ║
        ║  ✅ Logičke operatore (&&, ||)                     ║
        ║  ✅ Uslovne izraze (?:)                            ║
        ║  ✅ Switch naredbe                                 ║
        ║  ✅ Obradu izuzetaka (try/catch)                   ║
        ║                                                     ║
        ╚═════════════════════════════════════════════════════╝
                                  │
                     ┌────────────┴────────────┐
                     │                         │
                ISPRAVNO                   NEISPRAVNO
                     │                         │
                     ▼                         ▼
        ┌────────────────────────┐   ┌──────────────────────┐
        │  ✅ KOMPAJLIRANJE OK   │   │  ❌ GREŠKA           │
        │  ──────────────────     │   │  ─────────────────── │
        │  • Sve putanje bezbedne│   │  • Prekršen null     │
        │  • Unapređenja tipova  │   │    safety            │
        │    provereno           │   │  • Greška u IDE-u    │
        │  • Generiše kod        │   │  • Build ne prolazi  │
        └──────────┬─────────────┘   └──────────────────────┘
                   │                              │
                   ▼                              ▼
        ┌────────────────────────┐         🛑 POTREBNA ISPRAVKA
        │  5️⃣ GENERISANJE KODA  │         Programer mora da:
        │  ──────────────────     │         • doda provere na null
        │  • Optimizovan kod     │         • koristi operator ?
        │  • Uklonjene provere   │         • doda assert
        │    na null ⚡          │         • preradi logiku
        │  • Manji fajl 📦       │
        └──────────┬─────────────┘
                   │
                   ▼
        ┌────────────────────────────────────────┐
        │  6️⃣ IZVRŠAVANJE                        │
        │  ─────────────────────────────────────  │
        │  ✅ Nema grešaka sa null referencama    │
        │  ✅ Brže izvršavanje (bez provera)      │
        │  ✅ Manje zauzeće memorije              │
        │  ✅ Predvidljivo ponašanje              │
        └────────────────────────────────────────┘

╔═══════════════════════════════════════════════════════════════════════════════╗
║                   📊 STABLO ODLUKA ANALIZE TOKA 📊                            ║
╚═══════════════════════════════════════════════════════════════════════════════╝

Za svaki pristup promenljivoj:

  ┌─────────────────────────────────────────────────────┐
  │ Da li je promenljiva non-nullable tipa (String)?    │
  └──────────────────┬──────────────────────────────────┘
                     │
           ┌─────────┴─────────┐
          DA                   NE (String?)
           │                   │
           ▼                   ▼
  ┌────────────────┐  ┌────────────────────────────┐
  │ ✅ DOZVOLI    │  │ Da li je provereno na null? │
  │    direktan    │  └────────┬───────────────────┘
  │    pristup     │           │
  └────────────────┘  ┌────────┴────────┐
                     DA               NE
                      │                │
                      ▼                ▼
            ┌───────────────┐  ┌──────────────┐
            │ ✅ UNAPREDI   │  │ ❌ ODBIJ     │
            │    u String    │  │    Traži     │
            │    i dozvoli   │  │    ?. ili !  │
            └───────────────┘  └──────────────┘

╔═══════════════════════════════════════════════════════════════════════════════╗
║                  🎯 PREDNOSTI OPTIMIZACIJE 🎯                                 ║
╚═══════════════════════════════════════════════════════════════════════════════╝

Bez null safety-ja:                 Sa null safety-jem:
┌──────────────────────┐           ┌──────────────────────┐
│ Svaki pristup:       │           │ Zagarantovano:       │
│                      │           │                      │
│ 1. Proveri null      │           │ 1. Direktan pristup  │
│ 2. Grananje          │           │    (bez provera)     │
│ 3. Baci ili nastavi  │           │                      │
│ 4. Pristupi vrednosti│           │                      │
│                      │           │                      │
│ Performanse: 🐌      │           │ Performanse: ⚡      │
│ Veličina: 📦📦       │           │ Veličina: 📦         │
└──────────────────────┘           └──────────────────────┘

Rezultati (okvirno, zavisi od koda):
• Brže izvršavanje
• Manji izvršni fajl
• Nema grešaka sa null referencama u null-safe kodu
• Bolja podrška u IDE-u
• Više samopouzdanja pri razvoju
```

Ovaj dijagram pokazuje kako Dart analizator analizom toka prati stanje promenljivih, unapređuje tipove i generiše optimizovan kod. Greške se hvataju pri kompajliranju, a uspešno kompajliranje daje efikasan kod bezbedan u toku izvršavanja.

## Pregledne tabele {#pregledne-tabele}

### Osnovni pojmovi

| Pojam                  | Opis                                                                  | Primer                           |
|:-----------------------|:----------------------------------------------------------------------|:---------------------------------|
| **Non-nullable tip**   | Podrazumevani tip koji ne može da sadrži null                          | `String name = 'John';`          |
| **Nullable tip**       | Tip označen sa `?` koji može da sadrži null                            | `String? nickname = null;`       |
| **Unapređenje tipa**   | Automatski prelaz iz nullable u non-nullable posle provere na null     | `if (name != null) { ... }`      |
| **Unija sa Null**      | Nullable tip je unija tipa i tipa Null                                 | `int? = int \| Null`             |

## Tabela 2: tok odlučivanja za null safety

### Vodič za odluku

| Pitanje                       | Odgovor                  | Preporuka                                  |
|:------------------------------|:-------------------------|:-------------------------------------------|
| Može li vrednost da ne postoji? | Ne                     | Non-nullable tip (`String`)                |
| Može li vrednost da ne postoji? | Da                     | Nullable tip (`String?`)                   |
| Treba odmah pristup?          | Da, uz proveru           | if provera na null + unapređenje           |
| Treba odmah pristup?          | Da, sigurno nije null    | Null assertion (`!`)                       |
| Treba podrazumevana vrednost? | Da                       | Operator `??`                              |
| Odložena inicijalizacija?     | Da                       | Ključna reč `late`                         |

## Tabela 3: poređenje operatora

### Kratak pregled null safety operatora

| Operator   | Primer               | Bezbednost   | Kada se koristi                    |
|:----------:|:---------------------|:------------:|:-----------------------------------|
| `?`        | `String? name`       | ✅ Bezbedno  | Deklaracija nullable tipa          |
| `!`        | `name!`              | ⚠️ Rizično   | Tvrdnja da nije null (štedljivo)   |
| `??`       | `name ?? 'Gost'`     | ✅ Bezbedno  | Podrazumevana vrednost             |
| `?.`       | `user?.email`        | ✅ Bezbedno  | Bezbedan pristup članu             |
| `late`     | `late String config` | 🟡 Umereno   | Odložena inicijalizacija           |

# Dobre prakse i obrasci dizajna {#dobre-prakse}

Za uspešnu primenu null safety-ja treba razumeti proverene obrasce i izbegavati česte zamke.

## Što manje koristi operator ! {#sto-manje-operator-uzvicnik}

Ponavljana upotreba operatora ! kroz kod ukazuje na problem u dizajnu:

```dart
// Loš dizajn - ponavljane tvrdnje
void processOrder() {
  print(auth.user!.name);
  sendEmail(auth.user!.email);
  logActivity(auth.user!.id);
}
```

Bolji pristup: lokalna promenljiva i unapređenje tipa:

```dart
// Dobar dizajn - jedna provera sa unapređenjem
void processOrder() {
  final user = auth.user;
  if (user == null) {
    showLoginPrompt();
    return;
  }

  // user je sada unapređen u non-nullable
  print(user.name);
  sendEmail(user.email);
  logActivity(user.id);
}
```

## Jasni ugovori API-ja {#jasni-ugovori-api-ja}

Razmisli da li pristup svojstvu koje je null treba da bude fatalan ili da se obradi blago:

```dart
// Opcija 1: pojedinačna nullable svojstva
class Auth {
  User? user;
  String? token;

  String getUserId() {
    return user?.id ?? 'anonymous';
  }
}

// Opcija 2: ceo objekat je nullable
class Auth {
  final User user;
  final String token;

  Auth({required this.user, required this.token});
}
Auth? currentAuth; // null kad korisnik nije prijavljen
```

Opciju 1 biraj kad su delimična stanja ispravna. Opciju 2 biraj kad je prijava „sve ili ništa“. Drugi pristup daje jače garancije, ali manje fleksibilnosti.

## Za podrazumevane vrednosti koristi ?? {#podrazumevane-vrednosti}

Kad nullable vrednost mora da da rezultat koji nije null, operator ?? je najbezbedniji i najidiomatičniji izbor:

```dart
// Jasna namera, bezbedno i kratko
String title = article.customTitle ?? article.generatedTitle ?? 'Bez naslova';

// Isto, ali opširno
String title;
if (article.customTitle != null) {
  title = article.customTitle;
} else if (article.generatedTitle != null) {
  title = article.generatedTitle;
} else {
  title = 'Bez naslova';
}
```

Operator ?? se lepo nadovezuje i izračunava sleva nadesno, zaustavljajući se na prvoj vrednosti koja nije null.

## Granične slučajeve obradi eksplicitno {#granicni-slucajevi}

Umesto da null safety gušiš operatorom !, granične slučajeve obradi jasnom logikom:

```dart
class PaymentProcessor {
  Future<void> processPayment(Order order) async {
    final paymentMethod = order.paymentMethod;

    if (paymentMethod == null) {
      throw PaymentException('Potreban je način plaćanja');
    }

    if (!paymentMethod.isValid()) {
      throw PaymentException('Neispravan način plaćanja');
    }

    await paymentMethod.charge(order.total);
  }
}
```

Ovaj pristup dokumentuje pretpostavke, daje jasne poruke o greškama i čuva null safety bez operatora !.

# Strategija migracije {#strategija-migracije}

Prelazak postojećeg koda na null safety traži pažljivo planiranje i izvođenje. Dart 3 zahteva potpunu podršku za null safety, pa je migracija neophodna za savremeni razvoj.

## Postupak migracije {#postupak-migracije}

Za uspešnu migraciju prati ove korake:

-   Ažuriraj sve zavisnosti na verzije sa null safety-jem

-   U pubspec.yaml postavi minimalni SDK na 2.12.0 ili više

-   Pokreni statičku analizu da vidiš potrebne izmene

-   Za automatsku pomoć koristi alat dart migrate (postoji do Dart 2.19)

-   Ručno pregledaj i doradi automatske izmene

-   Temeljno testiraj sve putanje kroz kod

Autori paketa treba prvi da migriraju, da bi podržali ekosistem. Dart tim je snažno podsticao migraciju kako bi jezik u potpunosti prešao na pouzdan (sound) null safety.

## Česti izazovi pri migraciji {#izazovi-pri-migraciji}

Nekoliko obrazaca traži posebnu pažnju pri migraciji:

```dart
// Pre null safety-ja
class Configuration {
  String serverUrl;
  int timeout;

  Configuration() {
    loadFromFile();
  }

  void loadFromFile() {
    serverUrl = readConfig('server');
    timeout = int.parse(readConfig('timeout'));
  }
}

// Posle null safety-ja - potrebna je ključna reč late
class Configuration {
  late String serverUrl;
  late int timeout;

  Configuration() {
    loadFromFile();
  }

  void loadFromFile() {
    serverUrl = readConfig('server');
    timeout = int.parse(readConfig('timeout'));
  }
}
```

Ključna reč late premošćuje slučajeve gde se inicijalizacija radi u pomoćnim metodama, a ne pri deklaraciji. Ipak, kad je moguće, preradi kod na direktnu inicijalizaciju – jasnije je.

# Optimizacija performansi {#optimizacija-performansi}

Sound null safety omogućava primetno bolje performanse kroz optimizacije kompajlera. Te prednosti se sabiraju tokom rada aplikacije, posebno u delovima koda kritičnim za performanse.

## Uklonjene provere u toku izvršavanja {#uklonjene-provere}

Bez null safety-ja, svaki pristup svojstvu potencijalno traži proveru na null:

```dart
// Bez null safety-ja - implicitne provere na null
String processName(User user) {
  // U toku rada mora da se proveri da user nije null
  // U toku rada mora da se proveri da user.name nije null
  return user.name.toUpperCase();
}
```

```dart
// Sa null safety-jem - provere uklonjene
String processName(User user) {
  // Kompajler garantuje da ni user ni user.name nisu null
  // Generisani kod potpuno preskače provere na null
  return user.name.toUpperCase();
}
```

U gustim petljama i metodama koje se često pozivaju, uklanjanje ovih provera donosi merljivo bolje performanse: manje instrukcija i bolje predviđanje grananja.

## Manji izvršni fajl {#manji-izvrsni-fajl}

Manje provera u toku rada direktno znači manje kompajlirane fajlove. To koristi mobilnim aplikacijama, gde veličina utiče na vreme preuzimanja i zauzeće memorije na uređaju. Najveće smanjenje vide aplikacije sa mnogo poslovne logike.

Kombinacija manjih fajlova i bržeg izvršavanja čini null safety posebno vrednim za Flutter aplikacije, gde performanse i veličina paketa direktno utiču na korisničko iskustvo.

## Zaključak {#zakljucak}

Sound null safety u Dart-u je suštinski napredak u dizajnu programskih jezika. Pošto potencijalne padove u toku izvršavanja pretvara u greške pri kompajliranju, teret ispravnosti prebacuje sa otklanjanja grešaka u radu na odluke pri dizajnu.

Dva osnovna principa sistema rade zajedno: „podrazumevano nije null“ daje bezbednije podrazumevane vrednosti, a potpuna pouzdanost omogućava optimizacije kompajlera i jače garancije. Uz analizu toka i unapređenje tipova, ove mogućnosti daju razvoj koji je i bezbedniji i produktivniji.

Primeri iz prakse pokazuju vrednost null safety-ja u raznim oblastima. Od korpe u internet prodavnici, preko sistema za prijavu, do obrade odgovora API-ja, eksplicitna obrada opcionih vrednosti sprečava čitave kategorije grešaka i čini nameru koda jasnijom.

Prednosti u performansama se nadovezuju na ovo. Bez provera na null izvršavanje je brže, a fajlovi manji, što je posebno važno za mobilne aplikacije, gde su resursi ograničeni, a korisničko iskustvo najvažnije.

Kako Dart ekosistem u potpunosti prihvata null safety, programeri dobijaju pouzdaniju i efikasniju platformu za pravljenje aplikacija. Put od „greške od milijardu dolara“ Tonija Hora do sveobuhvatnog rešenja u Dart-u pokazuje kako se dizajn programskih jezika razvija ka sistemima koji greške sprečavaju samom konstrukcijom, a ne otkrivanjem.

Za programere koji tek počinju sa null safety-jem, ulaganje u razumevanje ovih pojmova odmah se isplaćuje: manje grešaka, jasniji kod i bolje performanse. Kombinacija strogih provera pri kompajliranju i pametne analize toka vodi programera ka ispravnim rešenjima, a da Dart pri tom ostaje izražajan, produktivan i prijatan za rad.

---

## Dodatno čitanje {#dodatno-citanje}

**Zvanična Dart dokumentacija:**
-   [Sound Null Safety](https://dart.dev/null-safety) – zvanični vodič za null safety
-   [Understanding Null Safety](https://dart.dev/null-safety/understanding-null-safety) – detaljno o sistemu tipova
-   [Migrating to Null Safety](https://dart.dev/null-safety/migration-guide) – vodič za migraciju korak po korak
-   [Null Safety FAQ](https://dart.dev/null-safety/faq) – česta pitanja i obrasci

**Specifikacija jezika:**
-   [Dart Language Specification](https://dart.dev/guides/language/spec) – tehnička specifikacija
-   [Effective Dart](https://dart.dev/guides/language/effective-dart) – dobre prakse

**Članci i uputstva:**
-   [Announcing Sound Null Safety](https://medium.com/dartlang/announcing-sound-null-safety-defd2216a6f3) – zvanična najava
-   [Null Safety Codelab](https://dart.dev/codelabs/null-safety) – interaktivno uputstvo
-   [Null Safety in Practice](https://dart.dev/null-safety/understanding-null-safety#working-with-nullable-types) – praktični primeri

**Zajednica:**
-   [Dart na Stack Overflow-u](https://stackoverflow.com/questions/tagged/dart+null-safety) – pitanja i odgovori o null safety-ju
-   [r/dartlang](https://www.reddit.com/r/dartlang/) – diskusije zajednice
-   [Flutter Community](https://flutter.dev/community) – uključi se

**Napredne teme:**
-   [Type Promotion](https://dart.dev/null-safety/understanding-null-safety#flow-analysis) – detaljno o analizi toka
-   [Unsound Null Safety](https://dart.dev/null-safety/unsound-null-safety) – strategije migracije
-   [Null Safety Internals](https://github.com/dart-lang/language/blob/master/accepted/2.12/nnbd/feature-specification.md) – tehnička specifikacija

---

## 👤 O autoru

**Srđan Ljuština** – programer i tehnički pisac

🌐 [Sajt](https://srdapp.rs) | 💼 [LinkedIn](https://www.linkedin.com/in/srdjanljustina/) | 💻 [GitHub](https://github.com/projekt)

📱 Moje aplikacije: [Where Am I](https://whereami.srdapp.rs) · [Weather Conditions](https://weather.srdapp.rs) · [MakeHabit](https://makehabit.srdapp.rs) · [Štedko](https://stedko.srdapp.rs)

---

**Srećno programiranje uz null safety! 🎯✨**
