---
title: "Particionisanje tabela u SQL Serveru | Kompletan vodič za performanse"
description: "Vodič kroz particionisanje tabela u SQL Serveru: particione funkcije i šeme, strategije, održavanje (klizeći prozor) i optimizacija performansi velikih baza."
keywords: "SQL Server, MSSQL, particionisanje tabela, partition function, partition scheme, performanse baze, klizeći prozor, sliding window, srpski"
author: "Srđan Ljuština"
date: "2024-11-27"
lang: "sr-Latn"
translation_key: "mssql_table_partitioning_guide"
reading_time: "30 minuta"
canonical_url: "https://projekt.github.io/articles/sr/sql_particionisanje/"
---

🌐 [English](../mssql_table_partitioning_guide.md) \| **Srpski**

# Particionisanje tabela u SQL Serveru: kako skalirati bazu za bolje performanse

**⏱️ Detaljno čitanje: 30 minuta**

Sveobuhvatan vodič sa dijagramima, primerima iz prakse i dobrim praksama

---

**O ovom članku**

Ovaj članak je moj put učenja i primene particionisanja tabela u SQL Serveru za upravljanje velikim bazama. To su moje detaljne beleške i zapažanja iz procesa učenja, za koje se nadam da će biti korisne i drugima koji rade sa sistemima sa velikom količinom podataka.

---

## Sadržaj

1. [Ukratko](#ukratko)
   - [Pregled](#pregled)
   - [Glavne poruke](#glavne-poruke)
   - [Šta ćeš naučiti](#sta-ces-nauciti)
   - [Kome je namenjen](#kome-je-namenjen)
2. [Uvod](#uvod)
3. [Šta je particionisanje tabela](#razumevanje-particionisanja)
   - [Šta je particionisanje tabele?](#sta-je-particionisanje)
   - [Zašto particionisati tabele?](#zasto-particionisati)
   - [Poređenje iz života](#poredjenje-iz-zivota)
4. [Osnove particionisanja](#osnove-particionisanja)
   - [Particiona funkcija](#particiona-funkcija)
   - [Particiona šema](#particiona-sema)
   - [Particionisana tabela](#particionisana-tabela)
   - [Postupak u tri koraka](#postupak-u-tri-koraka)
5. [Vrste particionih funkcija](#vrste-particionih-funkcija)
   - [RANGE LEFT i RANGE RIGHT](#range-left-i-range-right)
   - [Kako izabrati granice](#kako-izabrati-granice)
6. [Pravljenje particionisanih tabela](#pravljenje-particionisanih-tabela)
   - [Implementacija korak po korak](#implementacija-korak-po-korak)
   - [Primer particionisanja po datumu](#primer-po-datumu)
   - [Primer particionisanja po broju](#primer-po-broju)
7. [Strategije particionisanja](#strategije-particionisanja)
   - [Particionisanje po opsegu (range)](#particionisanje-po-opsegu)
   - [Particionisanje po listi (list)](#particionisanje-po-listi)
   - [Heš particionisanje (hash)](#hes-particionisanje)
8. [Održavanje particija](#odrzavanje-particija)
   - [Obrazac klizećeg prozora](#obrazac-klizeceg-prozora)
   - [Dodavanje novih particija](#dodavanje-novih-particija)
   - [Uklanjanje starih particija](#uklanjanje-starih-particija)
   - [Premeštanje particija (SWITCH)](#premestanje-particija)
9. [Optimizacija performansi](#optimizacija-performansi)
   - [Eliminacija particija](#eliminacija-particija)
   - [Poravnati indeksi](#poravnati-indeksi)
   - [Statistika po particijama](#statistika-po-particijama)
10. [Dijagrami](#dijagrami)
    - [Dijagram 1: arhitektura particionisanja](#dijagram-1)
    - [Dijagram 2: obrazac klizećeg prozora](#dijagram-2)
    - [Dijagram 3: operacija SWITCH](#dijagram-3)
11. [Dobre prakse](#dobre-prakse)
    - [Izbor particionog ključa](#izbor-particionog-kljuca)
    - [Strategija za filegroup-e](#strategija-za-filegroup-e)
    - [Poravnanje indeksa](#poravnanje-indeksa)
    - [Praćenje i održavanje](#pracenje-i-odrzavanje)
12. [Česti scenariji](#cesti-scenariji)
    - [Arhiviranje podataka po vremenu](#arhiviranje-po-vremenu)
    - [Aplikacije za više klijenata (multi-tenant)](#multi-tenant)
    - [Geografska raspodela podataka](#geografska-raspodela)
13. [Rešavanje problema](#resavanje-problema)
    - [Problemi sa performansama](#problemi-sa-performansama)
    - [Neravnomerne particije](#neravnomerne-particije)
    - [Zaključavanja (lock contention)](#zakljucavanja)
14. [Zaključak](#zakljucak)
15. [Dodatno čitanje](#dodatno-citanje)

---

## Ukratko {#ukratko}

### Pregled {#pregled}

Ovaj vodič obrađuje particionisanje tabela u SQL Serveru, moćnu tehniku za upravljanje velikim tabelama tako što se dele na manje delove kojima se lakše upravlja. Particionisanje ubrzava upite, pojednostavljuje održavanje i omogućava efikasno arhiviranje podataka u tabelama sa milionima ili milijardama redova.

### Glavne poruke {#glavne-poruke}

- **Horizontalno particionisanje:** velike tabele se dele na manje particije prema particionom ključu, što olakšava upravljanje i ubrzava rad

- **Postupak u tri koraka:** potrebni su particiona funkcija (definiše opsege), particiona šema (raspoređuje ih po filegroup-ima) i particionisana tabela

- **Eliminacija particija:** upiti automatski čitaju samo particije koje im trebaju, pa je I/O drastično manji, a upiti brži

- **Klizeći prozor (sliding window):** nove particije se efikasno dodaju, a stare uklanjaju, bez uticaja na upite u produkciji

- **Poravnati indeksi:** indeksi poravnati sa particijama tabele daju najbolje performanse i najlakše održavanje

- **Edicija:** u starijim verzijama particionisanje radi samo u Enterprise ediciji; od SQL Server 2016 SP1 dostupno je u svim edicijama, kao i u Azure SQL Database

### Šta ćeš naučiti {#sta-ces-nauciti}

- **Pojmove particionisanja:** funkcije, šeme i kako rade zajedno
- **Implementaciju:** pravljenje particionisane tabele korak po korak
- **Strategije:** obrasce particionisanja po opsegu, listi i hešu
- **Održavanje:** obrazac klizećeg prozora za tekuće upravljanje podacima
- **Optimizaciju:** eliminaciju particija i poravnate indekse
- **Dobre prakse:** izbor ključa, strategije za filegroup-e, praćenje

### Kome je namenjen {#kome-je-namenjen}

- **Administratorima baza:** koji upravljaju velikim SQL Server bazama
- **Backend programerima:** koji prave aplikacije sa velikom količinom podataka
- **Data inženjerima:** koji projektuju skalabilne arhitekture podataka
- **Analitičarima performansi:** koji optimizuju rad baze
- **Svima:** koji rade sa tabelama od više miliona redova

---

## Uvod {#uvod}

Zamisli da upravljaš tabelom sa milijardama redova, istorijom transakcija za više godina. Jednostavni upiti traju minutima, backup traje satima, a održavanje indeksa dugo drži tabelu zaključanom. Korisnici se žale na sporost, a prozori za održavanje stalno se produžavaju.

Tu particionisanje tabela postaje neophodno. Kad ogromnu tabelu podeliš na manje particije, upiti postaju mnogo brži, arhiviranje podataka efikasno, a održavanje može da se radi po particijama, bez uticaja na celu tabelu.

Particionisanje tabela u SQL Serveru menja način na koji upravljaš velikim količinama podataka: operacije koje su ranije bile nemoguće postaju praktične i efikasne.

---

## Šta je particionisanje tabela {#razumevanje-particionisanja}

### Šta je particionisanje tabele? {#sta-je-particionisanje}

Particionisanje tabele je tehnika dizajna baze kojom se velika tabela horizontalno deli na manje delove, takozvane **particije**. Svaka particija čuva deo podataka tabele prema particionom ključu (obično kolona kao što je datum, ID ili region).

```
╔═══════════════════════════════════════════════════════════╗
║      🎯 NEPARTICIONISANA I PARTICIONISANA TABELA 🎯      ║
╚═══════════════════════════════════════════════════════════╝

NEPARTICIONISANA TABELA
┌─────────────────────────────────────────────────────┐
│  Tabela Sales (1 milijarda redova)                 │
│  ┌──────────────────────────────────────────────┐  │
│  │ podaci 2020  (250M redova)                   │  │
│  │ podaci 2021  (250M redova)                   │  │
│  │ podaci 2022  (250M redova)                   │  │
│  │ podaci 2023  (250M redova)                   │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
     ❌ Svi podaci u jednom komadu
     ❌ Upiti čitaju celu tabelu
     ❌ Održavanje pogađa sve

────────────────────────────────────────────────────────

PARTICIONISANA TABELA
┌─────────────────────────────────────────────────────┐
│  Tabela Sales (4 particije)                        │
├──────────────┬──────────────┬──────────────┬────────┤
│ Particija 1  │ Particija 2  │ Particija 3  │ Part 4 │
│ podaci 2020  │ podaci 2021  │ podaci 2022  │ 2023   │
│ (250M red.)  │ (250M red.)  │ (250M red.)  │ (250M) │
└──────────────┴──────────────┴──────────────┴────────┘
     ✅ Podaci logički organizovani
     ✅ Upit čita samo potrebne particije
     ✅ Održavanje jedne po jedne particije
```

### Zašto particionisati tabele? {#zasto-particionisati}

**Problem 1: brzina upita**
- ❌ Bez particionisanja: čitaju se milijarde redova čak i za najnovije podatke
- ✅ Sa particionisanjem: čita se samo potrebna particija (eliminacija particija)

**Problem 2: održavanje**
- ❌ Bez particionisanja: rebuild indeksa satima drži celu tabelu zaključanom
- ✅ Sa particionisanjem: rebuild jedne po jedne particije, uz minimalan uticaj

**Problem 3: arhiviranje podataka**
- ❌ Bez particionisanja: DELETE miliona redova = sporo i puni transakcioni log
- ✅ Sa particionisanjem: SWITCH izbacuje particiju trenutno, gotovo bez logovanja

**Problem 4: backup i restore**
- ❌ Bez particionisanja: backup/restore sve ili ništa
- ✅ Sa particionisanjem: backup/restore pojedinačnih particija (preko filegroup-a)

### Poređenje iz života {#poredjenje-iz-zivota}

Particionisanje tabele je kao kad **biblioteku organizuješ po godinama**:

**Bez particija (jedna velika prostorija):**
- Sve knjige od 1900. do 2024. pomešane
- Za knjigu iz 2023. pretražuješ celu prostoriju
- Čišćenje znači zatvaranje cele biblioteke
- Premeštanje starih knjiga znači prebiranje kroz sve

**Sa particijama (posebna prostorija za svaku deceniju):**
- Prostorija za 1900-te, za 1910-te, za 1920-te... za 2020-te
- Knjiga iz 2023? Ideš pravo u prostoriju za 2020-te
- Čistiš jednu prostoriju dok su ostale otvorene
- Arhiviraš knjige iz 1900-ih? Premestiš celu prostoriju odjednom

---

## Osnove particionisanja {#osnove-particionisanja}

### Particiona funkcija {#particiona-funkcija}

**Particiona funkcija** (partition function) graničnim vrednostima definiše kako se podaci dele na particije.

```sql
-- Primer: particionisanje po godini
CREATE PARTITION FUNCTION PF_SalesByYear (DATE)
AS RANGE RIGHT FOR VALUES
    ('2020-01-01', '2021-01-01', '2022-01-01', '2023-01-01');
```

**Šta ovo pravi:**
```
Particija 1: < 2020-01-01
Particija 2: >= 2020-01-01 AND < 2021-01-01
Particija 3: >= 2021-01-01 AND < 2022-01-01
Particija 4: >= 2022-01-01 AND < 2023-01-01
Particija 5: >= 2023-01-01
```

### Particiona šema {#particiona-sema}

**Particiona šema** (partition scheme) raspoređuje particije po filegroup-ima (mestima za skladištenje).

```sql
-- Rasporedi particije po filegroup-ima
CREATE PARTITION SCHEME PS_SalesByYear
AS PARTITION PF_SalesByYear
TO (FG_2019, FG_2020, FG_2021, FG_2022, FG_2023);
```

### Particionisana tabela {#particionisana-tabela}

Napravi tabelu na particionoj šemi:

```sql
CREATE TABLE Sales (
    SaleID INT IDENTITY(1,1),
    SaleDate DATE NOT NULL,
    CustomerID INT,
    Amount DECIMAL(18,2),
    CONSTRAINT PK_Sales PRIMARY KEY (SaleID, SaleDate)
)
ON PS_SalesByYear(SaleDate);  -- Particionisano po SaleDate
```

### Postupak u tri koraka {#postupak-u-tri-koraka}

```
╔═══════════════════════════════════════════════════════════╗
║       🎯 PARTICIONISANJE TABELE U TRI KORAKA 🎯          ║
╚═══════════════════════════════════════════════════════════╝

KORAK 1: CREATE PARTITION FUNCTION
┌────────────────────────────────────────────┐
│ Definiše: kako se dele podaci              │
│ Ulaz:     granične vrednosti               │
│ Izlaz:    opsezi particija                 │
└────────────────────────────────────────────┘
              │
              ▼
KORAK 2: CREATE PARTITION SCHEME
┌────────────────────────────────────────────┐
│ Definiše: gde se čuva svaka particija      │
│ Ulaz:     particiona funkcija + filegroup-i│
│ Izlaz:    raspored fizičkog skladištenja   │
└────────────────────────────────────────────┘
              │
              ▼
KORAK 3: CREATE TABLE ... ON šema
┌────────────────────────────────────────────┐
│ Pravi:    tabelu na particionoj šemi       │
│ Ulaz:     definicija tabele + šema         │
│ Izlaz:    particionisana tabela            │
└────────────────────────────────────────────┘
```

---

## Vrste particionih funkcija {#vrste-particionih-funkcija}

### RANGE LEFT i RANGE RIGHT {#range-left-i-range-right}

SQL Server podržava dve vrste particionih funkcija:

**RANGE LEFT:** granična vrednost pripada LEVOJ particiji
**RANGE RIGHT:** granična vrednost pripada DESNOJ particiji

```
╔═══════════════════════════════════════════════════════════╗
║          🎯 RANGE LEFT i RANGE RIGHT 🎯                  ║
╚═══════════════════════════════════════════════════════════╝

RANGE LEFT (granična vrednost u levoj particiji)
─────────────────────────────────────────────
Granice: 100, 200, 300

Particija 1: <= 100  (uključuje 100)
Particija 2: > 100 AND <= 200  (uključuje 200)
Particija 3: > 200 AND <= 300  (uključuje 300)
Particija 4: > 300

────────────────────────────────────────────────────────────

RANGE RIGHT (granična vrednost u desnoj particiji)
─────────────────────────────────────────────
Granice: 100, 200, 300

Particija 1: < 100
Particija 2: >= 100 AND < 200  (uključuje 100)
Particija 3: >= 200 AND < 300  (uključuje 200)
Particija 4: >= 300  (uključuje 300)
```

**Primer:**

```sql
-- RANGE LEFT
CREATE PARTITION FUNCTION PF_RangeLeft (INT)
AS RANGE LEFT FOR VALUES (100, 200, 300);

-- RANGE RIGHT (češće za datume)
CREATE PARTITION FUNCTION PF_RangeRight (INT)
AS RANGE RIGHT FOR VALUES (100, 200, 300);
```

### Kako izabrati granice {#kako-izabrati-granice}

**Za datume: koristi RANGE RIGHT**

```sql
-- RANGE RIGHT za datume (preporučeno)
CREATE PARTITION FUNCTION PF_ByMonth (DATE)
AS RANGE RIGHT FOR VALUES
    ('2024-01-01', '2024-02-01', '2024-03-01');

-- Rezultat:
-- Particija 1: < 2024-01-01 (stari podaci)
-- Particija 2: jan 2024 (>= 2024-01-01 AND < 2024-02-01)
-- Particija 3: feb 2024 (>= 2024-02-01 AND < 2024-03-01)
-- Particija 4: mar 2024 i dalje (>= 2024-03-01)
```

**Zašto RANGE RIGHT za datume?**
- Intuitivnije je: „januarska particija počinje 2024-01-01“
- Lakše se održava klizeći prozor
- Poklapa se sa poslovnom logikom

---

## Pravljenje particionisanih tabela {#pravljenje-particionisanih-tabela}

### Implementacija korak po korak {#implementacija-korak-po-korak}

**Korak 1: napravi filegroup-e (nije obavezno, ali se preporučuje)**

```sql
-- Napravi filegroup za svaku particiju
ALTER DATABASE SalesDB
ADD FILEGROUP FG_Sales_2020;

ALTER DATABASE SalesDB
ADD FILEGROUP FG_Sales_2021;

ALTER DATABASE SalesDB
ADD FILEGROUP FG_Sales_2022;

ALTER DATABASE SalesDB
ADD FILEGROUP FG_Sales_2023;

-- Dodaj fajlove u filegroup-e
ALTER DATABASE SalesDB
ADD FILE (
    NAME = Sales_2020,
    FILENAME = 'D:\Data\Sales_2020.ndf',
    SIZE = 100MB,
    FILEGROWTH = 50MB
) TO FILEGROUP FG_Sales_2020;

-- Ponovi za ostale filegroup-e...
```

**Korak 2: napravi particionu funkciju**

```sql
CREATE PARTITION FUNCTION PF_SalesByYear (DATE)
AS RANGE RIGHT FOR VALUES
    ('2020-01-01', '2021-01-01', '2022-01-01', '2023-01-01');
```

**Korak 3: napravi particionu šemu**

```sql
CREATE PARTITION SCHEME PS_SalesByYear
AS PARTITION PF_SalesByYear
TO (FG_Sales_2020, FG_Sales_2021, FG_Sales_2022,
    FG_Sales_2023, PRIMARY);
-- PRIMARY za buduće podatke posle 2023.
```

**Korak 4: napravi particionisanu tabelu**

```sql
CREATE TABLE Sales (
    SaleID BIGINT IDENTITY(1,1),
    SaleDate DATE NOT NULL,
    CustomerID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT NOT NULL,
    UnitPrice DECIMAL(18,2) NOT NULL,
    TotalAmount AS (Quantity * UnitPrice) PERSISTED,
    CONSTRAINT PK_Sales PRIMARY KEY (SaleID, SaleDate)
) ON PS_SalesByYear(SaleDate);
```

**Napomena:** particioni ključ (SaleDate) mora biti deo PRIMARY KEY-a (i svakog jedinstvenog indeksa)!

### Primer particionisanja po datumu {#primer-po-datumu}

**Mesečno particionisanje za tabele sa mnogo podataka:**

```sql
-- Particiona funkcija za mesečne particije
CREATE PARTITION FUNCTION PF_TransactionsByMonth (DATETIME2)
AS RANGE RIGHT FOR VALUES
(
    '2024-01-01', '2024-02-01', '2024-03-01', '2024-04-01',
    '2024-05-01', '2024-06-01', '2024-07-01', '2024-08-01',
    '2024-09-01', '2024-10-01', '2024-11-01', '2024-12-01'
);

-- Particiona šema (sve na PRIMARY, radi jednostavnosti)
CREATE PARTITION SCHEME PS_TransactionsByMonth
AS PARTITION PF_TransactionsByMonth
ALL TO ([PRIMARY]);

-- Particionisana tabela
CREATE TABLE Transactions (
    TransactionID BIGINT IDENTITY(1,1),
    TransactionDate DATETIME2 NOT NULL,
    AccountID INT NOT NULL,
    TransactionType VARCHAR(50),
    Amount DECIMAL(18,2),
    CONSTRAINT PK_Transactions
        PRIMARY KEY (TransactionID, TransactionDate)
) ON PS_TransactionsByMonth(TransactionDate);
```

### Primer particionisanja po broju {#primer-po-broju}

**Particionisanje po opsezima ID-ja:**

```sql
-- Particionisanje po opsezima ID-ja kupca
CREATE PARTITION FUNCTION PF_CustomersByID (INT)
AS RANGE RIGHT FOR VALUES
(
    1000000,    -- 0 do 999.999
    2000000,    -- 1M do 1,999M
    3000000,    -- 2M do 2,999M
    4000000     -- 3M do 3,999M
    -- 4M i više
);

CREATE PARTITION SCHEME PS_CustomersByID
AS PARTITION PF_CustomersByID
ALL TO ([PRIMARY]);

CREATE TABLE Customers (
    CustomerID INT NOT NULL,
    FirstName NVARCHAR(100),
    LastName NVARCHAR(100),
    Email NVARCHAR(255),
    CreatedDate DATETIME2,
    CONSTRAINT PK_Customers PRIMARY KEY (CustomerID)
) ON PS_CustomersByID(CustomerID);
```

---

## Strategije particionisanja {#strategije-particionisanja}

### Particionisanje po opsegu (range) {#particionisanje-po-opsegu}

Najčešća strategija – particionisanje po neprekidnim opsezima.

**Kada se koristi:**
- Vremenske serije (porudžbine, logovi, događaji)
- Uzastopni ID-jevi
- Arhiviranje po datumu

```sql
-- Primer: istorija porudžbina po godinama
CREATE PARTITION FUNCTION PF_OrdersByYear (DATE)
AS RANGE RIGHT FOR VALUES
    ('2020-01-01', '2021-01-01', '2022-01-01', '2023-01-01');
```

### Particionisanje po listi (list) {#particionisanje-po-listi}

Particionisanje po pojedinačnim vrednostima (region, kategorija, status).

**Napomena:** SQL Server nema ugrađeno LIST particionisanje, ali može da se simulira:

```sql
-- Simulacija particionisanja po listi, po regionu
-- Celobrojno mapiranje: 1=North, 2=South, 3=East, 4=West

CREATE PARTITION FUNCTION PF_ByRegion (INT)
AS RANGE RIGHT FOR VALUES (2, 3, 4);

-- Particije:
-- 1: RegionID = 1 (North)
-- 2: RegionID = 2 (South)
-- 3: RegionID = 3 (East)
-- 4: RegionID >= 4 (West i ostali)
```

### Heš particionisanje (hash) {#hes-particionisanje}

Podaci se ravnomerno raspoređuju po particijama pomoću heš funkcije.

```sql
-- Simulirano heš particionisanje
-- Izračunata kolona sa heš funkcijom

CREATE TABLE Orders (
    OrderID BIGINT,
    CustomerID INT,
    OrderDate DATE,
    -- Izračunata kolona za particionisanje
    PartitionKey AS (OrderID % 10) PERSISTED,
    CONSTRAINT PK_Orders PRIMARY KEY (OrderID, PartitionKey)
) ON PS_HashPartition(PartitionKey);

CREATE PARTITION FUNCTION PF_Hash (INT)
AS RANGE RIGHT FOR VALUES (1, 2, 3, 4, 5, 6, 7, 8, 9);
-- Pravi 10 particija (0-9)
```
---

## Održavanje particija {#odrzavanje-particija}

### Obrazac klizećeg prozora {#obrazac-klizeceg-prozora}

Obrazac **klizećeg prozora** (sliding window) održava stalan broj aktivnih particija: dodaju se nove, a uklanjaju stare.

```
╔═══════════════════════════════════════════════════════════╗
║           🎯 OBRAZAC KLIZEĆEG PROZORA 🎯                 ║
╚═══════════════════════════════════════════════════════════╝

MESEC 1: početno stanje
┌──────┬──────┬──────┬──────┬──────┐
│ jan  │ feb  │ mar  │ apr  │ maj  │
└──────┴──────┴──────┴──────┴──────┘

MESEC 2: kraj maja – dodaj jun, ukloni januar
        ┌──────┬──────┬──────┬──────┬──────┐
        │ feb  │ mar  │ apr  │ maj  │ jun  │
        └──────┴──────┴──────┴──────┴──────┘
         ↑ Dodaj novu particiju (jun)
   Ukloni najstariju (jan) ↓

MESEC 3: kraj juna – dodaj jul, ukloni februar
               ┌──────┬──────┬──────┬──────┬──────┐
               │ mar  │ apr  │ maj  │ jun  │ jul  │
               └──────┴──────┴──────┴──────┴──────┘

Održava: pokretni prozor od 5 meseci
Prednosti:
• Stalna veličina skladišta
• Automatsko arhiviranje
• Bez DELETE operacija
```

### Dodavanje novih particija {#dodavanje-novih-particija}

**Način 1: podeli postojeću particiju (SPLIT)**

```sql
-- Dodaj novu particiju za 2025.
ALTER PARTITION SCHEME PS_SalesByYear
NEXT USED FG_Sales_2025;  -- Navedi filegroup za novu particiju

ALTER PARTITION FUNCTION PF_SalesByYear()
SPLIT RANGE ('2025-01-01');

-- Rezultat: nova particija za podatke >= 2025-01-01
```

**Način 2: unapred napravi prazne particije**

```sql
-- Particiona funkcija sa budućim granicama
CREATE PARTITION FUNCTION PF_SalesWithFuture (DATE)
AS RANGE RIGHT FOR VALUES
(
    '2023-01-01', '2024-01-01', '2025-01-01',  -- Aktivne
    '2026-01-01', '2027-01-01'                  -- Buduće (prazne)
);
```

Savet: SPLIT radi najbrže kad je particija koja se deli prazna. Zato je dobro da na kraju uvek postoji jedna prazna particija.

### Uklanjanje starih particija {#uklanjanje-starih-particija}

**Način 1: spoji praznu particiju (MERGE)**

```sql
-- Prvo ukloni/arhiviraj podatke iz najstarije particije
-- Zatim spoji granicu

ALTER PARTITION FUNCTION PF_SalesByYear()
MERGE RANGE ('2020-01-01');

-- Rezultat: spajaju se particije 1 i 2
-- Podaci koji su bili >= 2020 sada su u istoj particiji kao < 2020
```

**Način 2: SWITCH pre MERGE (preporučeno)**

```sql
-- Korak 1: napravi pomoćnu tabelu iste strukture
CREATE TABLE Sales_Archive_2020 (
    -- Ista struktura kao tabela Sales
    SaleID BIGINT,
    SaleDate DATE NOT NULL,
    CustomerID INT,
    Amount DECIMAL(18,2),
    CONSTRAINT PK_Sales_Archive_2020 PRIMARY KEY (SaleID, SaleDate)
) ON FG_Sales_2020;  -- Isti filegroup

-- Korak 2: prebaci particiju u pomoćnu tabelu
ALTER TABLE Sales
SWITCH PARTITION 1 TO Sales_Archive_2020;
-- Trenutna operacija! Podaci se ne pomeraju

-- Korak 3: sada spoji praznu particiju
ALTER PARTITION FUNCTION PF_SalesByYear()
MERGE RANGE ('2020-01-01');

-- Korak 4: arhiviraj ili obriši pomoćnu tabelu
-- Backup Sales_Archive_2020 na traku/blob skladište
-- DROP TABLE Sales_Archive_2020;
```

### Premeštanje particija (SWITCH) {#premestanje-particija}

SWITCH je najjača osobina particionisanja – trenutno premeštanje podataka!

```sql
-- Prebaci particiju 5 iz Sales u arhivsku tabelu
ALTER TABLE Sales
SWITCH PARTITION 5 TO Sales_Archive;

-- Uslovi da SWITCH radi:
-- 1. Obe tabele imaju istu strukturu
-- 2. Obe su na istom filegroup-u (za tu particiju)
-- 3. Ograničenja i indeksi su kompatibilni
-- 4. Nema FK ograničenja koja upućuju na tabelu
```

Ciljna tabela (ili ciljna particija) mora biti prazna. SWITCH menja samo metapodatke, zato traje delić sekunde bez obzira na broj redova.

**Kompletan primer klizećeg prozora:**

```sql
-- Mesečno održavanje klizećeg prozora
-- Pokreće se na kraju svakog meseca

DECLARE @NewMonth DATE = '2024-12-01';
DECLARE @OldMonth DATE = '2024-06-01';

-- Korak 1: dodaj novu particiju za sledeći mesec
ALTER PARTITION SCHEME PS_SalesByMonth
NEXT USED FG_Sales_Current;

ALTER PARTITION FUNCTION PF_SalesByMonth()
SPLIT RANGE (@NewMonth);

-- Korak 2: izbaci staru particiju
CREATE TABLE Sales_Archive_202406 (
    SaleID BIGINT,
    SaleDate DATE NOT NULL,
    CustomerID INT,
    Amount DECIMAL(18,2),
    CONSTRAINT PK_Archive PRIMARY KEY (SaleID, SaleDate)
) ON FG_Sales_Archive;

ALTER TABLE Sales
SWITCH PARTITION $PARTITION.PF_SalesByMonth(@OldMonth)
TO Sales_Archive_202406;

-- Korak 3: spoji granicu stare particije
ALTER PARTITION FUNCTION PF_SalesByMonth()
MERGE RANGE (@OldMonth);

-- Korak 4: arhiviraj stare podatke
BACKUP DATABASE SalesDB
FILEGROUP = 'FG_Sales_Archive'
TO DISK = 'E:\Backups\Sales_202406.bak';

DROP TABLE Sales_Archive_202406;
```

---

## Optimizacija performansi {#optimizacija-performansi}

### Eliminacija particija {#eliminacija-particija}

SQL Server automatski izbacuje nepotrebne particije iz izvršavanja upita (partition elimination).

```sql
-- Upit sa eliminacijom particija
SELECT *
FROM Sales
WHERE SaleDate >= '2023-01-01'
  AND SaleDate < '2023-02-01';

-- Plan izvršavanja pokazuje:
-- Pročitane particije: 1 od 5
-- I/O manji za 80%!
```

Eliminacija radi samo kad se filtrira direktno po particionoj koloni. Ako je kolona umotana u funkciju (npr. `YEAR(SaleDate) = 2023`), SQL Server često mora da pročita sve particije.

**Kako videti eliminaciju particija:**

```sql
-- Pogledaj stvarni plan izvršavanja
-- Traži "Actual Partition Count" i "Estimated Partition Count"

-- Upit nad DMV-ovima za pristup particijama
SELECT
    OBJECT_NAME(i.object_id) AS TableName,
    p.partition_number,
    p.rows,
    fg.name AS FileGroupName
FROM sys.partitions p
JOIN sys.indexes i ON p.object_id = i.object_id
    AND p.index_id = i.index_id
JOIN sys.allocation_units au ON p.partition_id = au.container_id
JOIN sys.filegroups fg ON au.data_space_id = fg.data_space_id
WHERE i.object_id = OBJECT_ID('Sales')
ORDER BY p.partition_number;
```

### Poravnati indeksi {#poravnati-indeksi}

Indekse drži **poravnatim** (aligned) sa particionisanjem tabele, za najbolje performanse.

```sql
-- Poravnat indeks (preporučeno)
CREATE NONCLUSTERED INDEX IX_Sales_Customer
ON Sales(CustomerID, SaleDate)
ON PS_SalesByYear(SaleDate);  -- Ista particiona šema!

-- Neporavnat indeks (izbegavaj ako možeš)
CREATE NONCLUSTERED INDEX IX_Sales_Customer_NonAligned
ON Sales(CustomerID)
ON [PRIMARY];  -- Druga particiona šema
```

**Prednosti poravnatih indeksa:**
- ✅ Održavanje indeksa po particijama
- ✅ Brz SWITCH particija
- ✅ Brži upiti
- ✅ Paralelne operacije

### Statistika po particijama {#statistika-po-particijama}

Statistiku i indekse održavaj po particijama, da održavanje bude brže:

```sql
-- Ažuriraj statistiku za određenu particiju
-- (traži inkrementalnu statistiku: STATISTICS_INCREMENTAL = ON)
UPDATE STATISTICS Sales
WITH RESAMPLE
ON PARTITIONS (5);  -- Samo particija 5

-- Rebuild indeksa za određenu particiju
ALTER INDEX IX_Sales_Customer
ON Sales
REBUILD PARTITION = 5;

-- Prednosti:
-- - Kraći prozor za održavanje
-- - Manje zaključavanja
-- - Particije mogu da se održavaju paralelno
```

---

## Dijagrami {#dijagrami}

### Dijagram 1: arhitektura particionisanja {#dijagram-1}

```
╔═══════════════════════════════════════════════════════════╗
║     🎯 ARHITEKTURA PARTICIONISANJA U SQL SERVERU 🎯      ║
╚═══════════════════════════════════════════════════════════╝

SLOJ APLIKACIJE
       │
       │ SELECT * FROM Sales
       │ WHERE SaleDate = '2023-05-15'
       ▼
┌──────────────────────────────────────────┐
│   OPTIMIZATOR UPITA                      │
│   • Analizira uslov upita                │
│   • Određuje potrebne particije          │
│   • Primenjuje eliminaciju particija     │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│   PARTICIONA FUNKCIJA                    │
│   PF_SalesByYear(DATE)                   │
│   ┌────────────────────────────┐         │
│   │ Granice:                   │         │
│   │ 2020-01-01, 2021-01-01,    │         │
│   │ 2022-01-01, 2023-01-01     │         │
│   └────────────────────────────┘         │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│   PARTICIONA ŠEMA                        │
│   PS_SalesByYear                         │
│   Raspoređuje particije → filegroup-e    │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│   FIZIČKO SKLADIŠTE                      │
├──────────┬──────────┬──────────┬─────────┤
│ FG_2020  │ FG_2021  │ FG_2022  │ FG_2023 │
│ Disk 1   │ Disk 2   │ Disk 3   │ Disk 4  │
│ 250M     │ 250M     │ 250M     │ 250M    │
│ redova   │ redova   │ redova   │ redova  │
└──────────┴──────────┴──────────┴─────────┘
     ↑ Za upit se čita samo ova particija!
```

### Dijagram 2: obrazac klizećeg prozora {#dijagram-2}

```
╔═══════════════════════════════════════════════════════════╗
║        🎯 MESEČNI KLIZEĆI PROZOR, POSTUPAK 🎯            ║
╚═══════════════════════════════════════════════════════════╝

POČETNO STANJE (čuva se 6 meseci)
┌────────┬────────┬────────┬────────┬────────┬────────┐
│  jul   │  avg   │  sep   │  okt   │  nov   │  dec   │
└────────┴────────┴────────┴────────┴────────┴────────┘

KRAJ DECEMBRA – postupak održavanja:

KORAK 1: DODAJ NOVU PARTICIJU
┌────────┬────────┬────────┬────────┬────────┬────────┬────────┐
│  jul   │  avg   │  sep   │  okt   │  nov   │  dec   │  jan   │← SPLIT
└────────┴────────┴────────┴────────┴────────┴────────┴────────┘

KORAK 2: IZBACI NAJSTARIJU
  Arhiva ↓
┌────────┐ ┌────────┬────────┬────────┬────────┬────────┬────────┐
│  jul   │ │  avg   │  sep   │  okt   │  nov   │  dec   │  jan   │
└────────┘ └────────┴────────┴────────┴────────┴────────┴────────┘
  SWITCH   ↑ Glavna tabela

KORAK 3: SPOJI GRANICU
        MERGE ↓
         ┌────────┬────────┬────────┬────────┬────────┬────────┐
         │  avg   │  sep   │  okt   │  nov   │  dec   │  jan   │
         └────────┴────────┴────────┴────────┴────────┴────────┘

KONAČNO STANJE (čuva se 6 meseci)
┌────────┬────────┬────────┬────────┬────────┬────────┐
│  avg   │  sep   │  okt   │  nov   │  dec   │  jan   │
└────────┴────────┴────────┴────────┴────────┴────────┘
```

### Dijagram 3: operacija SWITCH {#dijagram-3}

```
╔═══════════════════════════════════════════════════════════╗
║          🎯 OPERACIJA SWITCH NAD PARTICIJOM 🎯           ║
╚═══════════════════════════════════════════════════════════╝

PRE SWITCH-A
────────────
Glavna tabela (Sales)             Arhivska tabela (Sales_2020)
┌────────────────────────┐        ┌────────────────────────┐
│ Particija 1 (2020)     │        │        (prazna)        │
│ 50 miliona redova      │        │        0 redova        │
│ Filegroup: FG_2020     │        │ Filegroup: FG_2020     │
└────────────────────────┘        └────────────────────────┘

IZVRŠI SWITCH
─────────────
ALTER TABLE Sales SWITCH PARTITION 1 TO Sales_2020;
                    ↓
         Menjaju se samo metapodaci!
         Podaci se ne pomeraju!
         Trenutna operacija!

POSLE SWITCH-A
──────────────
Glavna tabela (Sales)             Arhivska tabela (Sales_2020)
┌────────────────────────┐        ┌────────────────────────┐
│        (prazna)        │        │ Particija 1 (2020)     │
│        0 redova        │        │ 50 miliona redova      │
│ Filegroup: FG_2020     │        │ Filegroup: FG_2020     │
└────────────────────────┘        └────────────────────────┘

Trajanje: < 1 sekunde!
Zaključavanje: samo Sch-M (izmena šeme)
Logovanje: minimalno
```

---

## Dobre prakse {#dobre-prakse}

### Izbor particionog ključa {#izbor-particionog-kljuca}

**Osobine dobrog particionog ključa:**

```
✅ Često se koristi u WHERE uslovima
✅ Podaci su ravnomerno raspoređeni
✅ Stabilan je (ne menja se)
✅ Granice imaju poslovni smisao
✅ Omogućava efikasno arhiviranje

❌ Izbegavaj neravnomernu raspodelu
❌ Izbegavaj kolone koje se često menjaju
❌ Izbegavaj previše particija (drži ih < 1000)
❌ Izbegavaj premalo particija (manje od 10-15)
```

**Primeri:**

```sql
-- ✅ Dobro: kolona datuma za vremenske serije
CREATE PARTITION FUNCTION PF_ByDate (DATE)
AS RANGE RIGHT FOR VALUES ('2023-01-01', '2024-01-01');

-- ✅ Dobro: uzastopni ID sa ravnomernom raspodelom
CREATE PARTITION FUNCTION PF_ByCustomerID (INT)
AS RANGE RIGHT FOR VALUES (1000000, 2000000, 3000000);

-- ❌ Loše: kolona statusa (neravnomerna raspodela)
CREATE PARTITION FUNCTION PF_ByStatus (VARCHAR(20))
AS RANGE RIGHT FOR VALUES ('Active', 'Inactive');
-- Problem: 99% podataka u 'Active', 1% u 'Inactive'

-- ❌ Loše: kolona koja se menja
CREATE PARTITION FUNCTION PF_ByLastModified (DATETIME)
AS RANGE RIGHT FOR VALUES (...);
-- Problem: redovi se pri izmeni sele između particija
```

### Strategija za filegroup-e {#strategija-za-filegroup-e}

**Strategija 1: poseban filegroup za svaku particiju (najbolje za velike baze)**

```sql
-- Svaka particija na drugom filegroup-u
-- Prednosti:
-- - Backup/restore pojedinačnih particija
-- - Raspored po različitim diskovima radi raspodele I/O
-- - Lakše upravljanje

CREATE PARTITION SCHEME PS_Advanced
AS PARTITION PF_SalesByYear
TO (FG_2020, FG_2021, FG_2022, FG_2023, FG_2024);
```

**Strategija 2: sve na PRIMARY (najjednostavnije)**

```sql
-- Sve particije na PRIMARY
-- Prednosti:
-- - Jednostavnije upravljanje
-- - Dobro za manje baze
-- - I dalje se dobija brzina upita

CREATE PARTITION SCHEME PS_Simple
AS PARTITION PF_SalesByYear
ALL TO ([PRIMARY]);
```

**Strategija 3: vrući/topli/hladni podaci (skladište u slojevima)**

```sql
-- Novi podaci na brzom SSD-u, stari na sporom HDD-u
CREATE PARTITION SCHEME PS_Tiered
AS PARTITION PF_SalesByYear
TO (
    FG_Cold_HDD,      -- podaci 2020
    FG_Warm_HDD,      -- podaci 2021
    FG_Warm_SSD,      -- podaci 2022
    FG_Hot_SSD,       -- podaci 2023
    FG_Hot_SSD        -- podaci 2024+
);
```

### Poravnanje indeksa {#poravnanje-indeksa}

**Indekse uvek poravnaj sa particionisanjem tabele:**

```sql
-- ✅ Poravnat indeks (preporučeno)
CREATE INDEX IX_Aligned
ON Sales(CustomerID, SaleDate)
ON PS_SalesByYear(SaleDate);
-- Prednosti: održavanje po particijama, brži SWITCH

-- ❌ Neporavnat (izbegavaj)
CREATE INDEX IX_NonAligned
ON Sales(CustomerID)
ON [PRIMARY];
-- Problem: SWITCH particija ne radi, sporije održavanje
```

### Praćenje i održavanje {#pracenje-i-odrzavanje}

**Upit za informacije o particijama:**

```sql
-- Detalji particija
SELECT
    OBJECT_NAME(p.object_id) AS TableName,
    p.partition_number AS PartitionNum,
    prv.value AS BoundaryValue,
    p.rows AS RowCount,
    au.total_pages * 8 / 1024 AS SizeMB,
    fg.name AS FileGroupName
FROM sys.partitions p
LEFT JOIN sys.partition_range_values prv
    ON p.partition_id = prv.boundary_id
JOIN sys.allocation_units au
    ON p.partition_id = au.container_id
JOIN sys.filegroups fg
    ON au.data_space_id = fg.data_space_id
WHERE p.object_id = OBJECT_ID('Sales')
  AND p.index_id IN (0,1)  -- Heap ili klasterovani indeks
ORDER BY p.partition_number;
```

**Praćenje veličine particija:**

```sql
-- Upozorenje ako particija pređe prag
WITH PartitionSizes AS (
    SELECT
        p.partition_number,
        SUM(au.total_pages) * 8 / 1024 AS SizeMB
    FROM sys.partitions p
    JOIN sys.allocation_units au
        ON p.partition_id = au.container_id
    WHERE p.object_id = OBJECT_ID('Sales')
    GROUP BY p.partition_number
)
SELECT *
FROM PartitionSizes
WHERE SizeMB > 10000  -- Upozorenje ako je > 10GB
ORDER BY partition_number;
```

---

## Česti scenariji {#cesti-scenariji}

### Arhiviranje podataka po vremenu {#arhiviranje-po-vremenu}

**Scenario:** online se čuvaju 2 godine podataka, starije se arhivira

```sql
-- Početno podešavanje
CREATE PARTITION FUNCTION PF_OrderArchive (DATE)
AS RANGE RIGHT FOR VALUES
(
    '2022-01-01',  -- Stari podaci
    '2023-01-01',  -- Prošla godina
    '2024-01-01'   -- Tekuća godina
);

CREATE PARTITION SCHEME PS_OrderArchive
AS PARTITION PF_OrderArchive
TO (FG_Archive, FG_History, FG_Current, FG_Current);

-- Mesečni posao održavanja
-- Dodaj novi mesec, arhiviraj stari
DECLARE @NewMonth DATE = DATEADD(MONTH, 1, EOMONTH(GETDATE()));
DECLARE @ArchiveMonth DATE = DATEADD(YEAR, -2, DATEADD(MONTH, 1, EOMONTH(GETDATE())));

-- Dodaj novu particiju
ALTER PARTITION SCHEME PS_OrderArchive NEXT USED FG_Current;
ALTER PARTITION FUNCTION PF_OrderArchive() SPLIT RANGE (@NewMonth);

-- Arhiviraj staru particiju
-- SWITCH u arhivsku tabelu, backup, MERGE
```

### Aplikacije za više klijenata (multi-tenant) {#multi-tenant}

**Scenario:** podaci se razdvajaju po ID-ju klijenta (tenant), radi izolacije i brzine

```sql
-- Particionisanje po opsezima TenantID
CREATE PARTITION FUNCTION PF_ByTenant (INT)
AS RANGE RIGHT FOR VALUES
(
    1000,  -- Klijenti 1-999
    2000,  -- Klijenti 1000-1999
    3000,  -- Klijenti 2000-2999
    4000   -- Klijenti 3000-3999
);

CREATE TABLE CustomerData (
    DataID BIGINT IDENTITY,
    TenantID INT NOT NULL,
    CustomerName NVARCHAR(200),
    Data XML,
    CONSTRAINT PK_Data PRIMARY KEY (DataID, TenantID)
) ON PS_ByTenant(TenantID);

-- Prednosti:
-- - Izolacija podataka klijenata
-- - Backup/restore po klijentu
-- - Lakša migracija klijenta
-- - Brži upiti zahvaljujući eliminaciji particija
```

### Geografska raspodela podataka {#geografska-raspodela}

**Scenario:** particionisanje po regionu za aplikaciju u više regiona

```sql
-- Mapiranje regiona na brojeve particija
-- 1=US, 2=EU, 3=APAC, 4=ostalo

CREATE PARTITION FUNCTION PF_ByRegion (TINYINT)
AS RANGE RIGHT FOR VALUES (2, 3, 4);

CREATE PARTITION SCHEME PS_ByRegion
AS PARTITION PF_ByRegion
TO (FG_US, FG_EU, FG_APAC, FG_Other);

CREATE TABLE Orders (
    OrderID BIGINT,
    RegionID TINYINT NOT NULL,
    OrderDate DATE,
    CustomerID INT,
    CONSTRAINT PK_Orders PRIMARY KEY (OrderID, RegionID)
) ON PS_ByRegion(RegionID);

-- Filegroup-i mogu da budu na diskovima/skladištu
-- prilagođenom svakom regionu
```

---

## Rešavanje problema {#resavanje-problema}

### Problemi sa performansama {#problemi-sa-performansama}

**Problem: upiti su i dalje spori posle particionisanja**

**Dijagnoza:**

```sql
-- Proveri da li eliminacija particija radi
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT *
FROM Sales
WHERE SaleDate = '2023-05-15';

-- U stvarnom planu izvršavanja traži:
-- - "Actual Partition Count: 1" (dobro)
-- - sve particije (loše – nema eliminacije)
```

**Rešenja:**

```sql
-- ✅ Uključi particioni ključ u WHERE
SELECT * FROM Sales
WHERE SaleDate >= '2023-01-01';  -- Dobro

-- ❌ Izbegavaj funkcije nad particionim ključem
SELECT * FROM Sales
WHERE YEAR(SaleDate) = 2023;  -- Loše – nema eliminacije

-- ✅ Koristi SARGable uslove (koji mogu da koriste indeks)
SELECT * FROM Sales
WHERE SaleDate >= '2023-01-01'
  AND SaleDate < '2024-01-01';  -- Dobro
```

### Neravnomerne particije {#neravnomerne-particije}

**Problem: jedna particija je mnogo veća od ostalih**

**Dijagnoza:**

```sql
-- Veličine particija
SELECT
    p.partition_number,
    p.rows,
    au.total_pages * 8 / 1024 AS SizeMB,
    CAST(100.0 * p.rows / SUM(p.rows) OVER() AS DECIMAL(5,2)) AS PctOfTotal
FROM sys.partitions p
JOIN sys.allocation_units au ON p.partition_id = au.container_id
WHERE p.object_id = OBJECT_ID('Sales')
  AND p.index_id IN (0,1)
ORDER BY p.rows DESC;
```

**Rešenja:**

- Prilagodi granice particija
- Podeli (SPLIT) velike particije
- Razmotri drugi particioni ključ
- Arhiviraj istorijske podatke

### Zaključavanja (lock contention) {#zakljucavanja}

**Problem: SWITCH particija je blokiran**

**Dijagnoza:**

```sql
-- Proveri blokiranja
SELECT
    blocking.session_id AS BlockingSessionId,
    blocked.session_id AS BlockedSessionId,
    blocked.wait_type,
    blocked.wait_time,
    blocked.wait_resource
FROM sys.dm_exec_requests blocked
JOIN sys.dm_exec_requests blocking
    ON blocked.blocking_session_id = blocking.session_id
WHERE blocked.blocking_session_id > 0;
```

**Rešenja:**

```sql
-- Proveri da nema aktivnih transakcija nad tabelom
-- Privremeno isključi strane ključeve
ALTER TABLE Orders NOCHECK CONSTRAINT ALL;

-- Izvrši SWITCH
ALTER TABLE Sales SWITCH PARTITION 5 TO Sales_Archive;

-- Ponovo uključi ograničenja
ALTER TABLE Orders CHECK CONSTRAINT ALL;
```

Od SQL Server 2014 možeš da koristiš i `WAIT_AT_LOW_PRIORITY`, da SWITCH ne blokira ostale upite dok čeka na zaključavanje.

---

## Zaključak {#zakljucak}

Particionisanje tabela u SQL Serveru je moćna mogućnost za upravljanje velikim tabelama, brže upite i jednostavnije održavanje. Kad ogromne tabele podeliš na manje particije, dobijaš:

### Pregled glavnih prednosti

**Performanse:**
- Eliminacija particija drastično smanjuje I/O
- Paralelne operacije nad više particija
- Brže održavanje indeksa po particijama

**Upravljivost:**
- Trenutno arhiviranje podataka pomoću SWITCH
- Backup i restore na nivou particija (filegroup-a)
- Klizeći prozor za automatizovano održavanje

**Skalabilnost:**
- Efikasan rad sa milijardama redova
- Rast bez pada performansi kako raste broj particija
- Bolje korišćenje resursa

### Smernice za implementaciju

1. **Počni jednostavno:** kreni od godišnjih ili mesečnih particija
2. **Prvo izmeri:** uporedi performanse pre i posle particionisanja
3. **Poravnaj indekse:** drži indekse poravnate sa particionisanjem tabele
4. **Redovno prati:** veličine particija i brzinu upita
5. **Automatizuj održavanje:** poslovi (job-ovi) za klizeći prozor
6. **Isplaniraj filegroup-e:** posebni filegroup-i daju fleksibilnost

### Kada koristiti particionisanje

**Dobri kandidati:**
- ✅ Tabele > 100 miliona redova
- ✅ Istorijski podaci / vremenske serije
- ✅ Redovne potrebe za arhiviranjem
- ✅ Poznati obrasci upita po particionom ključu

**Ne preporučuje se:**
- ❌ Male tabele (< 10 miliona redova)
- ❌ Particioni ključ koji se često menja
- ❌ Nema jasne granice za particije
- ❌ Nasumičan pristup podacima

Zapamti: do SQL Server 2016 SP1 particionisanje je bilo dostupno samo u **Enterprise ediciji**; danas radi u svim edicijama, kao i u Azure SQL Database. Za velike sisteme se uglavnom isplati, ali proceni svoje potrebe i obrasce opterećenja.

---

## Dodatno čitanje {#dodatno-citanje}

### Zvanična dokumentacija
- [SQL Server Partitioned Tables and Indexes](https://docs.microsoft.com/sql/relational-databases/partitions/partitioned-tables-and-indexes) – zvanična Microsoft dokumentacija
- [Partition Function](https://docs.microsoft.com/sql/t-sql/statements/create-partition-function-transact-sql) – sintaksa CREATE PARTITION FUNCTION
- [Partition Scheme](https://docs.microsoft.com/sql/t-sql/statements/create-partition-scheme-transact-sql) – sintaksa CREATE PARTITION SCHEME

### Dobre prakse
- [SQL Server Partitioning Best Practices](https://www.sqlshack.com/table-partitioning-in-sql-server/) – sveobuhvatan vodič
- [Sliding Window Pattern](https://docs.microsoft.com/sql/relational-databases/partitions/manage-partition-wizard) – implementacija klizećeg prozora
- [Partition Switching](https://www.sqlskills.com/blogs/paul/partition-switching/) – vodič Pola Rendala (Paul Randal)

### Podešavanje performansi
- [Partition Elimination](https://www.brentozar.com/archive/2012/03/partition-elimination/) – Brent Ozar o optimizaciji
- [Aligned Indexes](https://www.sqlskills.com/blogs/kimberly/partitioning-and-indexes/) – Kimberly Tripp o poravnanju indeksa
- [Statistics on Partitioned Tables](https://docs.microsoft.com/sql/relational-databases/statistics/statistics#statistics-for-partitioned-tables) – upravljanje statistikom

### Alati i skripte
- [Partition Management Scripts](https://github.com/Microsoft/sql-server-samples/tree/master/samples/features/partitioning) – Microsoft primeri
- [sp_BlitzIndex](https://www.brentozar.com/blitz/) – alat za analizu particija
- [DBA Tools](https://dbatools.io/) – PowerShell za upravljanje particijama

### Studije slučaja
- [Stack Overflow Partitioning](https://www.brentozar.com/archive/2018/07/how-stack-overflow-caches-apps-for-a-multi-tenant-application/) – primer iz prakse
- [Azure SQL Database Partitioning](https://docs.microsoft.com/azure/azure-sql/database/elastic-database-partitioning) – obrasci u oblaku

---

**Srećno sa particionisanjem! 🚀**

*Ovaj članak je moj put učenja particionisanja tabela u SQL Serveru. Nadam se da će ti pomoći da napraviš skalabilne i brze baze podataka.*
