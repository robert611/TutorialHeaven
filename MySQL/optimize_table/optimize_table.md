### Czym jest OPTIMIZE TABLE?

`OPTIMIZE TABLE` to polecenie, które porządkuje na dysku dane tabeli i jej indeksy. Dzięki temu tabela może zajmować mniej
miejsca, a jej odczyt może być szybszy.

Nazwa bywa myląca, bo polecenie nie optymalizuje naszych zapytań. Nie dodaje indeksów i nie zmienia kodu SQL. Jeśli
zapytanie jest wolne, zaczynamy od [EXPLAIN](../explain_and_analyze/explain_and_analyze.md).

Poradnik dotyczy tabel InnoDB, czyli domyślnego silnika MySQL. Przykłady zostały sprawdzone w wersji 8.4.

### Jaki problem rozwiązuje OPTIMIZE TABLE?

Wyobraźmy sobie sklep, w którym tabela `orders` ma milion zamówień i zajmuje na dysku 268 MB. Usuwamy 800 tysięcy
najstarszych:

```sql
DELETE FROM orders WHERE id <= 800000;
```

Zostało 20% wierszy, więc spodziewamy się dużo mniejszego pliku. Tymczasem plik nadal ma 268 MB. InnoDB zostawił w nim
wolne miejsce, żeby wykorzystać je na kolejne dane.

Można to porównać do regału, z którego wyjęliśmy większość książek. Jest prawie pusty, ale nadal zajmuje całą ścianę.
`OPTIMIZE TABLE` przekłada pozostałe książki ciasno na nowy, mniejszy regał, a stary wyrzuca.

Luki powstają też wtedy, gdy usuwamy pojedyncze wiersze z różnych miejsc tabeli albo dodajemy dane w losowej kolejności.
Taki stan nazywamy fragmentacją (ang.: fragmentation).

### Rozwiązanie

```sql
OPTIMIZE TABLE orders;
```

W odpowiedzi zobaczymy dwa wiersze:

| Table       | Op       | Msg_type | Msg_text                                                          |
|-------------|----------|----------|-------------------------------------------------------------------|
| shop.orders | optimize | note     | Table does not support optimize, doing recreate + analyze instead |
| shop.orders | optimize | status   | OK                                                                |

Pierwszy wygląda jak błąd, ale to tylko informacja. InnoDB nie ma osobnej operacji "optimize", więc MySQL wykonuje `ALTER
TABLE ... FORCE`, czyli buduje tabelę od nowa, a potem aktualizuje jej statystyki. Najważniejsze jest `OK` na końcu.

Tak zmieniał się rozmiar tabeli w naszym teście:

| Moment              | Rozmiar pliku |
|---------------------|---------------|
| Przed usunięciem    | 268 MB        |
| Po `DELETE`         | 268 MB        |
| Po `OPTIMIZE TABLE` | 64 MB         |

### Jak sprawdzić, czy jest co odzyskiwać?

Rozmiary tabel odczytamy z `information_schema`:

```sql
SELECT table_name,
       ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb,
       ROUND(data_free / 1024 / 1024, 2) AS free_mb
FROM information_schema.tables
WHERE table_schema = 'shop' AND table_type = 'BASE TABLE'
ORDER BY data_free DESC;
```

W tabeli InnoDB kolumny te oznaczają:

- `data_length` to przybliżone miejsce przydzielone na wiersze razem z kluczem głównym
- `index_length` to przybliżone miejsce przydzielone na pozostałe indeksy
- `data_free` to przybliżone wolne miejsce w pliku

Wszystkie trzy wartości są w bajtach, dlatego w zapytaniu zamieniamy je na megabajty.

W naszym przykładzie po usunięciu zamówień `free_mb` wzrosło z 4 do 196, a po `OPTIMIZE TABLE` spadło do 2. Kilka
megabajtów wolnego miejsca to normalna rzecz i nie trzeba z tym nic robić.

Dla bardzo małej tabeli możemy zobaczyć taki wynik:

| data_length | index_length | data_free |
|-------------|--------------|-----------|
| 16384       | 16384        | 0         |

InnoDB przechowuje dane w stronach (ang.: pages), które domyślnie mają 16 KB, czyli 16384 bajty. Dane zajmują tu jedną
stronę i indeks też jedną. Taki sam wynik da nawet pusta tabela z jednym dodatkowym indeksem, więc nie ma tu czego
optymalizować.

### O czym trzeba pamiętać?

**1. Zero lub mała wartość w data_free nie zawsze oznacza brak luk**

`data_free` liczy tylko całkowicie wolne obszary (ang.: extents), które przy domyślnych ustawieniach mają po 1 MB. Nie widać
w nim luk wewnątrz częściowo zapełnionych stron. Gdy w teście usunęliśmy co drugi wiersz, `free_mb` wynosiło tylko 6, a mimo to
`OPTIMIZE TABLE` zmniejszył plik z 268 MB do 152 MB.

**2. Odczytane rozmiary mogą być nieaktualne**

MySQL domyślnie zapamiętuje te statystyki na 24 godziny. Możemy je odświeżyć poleceniem:

```sql
ANALYZE TABLE orders;
```

**3. Otwarta transakcja może zatrzymać całą kolejkę**

Zwykle podczas `OPTIMIZE TABLE` można odczytywać i zmieniać dane w tabeli. Na krótko, na początku i na końcu, polecenie
potrzebuje jednak wyłącznego dostępu do tabeli. Jeśli jakaś [transakcja](../transactions/transactions.md) jej używa,
zaczyna się czekanie:

| Krok | Transakcja A                      | Sesja B                          | Sesja C                      |
|------|-----------------------------------|----------------------------------|------------------------------|
| 1    | Odczytuje `orders` i trwa dalej   |                                  |                              |
| 2    |                                   | `OPTIMIZE TABLE orders`, czeka   |                              |
| 3    |                                   |                                  | Zwykły `SELECT`, też czeka   |
| 4    | `COMMIT`                          | Może ruszyć                      | Może ruszyć                  |

Dlatego przed uruchomieniem warto upewnić się, że nie działają długie transakcje, i wybrać porę małego ruchu.

**4. Indeks FULLTEXT oznacza zablokowane zapisy**

Tabeli z indeksem `FULLTEXT` MySQL nie potrafi przebudować w opisany wyżej sposób, więc kopiuje ją w całości. W tym czasie
dane można odczytywać, ale `INSERT`, `UPDATE` i `DELETE` czekają na koniec kopiowania.

**5. Potrzebujemy zapasu miejsca na dysku**

Podczas przebudowy obok starej tabeli powstaje nowa, która może potrzebować tyle samo miejsca co oryginał. Gdy dysk jest
prawie pełny, `OPTIMIZE TABLE` na największej tabeli może się więc nie udać.

**6. Dużej tabeli nie da się przebudować "po cichu"**

Przebudowa obciąża dysk i procesor, a MySQL nie pozwala jej wstrzymać ani spowolnić. Polecenie trafia też domyślnie do
replik, czyli serwerów z kopią bazy, i tam wykonuje się ponownie. Jeśli tego nie chcemy, używamy wersji:

```sql
OPTIMIZE NO_WRITE_TO_BINLOG TABLE orders;
```

**7. Polecenie zatwierdza otwartą transakcję**

`OPTIMIZE TABLE` uruchomione w trakcie naszej transakcji najpierw ją zatwierdzi, tak jakbyśmy sami wykonali `COMMIT`.
Wcześniejszych zmian nie cofniemy już przez `ROLLBACK`.

**8. Miejsce wraca do systemu, gdy tabela ma własny plik**

Tak jest domyślnie, każda tabela InnoDB ma wtedy osobny plik `.ibd`. Decyduje o tym ustawienie `innodb_file_per_table` z
chwili tworzenia tabeli.

### Kiedy używać OPTIMIZE TABLE?

| Sytuacja                                                       | Czy warto?                                    |
|----------------------------------------------------------------|-----------------------------------------------|
| Usunęliśmy dużą część danych i chcemy odzyskać miejsce         | Tak                                           |
| Usunęliśmy dużo danych, ale tabela wkrótce znowu urośnie       | Zwykle nie, wolne miejsce zostanie użyte      |
| Tabela po wielu zmianach zajmuje dużo więcej, niż powinna      | Warto rozważyć                                |
| Regularnie, "na wszelki wypadek"                               | Zwykle nie, pewna fragmentacja jest normalna  |
| Zapytanie działa wolno                                         | Najpierw `EXPLAIN` i indeksy                  |
| Statystyki tabeli są nieaktualne                               | Nie, wystarczy lżejsze `ANALYZE TABLE`        |

Jeśli chcemy usunąć z tabeli wszystkie wiersze, lepszy będzie `TRUNCATE TABLE`. Od razu oddaje miejsce, więc `OPTIMIZE
TABLE` nie jest już potrzebny. Trzeba tylko pamiętać, że `TRUNCATE` też zatwierdza transakcję i nie da się go cofnąć.

### Źródła

- [MySQL 8.4: OPTIMIZE TABLE Statement](https://dev.mysql.com/doc/refman/8.4/en/optimize-table.html)
- [MySQL 8.4: Defragmenting a Table](https://dev.mysql.com/doc/refman/8.4/en/innodb-file-defragmenting.html)
- [MySQL 8.4: File Space Management](https://dev.mysql.com/doc/refman/8.4/en/innodb-file-space.html)
- [MySQL 8.4: File-Per-Table Tablespaces](https://dev.mysql.com/doc/refman/8.4/en/innodb-file-per-table-tablespaces.html)
- [MySQL 8.4: The INFORMATION_SCHEMA TABLES Table](https://dev.mysql.com/doc/refman/8.4/en/information-schema-tables-table.html)
- [MySQL 8.4: ANALYZE TABLE Statement](https://dev.mysql.com/doc/refman/8.4/en/analyze-table.html)
- [MySQL 8.4: Online DDL Performance and Concurrency](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-performance.html)
- [MySQL 8.4: Online DDL Space Requirements](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-space-requirements.html)
- [MySQL 8.4: Online DDL Limitations](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-limitations.html)
- [MySQL 8.4: Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html)
