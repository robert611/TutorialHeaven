### Czym jest silnik w MySQL?

Silnik (ang.: storage engine) to część MySQL, która odpowiada za przechowywanie danych tabeli oraz ich zapis i odczyt.

Gdy wysyłamy zapytanie, MySQL najpierw sprawdza jego składnię i planuje, jak je wykonać. Potem prosi silnik danej tabeli
o odczytanie lub zapisanie konkretnych wierszy. To silnik decyduje między innymi o tym:

- czy dane trafią na dysk, czy tylko do pamięci RAM
- czy tabela obsługuje transakcje i klucze obce
- czy podczas zapisu blokowana jest cała tabela, czy tylko pojedyncze wiersze

Silnik wybieramy osobno dla każdej tabeli, więc w jednej bazie mogą obok siebie istnieć tabele z różnymi silnikami. Podstawowe
zapytania, jak `SELECT` i `INSERT`, piszemy dla nich tak samo.

Poradnik dotyczy MySQL 8.4 i w tej wersji zostały sprawdzone przykłady. Domyślnym silnikiem jest w niej InnoDB.

### Dlaczego jest więcej niż jeden silnik?

Wyobraźmy sobie sklep internetowy, który przechowuje różne rodzaje danych:

- Zamówienia nie mogą zginąć ani zapisać się w połowie, potrzebujemy więc transakcji.
- Podręczne dane, które w każdej chwili możemy obliczyć od nowa, mają być przede wszystkim szybko dostępne. Ich utrata nie
  jest problemem.
- Stare logi prawie nigdy nie są czytane, za to powinny zajmować jak najmniej miejsca.

Trudno spełnić wszystkie te wymagania naraz. Transakcje wymagają dodatkowej pracy przy zapisie, dane trzymane tylko w pamięci
RAM znikają po restarcie, a mocno skompresowane trudniej zmieniać. Dlatego każdy silnik idzie na inny kompromis.

Podobnie jest w kuchni. Jedzenie możemy trzymać w lodówce, w zamrażarce albo na blacie. Na blacie mamy je pod ręką, ale
szybko się zepsuje. W zamrażarce przetrwa długo, ale trzeba je rozmrozić. Żadne z tych miejsc nie jest najlepsze do
wszystkiego.

W praktyce większość tabel powinna używać InnoDB, a po inny silnik sięgamy dopiero, gdy mamy konkretny powód.

### Jakie silniki są dostępne?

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

### Jak sprawdzić silnik tabeli?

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

### Jak wybrać lub zmienić silnik?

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

Od teraz tabele tworzone w tym połączeniu bez podania `ENGINE` będą używać MyISAM. Istniejące tabele się nie zmienią. Aby
ustawić silnik domyślny dla całego serwera, dodajemy opcję w pliku konfiguracyjnym `my.cnf` i uruchamiamy serwer ponownie:

```ini
[mysqld]
default-storage-engine = MyISAM
```

### O czym trzeba pamiętać przy zmianie silnika?

**1. Zmiana silnika blokuje zapis do tabeli**

Przy zmianie silnika na inny MySQL kopiuje wszystkie wiersze do nowej tabeli. W tym czasie z tabeli można czytać, ale
zapisy muszą czekać. Przy dużej tabeli może to długo potrwać i wymaga dodatkowego miejsca na dysku.

**2. Możemy stracić możliwości poprzedniego silnika**

Po zmianie z InnoDB na MyISAM tabela przestaje obsługiwać transakcje. `ROLLBACK` nie zwróci błędu, a jedynie ostrzeżenie, ale
dodane wiersze zostaną w tabeli.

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

### Źródła

- [MySQL 8.4: Alternative Storage Engines](https://dev.mysql.com/doc/refman/8.4/en/storage-engines.html)
- [MySQL 8.4: Overview of MySQL Storage Engine Architecture](https://dev.mysql.com/doc/refman/8.4/en/pluggable-storage-overview.html)
- [MySQL 8.4: Setting the Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/storage-engine-setting.html)
- [MySQL 8.4: ALTER TABLE](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html)
- [MySQL 8.4: Converting Tables from MyISAM to InnoDB](https://dev.mysql.com/doc/refman/8.4/en/converting-tables-to-innodb.html)
- [MySQL 8.4: The MEMORY Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/memory-storage-engine.html)
- [MySQL 8.4: CSV Storage Engine Limitations](https://dev.mysql.com/doc/refman/8.4/en/se-csv-limitations.html)
- [MySQL 8.4: The ARCHIVE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/archive-storage-engine.html)
- [MySQL 8.4: The BLACKHOLE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/blackhole-storage-engine.html)
- [MySQL 8.4: The MERGE Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/merge-storage-engine.html)
- [MySQL 8.4: The FEDERATED Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/federated-storage-engine.html)
- [MySQL 8.4: MySQL NDB Cluster](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster.html)
