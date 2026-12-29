# Czym jest silnik w MySQL?

Silnik (ang.: storage engine) to część MySQL, która odpowiada za przechowywanie danych tabeli oraz ich zapis i odczyt.

Gdy wysyłamy zapytanie, MySQL najpierw sprawdza jego składnię i planuje, jak je wykonać. Potem prosi silnik danej tabeli
o odczytanie lub zapisanie konkretnych wierszy. To silnik decyduje między innymi o tym:

- czy dane trafią na dysk, czy tylko do pamięci RAM
- czy tabela obsługuje transakcje i klucze obce
- czy podczas zapisu blokowana jest cała tabela, czy tylko pojedyncze wiersze

Silnik wybieramy osobno dla każdej tabeli, więc w jednej bazie mogą obok siebie istnieć tabele z różnymi silnikami.
Podstawowe zapytania, jak `SELECT` i `INSERT`, piszemy dla nich tak samo.

Poradnik dotyczy MySQL 8.4 i w tej wersji zostały sprawdzone przykłady. Domyślnym silnikiem jest w niej InnoDB.

# Dlaczego jest więcej niż jeden silnik?

Wyobraźmy sobie sklep internetowy, który przechowuje różne rodzaje danych:

- Zamówienia nie mogą zginąć ani zapisać się w połowie, potrzebujemy więc transakcji.
- Podręczne dane, które w każdej chwili możemy obliczyć od nowa, mają być przede wszystkim szybko dostępne. Ich utrata nie
  jest problemem.
- Stare logi prawie nigdy nie są czytane, za to powinny zajmować jak najmniej miejsca.

Trudno spełnić wszystkie te wymagania naraz. Transakcje wymagają dodatkowej pracy przy zapisie, dane trzymane tylko w
pamięci RAM znikają po restarcie, a mocno skompresowane trudniej zmieniać. Dlatego każdy silnik idzie na inny kompromis.

Podobnie jest w kuchni. Jedzenie możemy trzymać w lodówce, w zamrażarce albo na blacie. Na blacie mamy je pod ręką, ale
szybko się zepsuje. W zamrażarce przetrwa długo, ale trzeba je rozmrozić. Żadne z tych miejsc nie jest najlepsze do
wszystkiego.

W praktyce większość tabel powinna używać InnoDB, a po inny silnik sięgamy dopiero, gdy mamy konkretny powód.

# Jakie silniki są dostępne?

| Silnik               | Do czego służy                                                               | Transakcje | Dostępny od razu?               |
|----------------------|------------------------------------------------------------------------------|------------|---------------------------------|
| InnoDB               | Domyślny silnik, odpowiedni do większości tabel                              | Tak        | Tak                             |
| MyISAM               | Dane głównie do odczytu, spotykany w starszych projektach                    | Nie        | Tak                             |
| MEMORY               | Dane tymczasowe w pamięci RAM, po restarcie serwera tabela jest pusta        | Nie        | Tak                             |
| CSV                  | Dane w pliku tekstowym CSV, przydatny przy wymianie danych z innym programem | Nie        | Tak                             |
| ARCHIVE              | Skompresowane dane archiwalne, bez możliwości użycia `UPDATE` i `DELETE`     | Nie        | Tak                             |
| BLACKHOLE            | Przyjmuje dane, ale ich nie zapisuje, używany przy replikacji                | Nie        | Tak                             |
| MERGE (`MRG_MYISAM`) | Łączy kilka tabel MyISAM o identycznej budowie w jedną                       | Nie        | Tak                             |
| FEDERATED            | Daje dostęp do tabeli na innym serwerze MySQL                                | Nie        | Nie, trzeba go włączyć          |
| NDB (`NDBCLUSTER`)   | Dane rozłożone na wiele serwerów, tak by awaria jednego nie zatrzymała bazy  | Tak        | Nie, używa go MySQL NDB Cluster |

Kolumna "Dostępny od razu?" opisuje oficjalny obraz Dockera `mysql:8.4`. W innych instalacjach może być inaczej, dlatego
najlepiej sprawdzić to na własnym serwerze:

```sql
SHOW ENGINES;
```

W kolumnie `Support` zobaczymy jedną z wartości:

- `DEFAULT`, silnik jest dostępny i domyślny
- `YES`, silnik jest dostępny
- `NO` lub `DISABLED`, silnika nie możemy użyć

Na liście jest też `PERFORMANCE_SCHEMA`. To wewnętrzny silnik, w którym MySQL trzyma statystyki swojego działania, nie
tworzymy w nim własnych tabel. W dokumentacji można jeszcze trafić na silnik EXAMPLE, ale jest to tylko wzór dla
programistów piszących własne silniki i nie przechowuje żadnych danych.

# Jak sprawdzić silnik tabeli?

Silniki wszystkich tabel w bazie `shop` sprawdzimy tak:

```sql
SELECT TABLE_NAME, ENGINE
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'shop';
```

| TABLE_NAME   | ENGINE |
|--------------|--------|
| product      | InnoDB |
| product_view | MyISAM |

# Jak wybrać lub zmienić silnik?

**Przy tworzeniu tabeli**

Silnik podajemy na końcu polecenia `CREATE TABLE`:

```sql
CREATE TABLE product_view (
    product_id INT NOT NULL,
    viewed_at DATETIME NOT NULL
) ENGINE = MyISAM;
```

Jeśli pominiemy `ENGINE`, tabela dostanie silnik domyślny, czyli InnoDB.

**W istniejącej tabeli**

Używamy `ALTER TABLE`, dane zostaną przeniesione do nowego silnika:

```sql
ALTER TABLE product_view ENGINE = InnoDB;
```

**Zmiana silnika domyślnego**

Możemy go zmienić dla bieżącego połączenia z bazą:

```sql
SET SESSION default_storage_engine = MyISAM;
```

Od teraz tabele tworzone w tym połączeniu bez podania `ENGINE` będą używać MyISAM. Istniejące tabele się nie zmienią.
Aby ustawić silnik domyślny dla całego serwera, dodajemy opcję w pliku konfiguracyjnym `my.cnf` i uruchamiamy serwer
ponownie:

```ini
[mysqld]
default-storage-engine = MyISAM
```

# O czym trzeba pamiętać przy zmianie silnika?

**1. Zmiana silnika blokuje zapis do tabeli**

Przy zmianie silnika na inny MySQL kopiuje wszystkie wiersze do nowej tabeli. W tym czasie z tabeli można czytać, ale
zapisy muszą czekać. Przy dużej tabeli może to długo potrwać i wymaga dodatkowego miejsca na dysku.

**2. Możemy stracić możliwości poprzedniego silnika**

Po zmianie z InnoDB na MyISAM tabela przestaje obsługiwać transakcje. `ROLLBACK` nie zwróci błędu, a jedynie
ostrzeżenie, ale dodane wiersze zostaną w tabeli.

**3. Klucze obce blokują zmianę**

Jeśli tabela InnoDB ma klucz obcy albo inna tabela się do niej odwołuje, zmiana na MyISAM zakończy się błędem:

```text
Cannot change table's storage engine because the table participates in a foreign key constraint.
```

Groźniejsze jest utworzenie od razu tabeli MyISAM z kluczem obcym. MySQL nie zgłosi wtedy ani błędu, ani ostrzeżenia, po
prostu pominie ten klucz.

**4. Nie każda tabela pasuje do każdego silnika**

Silniki mają własne ograniczenia. Na przykład w CSV wszystkie kolumny muszą być `NOT NULL`, a tabela nie może mieć
indeksów. Jeśli tabela nie spełnia wymagań silnika, MySQL zwróci błąd.

# Silniki po kolei

## InnoDB

InnoDB to domyślny silnik i najlepszy wybór dla większości tabel, na przykład z użytkownikami, zamówieniami czy
produktami.

Najważniejsze cechy:

- Obsługuje [transakcje](../transactions/transactions.md), więc kilka zmian możemy zapisać albo wycofać razem.
- Po awarii serwera sam przywraca dane do poprawnego stanu.
- Obsługuje klucze obce.
- Potrafi blokować pojedyncze wiersze, dzięki czemu wiele osób może jednocześnie zmieniać różne rekordy tej samej tabeli.

Zobaczmy, jak działa wycofanie zmian:

```sql
CREATE TABLE account (
    id INT PRIMARY KEY,
    balance INT NOT NULL
) ENGINE = InnoDB;

INSERT INTO account VALUES (1, 100);

START TRANSACTION;
UPDATE account SET balance = balance - 50 WHERE id = 1;
ROLLBACK;

SELECT balance FROM account WHERE id = 1; -- 100
```

InnoDB układa wiersze według klucza głównego. Nazywa się to indeksem klastrowym (ang.: clustered index). Dlatego
wyszukiwanie po kluczu głównym jest szybkie, a każda tabela powinna go mieć. Jeśli go nie podamy, InnoDB użyje
pierwszego indeksu `UNIQUE`, którego wszystkie kolumny są `NOT NULL`, a gdy takiego nie ma, utworzy własny, ukryty.

## MyISAM

MyISAM to starszy silnik, następca nieistniejącego już ISAM. Dziś spotkamy go głównie w starszych projektach.

Każda tabela ma dwa główne pliki: `.MYD` z danymi i `.MYI` z indeksami. MyISAM zapamiętuje też dokładną liczbę wierszy,
więc `SELECT COUNT(*) FROM country` bez `WHERE` zwraca wynik od razu, bez czytania tabeli.

Ma jednak poważne wady:

- Nie obsługuje transakcji ani kluczy obcych.
- Przy `UPDATE` i `DELETE` blokuje całą tabelę, więc pozostali muszą czekać, nawet jeśli chcą zmienić inny wiersz.
- Po awarii serwera tabela może być uszkodzona.

Stan tabeli sprawdzamy pierwszym poleceniem, a uszkodzoną naprawiamy drugim:

```sql
CHECK TABLE country;
REPAIR TABLE country;
```

Naprawa nie zawsze odzyska wszystkie dane, dlatego nie zastępuje kopii zapasowej. W nowych tabelach lepiej wybrać
InnoDB.

## MEMORY

MEMORY trzyma wszystkie dane w pamięci RAM. Pasuje do danych tymczasowych, które możemy łatwo odtworzyć, na przykład do
wyliczonego rankingu produktów:

```sql
CREATE TABLE product_ranking (
    product_id INT PRIMARY KEY,
    points INT NOT NULL
) ENGINE = MEMORY;
```

Po restarcie serwera tabela nadal istnieje, ale jest pusta. Trzeba też pamiętać o innych ograniczeniach:

- Domyślnie tabela może zająć najwyżej 16 MB, zmienia to ustawienie `max_heap_table_size`.
- Nie można użyć kolumn `TEXT` i `BLOB`.
- `VARCHAR(255)` zajmuje zawsze tyle miejsca, ile najdłuższa możliwa wartość, nawet gdy zapiszemy w nim jedno słowo.
- Zapis blokuje całą tabelę, więc przy wielu jednoczesnych zapisach MEMORY może być wolniejszy, niż się spodziewamy.

Domyślnie MEMORY używa indeksu typu `HASH`. Jest on szybki przy szukaniu konkretnej wartości (`=`), ale nie pomaga przy
zakresach, na przykład `points > 10`. Do nich tworzymy indeks z dopiskiem `USING BTREE`.

## CSV

CSV zapisuje wiersze w zwykłym pliku tekstowym, w którym wartości są oddzielone przecinkami:

```sql
CREATE TABLE price_export (
    product_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
) ENGINE = CSV;

INSERT INTO price_export VALUES (1, 'Kubek', 29.99), (2, 'Talerz', 45.00);
```

W folderze bazy na serwerze powstanie plik `price_export.CSV`:

```text
1,"Kubek",29.99
2,"Talerz",45.00
```

Taki plik otworzymy na przykład w arkuszu kalkulacyjnym. Tabela nie może mieć jednak indeksów, nawet klucza głównego, a
wszystkie kolumny muszą być `NOT NULL`. Dlatego dane, na których pracuje aplikacja, trzymamy w InnoDB, a CSV używamy
tylko do ich wymiany.

## ARCHIVE

ARCHIVE kompresuje dane, dzięki czemu zajmują mało miejsca. Pasuje do dużych zbiorów, które tylko dopisujemy i rzadko
czytamy, na przykład do starych logów:

```sql
CREATE TABLE log_archive (
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL
) ENGINE = ARCHIVE;
```

W naszym teście 200 000 podobnych do siebie logów zajęło:

| Silnik  | Rozmiar pliku |
|---------|---------------|
| InnoDB  | 24,1 MB       |
| ARCHIVE | 1,4 MB        |

Przy innych danych różnica może być mniejsza, bo powtarzające się teksty kompresują się wyjątkowo dobrze.

Ceną jest brak `UPDATE` i `DELETE`, oba polecenia kończą się błędem. Indeks możemy założyć tylko na kolumnie
`AUTO_INCREMENT`, więc szukanie po innych kolumnach wymaga przejrzenia całej tabeli.

## BLACKHOLE

BLACKHOLE, czyli "czarna dziura", przyjmuje dane, ale ich nie zapisuje:

```sql
CREATE TABLE event (id INT NOT NULL) ENGINE = BLACKHOLE;

INSERT INTO event VALUES (1), (2);

SELECT * FROM event; -- brak wyników
```

Brzmi to bezużytecznie, ale przydaje się przy replikacji (ang.: replication), czyli kopiowaniu zmian z jednego serwera
na inne. MySQL może zapisać zmiany w dzienniku binarnym (ang.: binary log), z którego korzystają pozostałe serwery, mimo
że sama tabela pozostaje pusta. Serwer z takimi tabelami może więc tylko przekazywać zmiany dalej. Innym zastosowaniem
jest sprawdzanie, czy plik z kopią bazy ma poprawną składnię.

Nigdy nie zmieniajmy na BLACKHOLE silnika tabeli z potrzebnymi danymi. Dokumentacja podaje, że `ALTER TABLE` na to nie
pozwala, ale w wersji 8.4 polecenie wykonało się bez błędu, a wszystkie wiersze zniknęły.

## MERGE

MERGE, nazywany też `MRG_MYISAM`, pozwala czytać kilka tabel MyISAM tak, jakby były jedną. Tabele muszą mieć te same
kolumny i indeksy. Wyobraźmy sobie, że sprzedaż z każdego roku trzymamy osobno:

```sql
CREATE TABLE sale_2024 (
    id INT NOT NULL,
    amount INT NOT NULL,
    INDEX (id)
) ENGINE = MyISAM;

CREATE TABLE sale_2025 LIKE sale_2024;

CREATE TABLE sale_all (
    id INT NOT NULL,
    amount INT NOT NULL,
    INDEX (id)
) ENGINE = MERGE UNION = (sale_2024, sale_2025) INSERT_METHOD = LAST;
```

`SELECT * FROM sale_all` zwróci sprzedaż z obu lat. `INSERT_METHOD = LAST` oznacza, że nowe wiersze trafią do ostatniej
tabeli z listy, czyli `sale_2025`. Bez tej opcji nie możemy dodawać wierszy przez `sale_all`.

Tabela MERGE nie ma własnych danych, więc `DROP TABLE sale_all` nie usunie sprzedaży. Nie pilnuje też, żeby wartości
były unikalne we wszystkich tabelach naraz, `id` równe 1 może wystąpić w każdej z nich.

W nowych projektach zamiast MERGE lepiej rozważyć partycjonowanie (ang.: partitioning), czyli podział jednej tabeli na
części. Działa ono z InnoDB.

## FEDERATED

FEDERATED pozwala korzystać z tabeli, która leży na innym serwerze MySQL. Lokalnie nie przechowujemy żadnych danych,
każde zapytanie trafia do zdalnej tabeli.

Silnik jest domyślnie wyłączony. Włączamy go w `my.cnf` i uruchamiamy serwer ponownie:

```ini
[mysqld]
federated
```

Załóżmy, że na serwerze `warehouse.example.com` istnieje już tabela `stock`. U siebie tworzymy tabelę o takich samych
kolumnach i podajemy adres:

```sql
CREATE TABLE stock (
    product_id INT NOT NULL PRIMARY KEY,
    quantity INT NOT NULL
) ENGINE = FEDERATED
CONNECTION = 'mysql://shop:secret@warehouse.example.com:3306/warehouse/stock';
```

Od teraz `SELECT` i `UPDATE` na tabeli `stock` działają na zdalnych danych. Warto pamiętać, że:

- Transakcje nie działają. Po `ROLLBACK` zmiana w zdalnej tabeli zostaje.
- Hasło jest zapisane w definicji tabeli i widać je w wyniku `SHOW CREATE TABLE`.
- Zapytanie, które nie może użyć indeksu, pobiera przez sieć wszystkie wiersze zdalnej tabeli.
- `DROP TABLE` usuwa tylko lokalną tabelę, zdalne dane zostają.

## NDB

NDB to silnik używany w MySQL NDB Cluster, czyli wersji MySQL działającej na wielu serwerach. Dane są rozłożone pomiędzy
węzły danych (ang.: data nodes) i przechowywane głównie w pamięci RAM. Gdy jeden węzeł ulegnie awarii, klaster może
pracować dalej.

Przy tworzeniu tabeli podajemy `ENGINE = NDBCLUSTER`, ale zadziała to tylko na serwerze podłączonym do działającego
klastra.

NDB obsługuje transakcje i klucze obce, ale tylko jeden poziom izolacji, `READ COMMITTED`. InnoDB obsługuje wszystkie
cztery.

Klaster składa się z kilku rodzajów węzłów, które trzeba uruchomić i utrzymać. Ma sens w systemach, w których nawet
krótka przerwa jest dużym problemem. Zwykłej aplikacji wystarczy InnoDB.

# Źródła

- [MySQL 8.4: Alternative Storage Engines](https://dev.mysql.com/doc/refman/8.4/en/storage-engines.html)
- [MySQL 8.4: Overview of MySQL Storage Engine Architecture](https://dev.mysql.com/doc/refman/8.4/en/pluggable-storage-overview.html)
- [MySQL 8.4: Setting the Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/storage-engine-setting.html)
- [MySQL 8.4: ALTER TABLE](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html)
- [MySQL 8.4: Converting Tables from MyISAM to InnoDB](https://dev.mysql.com/doc/refman/8.4/en/converting-tables-to-innodb.html)
- [MySQL 8.4: Introduction to InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html)
- [MySQL 8.4: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [MySQL 8.4: The MyISAM Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/myisam-storage-engine.html)
- [MySQL 8.4: How to Repair MyISAM Tables](https://dev.mysql.com/doc/refman/8.4/en/myisam-repair.html)
- [MySQL 8.4: Internal Locking Methods](https://dev.mysql.com/doc/refman/8.4/en/internal-locking.html)
- [MySQL 8.4: Aggregate Function Descriptions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL 8.4: The MEMORY Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/memory-storage-engine.html)
- [MySQL 8.4: CSV Storage Engine Limitations](https://dev.mysql.com/doc/refman/8.4/en/se-csv-limitations.html)
- [MySQL 8.4: The ARCHIVE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/archive-storage-engine.html)
- [MySQL 8.4: The BLACKHOLE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/blackhole-storage-engine.html)
- [MySQL 8.4: The MERGE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/merge-storage-engine.html)
- [MySQL 8.4: The FEDERATED Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/federated-storage-engine.html)
- [MySQL 8.4: MySQL NDB Cluster](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster.html)
- [MySQL 8.4: MERGE Table Advantages and Disadvantages](https://dev.mysql.com/doc/refman/8.4/en/merge-table-advantages.html)
- [MySQL 8.4: Creating a FEDERATED Table Using CONNECTION](https://dev.mysql.com/doc/refman/8.4/en/federated-create-connection.html)
- [MySQL 8.4: FEDERATED Storage Engine Notes and Tips](https://dev.mysql.com/doc/refman/8.4/en/federated-usagenotes.html)
- [MySQL 8.4: Differences Between the NDB and InnoDB Storage Engines](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-ndb-innodb-engines.html)
- [MySQL 8.4: Limits Relating to Transaction Handling in NDB Cluster](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-limitations-transactions.html)
