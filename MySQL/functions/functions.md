### Czym są funkcje w MySQL?

Funkcje w MySQL to wbudowane w system bazodanowy operacje, które przyjmują zero lub więcej argumentów i zwracają jedną wartość.
Pozwalają przetwarzać dane bezpośrednio w zapytaniu, na przykład sformatować datę, połączyć ze sobą teksty czy zaokrąglić
liczbę, bez konieczności robienia tego później w kodzie aplikacji.

Np:

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name,
    DATE_FORMAT(created_at, '%d.%m.%Y') AS registered_at
FROM users;
```

W powyższym przykładzie funkcja "CONCAT" łączy imię i nazwisko w jeden tekst, a "DATE_FORMAT" zamienia datę na format
"22.12.2026".

Funkcje możemy podzielić na dwa podstawowe rodzaje:
- Funkcje skalarne, które zwracają jeden wynik dla każdego wiersza, np.: "CONCAT", "ROUND"
- Funkcje agregujące, które zwracają jeden wynik dla całej grupy wierszy, np.: "COUNT", "SUM"

Funkcji można używać nie tylko w klauzuli "SELECT", ale też między innymi w "WHERE", "ORDER BY", "GROUP BY" i "HAVING", a także
w zapytaniach "INSERT" i "UPDATE". Wyjątkiem są funkcje agregujące, których nie można użyć bezpośrednio w klauzuli "WHERE",
do filtrowania po ich wyniku służy "HAVING".

W tym poradniku skupimy się na najpopularniejszych i najbardziej użytecznych funkcjach, podzielonych na sekcje według
tego, na jakich danych pracują.

### Funkcje a wydajność zapytań

Warto uważać na używanie funkcji na kolumnach w klauzuli "WHERE". Jeśli kolumna ma indeks, to po opakowaniu jej w funkcję MySQL
z reguły nie będzie mógł go użyć do wyszukania wierszy.

```sql
-- indeks na kolumnie created_at nie zostanie użyty do wyszukania wierszy
SELECT id FROM orders WHERE YEAR(created_at) = 2026;

-- indeks na kolumnie created_at może zostać użyty
SELECT id FROM orders WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
```

Obydwa zapytania zwrócą ten sam wynik, ale przy dużej tabeli drugie może być znacznie szybsze.

#### Dlaczego tak się dzieje?

Standardowy indeks w MySQL (B-tree) przechowuje wartości kolumny w posortowanej kolejności. Dzięki temu MySQL może szybko
przejść do pierwszej pasującej wartości i czytać kolejne, aż do końca szukanego zakresu. Działa to podobnie do książki
telefonicznej posortowanej po nazwiskach, łatwo znaleźć w niej wszystkie osoby o nazwisku "Kowalski".

W indeksie znajdują się jednak oryginalne wartości kolumny "created_at", np.: "2026-03-15 10:30:00", a nie wyniki funkcji
"YEAR". MySQL nie zakłada, że kolejność wyników funkcji będzie zgodna z kolejnością wartości w indeksie, więc nie wie,
od którego miejsca zacząć szukać. Musi obliczyć wynik funkcji dla każdego wiersza i dopiero wtedy porównać go z wartością 2026.
To tak, jakby w tej samej książce telefonicznej szukać osób, których nazwisko ma osiem liter, trzeba przejrzeć ją całą.

W drugim zapytaniu kolumna nie jest opakowana w funkcję, więc MySQL porównuje bezpośrednio wartości zapisane w indeksie
i odczytuje tylko potrzebny zakres.

Problem dotyczy funkcji użytej na kolumnie, a nie na wartości, z którą ją porównujemy. Poniższe zapytanie może użyć indeksu,
ponieważ wynik po prawej stronie jest stały dla całego zapytania i wystarczy obliczyć go raz:

```sql
SELECT id FROM orders WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY);
```

Jeśli nie da się uniknąć funkcji na kolumnie, od MySQL 8.0.13 można utworzyć indeks funkcyjny, który przechowuje
gotowe wyniki funkcji:

```sql
CREATE INDEX idx_orders_created_year ON orders ((YEAR(created_at)));
```

To, czy i w jaki sposób indeks został użyty, można sprawdzić komendą "EXPLAIN". Trzeba przy tym pamiętać, że nazwa indeksu
w kolumnie "key" nie zawsze oznacza szybkie wyszukiwanie. Jeśli w kolumnie "type" jest wartość "index", MySQL odczytuje
cały indeks od początku do końca, a przy wyszukiwaniu zakresu zobaczymy wartość "range".


#### Przykład: wyszukiwanie użytkownika po adresie e-mail

Weźmy tabelę "user", w której kolumna "email" ma unikalny indeks "UNIQ_8D93D649E7927C74".
Poniższe wyniki pochodzą z tabeli z 10 000 testowych użytkowników.

Zapytanie bez funkcji:

```sql
EXPLAIN SELECT id, username, country FROM user WHERE email = 'kierowca500@example.com';
```

Zapytanie z kolumną opakowaną w funkcję "LOWER":

```sql
EXPLAIN SELECT id, username, country FROM user WHERE LOWER(email) = 'kierowca500@example.com';
```

| Zapytanie   | type  | key                   | rows  |
|-------------|-------|-----------------------|-------|
| bez funkcji | const | UNIQ_8D93D649E7927C74 | 1     |
| z "LOWER"   | ALL   | NULL                  | 10057 |

W pierwszym przypadku MySQL dzięki indeksowi od razu znajduje jeden wiersz. W drugim typ "ALL" oznacza, że odczytywana jest
cała tabela. Wartość w kolumnie "rows" jest szacunkowa, dlatego nie wynosi dokładnie 10 000.

Co ciekawe, funkcja "LOWER" jest tutaj zbędna. Tabela używa collation "utf8mb4_unicode_ci", a końcówka "ci" (ang.: case-insensitive)
oznacza, że przy porównywaniu tekstów wielkość liter nie ma znaczenia. Pierwsze zapytanie znajdzie więc również adres zapisany
jako "Kierowca500@example.com".

### Daty i czas

#### NOW i CURDATE

Funkcja "NOW" zwraca aktualną datę i godzinę, a "CURDATE" samą datę. Obydwie korzystają ze strefy czasowej ustawionej dla połączenia
z bazą danych, więc wynik może się różnić od czasu w aplikacji.

```sql
SELECT NOW();     -- np.: 2026-12-22 14:30:00
SELECT CURDATE(); -- np.: 2026-12-22
```

#### DATE_FORMAT

Zamienia datę na tekst w podanym formacie. Najczęściej używane symbole to: "%d" (dzień), "%m" (miesiąc), "%Y" (rok),
"%H" (godzina), "%i" (minuty) i "%s" (sekundy).

```sql
SELECT DATE_FORMAT('2026-12-22 14:30:00', '%d.%m.%Y %H:%i'); -- 22.12.2026 14:30
```

Częstym błędem jest użycie "%m" do wyświetlenia minut, "%m" to zawsze miesiąc.

#### DATE_ADD i DATE_SUB

Dodają do daty lub odejmują od niej podany przedział czasu, np.: "DAY", "MONTH", "YEAR", "HOUR".

```sql
SELECT DATE_ADD('2026-12-22', INTERVAL 14 DAY);  -- 2027-01-05
SELECT DATE_SUB('2026-12-22', INTERVAL 1 MONTH); -- 2026-11-22
SELECT DATE_ADD('2026-01-31', INTERVAL 1 MONTH); -- 2026-02-28
```

W ostatnim przykładzie luty nie ma 31 dni, więc MySQL zwraca ostatni dzień miesiąca.

#### DATEDIFF

Zwraca liczbę dni pomiędzy dwiema datami, od pierwszej odejmowana jest druga. Jeśli podamy datę razem z godziną, MySQL
pominie godzinę i porówna same dni z kalendarza.

```sql
SELECT DATEDIFF('2026-12-24', '2026-12-22');                   -- 2
SELECT DATEDIFF('2026-12-23 00:01:00', '2026-12-22 23:59:00'); -- 1
```

W drugim przykładzie minęły tylko dwie minuty, ale wynik to 1, ponieważ MySQL liczy różnicę pomiędzy 23 a 22 grudnia.

#### TIMESTAMPDIFF

Zwraca różnicę w wybranej jednostce i liczy tylko pełne jednostki, dlatego dobrze nadaje się np.: do obliczania wieku.
Kolejność argumentów jest odwrotna niż w "DATEDIFF", najpierw podajemy datę wcześniejszą.

```sql
SELECT TIMESTAMPDIFF(YEAR, '1990-12-23', '2026-12-22');                     -- 35
SELECT TIMESTAMPDIFF(MINUTE, '2026-12-22 14:00:00', '2026-12-22 14:45:30'); -- 45
```

W pierwszym przykładzie urodziny wypadają dopiero następnego dnia, więc wynik to 35, a nie 36.

### Manipulacja stringami

#### CONCAT i CONCAT_WS

"CONCAT" łączy teksty w jeden. Jeśli choć jeden argument ma wartość "NULL", cały wynik również będzie "NULL".
"CONCAT_WS" (ang.: with separator) jako pierwszy argument przyjmuje separator i pomija wartości "NULL".

```sql
SELECT CONCAT('Jan', ' ', 'Kowalski');             -- Jan Kowalski
SELECT CONCAT('Jan', ' ', NULL);                   -- NULL
SELECT CONCAT_WS(', ', 'Polna 5', NULL, 'Kraków'); -- Polna 5, Kraków
```

#### SUBSTRING

Zwraca fragment tekstu od podanej pozycji, opcjonalnie o podanej długości. Pozycje liczone są od 1, a nie od 0 jak w PHP.
Ujemna pozycja oznacza liczenie od końca.

```sql
SELECT SUBSTRING('Programowanie', 1, 7); -- Program
SELECT SUBSTRING('faktura.pdf', -3);     -- pdf
```

#### REPLACE

Zamienia wszystkie wystąpienia tekstu na inny. Zawsze rozróżnia wielkość liter, nawet jeśli collation
kolumny jej nie rozróżnia.

```sql
SELECT REPLACE('123-456-789', '-', '');  -- 123456789
SELECT REPLACE('MySQL', 'mysql', 'SQL'); -- MySQL
```

#### TRIM

Usuwa spacje z początku i końca tekstu, można też podać inny tekst do usunięcia. Domyślnie nie usuwa tabulatorów
ani znaków nowej linii, inaczej niż "trim" w PHP.

```sql
SELECT TRIM('  Jan  ');                   -- Jan
SELECT TRIM(BOTH '/' FROM '/kategoria/'); -- kategoria
```

#### LOWER i UPPER

Zamieniają tekst na małe lub wielkie litery.

```sql
SELECT LOWER('ŻÓŁW'); -- żółw
SELECT UPPER('żółw'); -- ŻÓŁW
```

#### CHAR_LENGTH

Zwraca liczbę znaków w tekście. Łatwo pomylić ją z funkcją "LENGTH", która zwraca liczbę bajtów, a polskie znaki
w UTF-8 zajmują po dwa bajty.

```sql
SELECT CHAR_LENGTH('żółw'); -- 4
SELECT LENGTH('żółw');      -- 7
```

### Liczby

#### ROUND

Zaokrągla liczbę do podanej liczby miejsc po przecinku, domyślnie do liczby całkowitej. Ujemna wartość zaokrągla do dziesiątek,
setek i tak dalej.

```sql
SELECT ROUND(19.987, 2);  -- 19.99
SELECT ROUND(2.5);        -- 3
SELECT ROUND(1234.5, -2); -- 1200
```

Kwoty najlepiej przechowywać w kolumnach typu "DECIMAL". Typy "FLOAT" i "DOUBLE" są przybliżone, więc wynik zaokrąglenia
może być inny, niż się spodziewamy.

#### CEIL i FLOOR

"CEIL" zaokrągla zawsze w górę, a "FLOOR" zawsze w dół. Przydają się np.: do obliczenia liczby stron w paginacji.
Trzeba uważać na liczby ujemne, "w dół" oznacza w kierunku mniejszej liczby.

```sql
SELECT CEIL(41 / 10); -- 5
SELECT FLOOR(4.9);    -- 4
SELECT FLOOR(-4.1);   -- -5
```

### Wartości NULL i warunki

#### COALESCE i IFNULL

"COALESCE" zwraca pierwszy argument, który nie jest "NULL". "IFNULL" działa tak samo, ale przyjmuje dokładnie dwa argumenty.
"COALESCE" należy do standardu SQL, więc zadziała też w innych bazach danych.

```sql
SELECT COALESCE(NULL, NULL, 'brak telefonu'); -- brak telefonu
SELECT IFNULL(NULL, 0);                       -- 0
```

#### NULLIF

Zwraca "NULL", jeśli obydwa argumenty są równe, w przeciwnym razie zwraca pierwszy z nich. Pozwala np.: zamienić pusty
tekst na "NULL" i w połączeniu z "COALESCE" ustawić wartość domyślną.

```sql
SELECT NULLIF('', '');                         -- NULL
SELECT COALESCE(NULLIF('', ''), 'brak opisu'); -- brak opisu
```

#### IF

Zwraca drugi argument, jeśli warunek jest prawdziwy, a trzeci, jeśli jest fałszywy lub ma wartość "NULL".

```sql
SELECT IF(120 >= 100, 'darmowa dostawa', 'dostawa płatna'); -- darmowa dostawa
SELECT IF(NULL, 'tak', 'nie');                              -- nie
```

### Agregacja

Przykłady w tej sekcji korzystają z prostej tabeli "orders":

| id | customer | amount | coupon |
|----|----------|--------|--------|
| 1  | Anna     | 100.00 | ZIMA   |
| 2  | Anna     | 50.00  | NULL   |
| 3  | Piotr    | 30.00  | LATO   |
| 4  | Piotr    | NULL   | NULL   |

#### COUNT

"COUNT(*)" liczy wszystkie wiersze, "COUNT(kolumna)" tylko te, w których kolumna nie jest "NULL", a "COUNT(DISTINCT kolumna)"
liczy unikalne wartości, również z pominięciem "NULL".

```sql
SELECT COUNT(*) FROM orders;                 -- 4
SELECT COUNT(coupon) FROM orders;            -- 2
SELECT COUNT(DISTINCT customer) FROM orders; -- 2
```

#### SUM i AVG

"SUM" zwraca sumę, a "AVG" średnią. Obydwie pomijają wartości "NULL", więc średnia poniżej liczona jest z trzech, a nie
czterech zamówień.

```sql
SELECT SUM(amount) FROM orders;                                     -- 180.00
SELECT AVG(amount) FROM orders;                                     -- 60.000000
SELECT SUM(amount) FROM orders WHERE customer = 'Ewa';              -- NULL
SELECT COALESCE(SUM(amount), 0) FROM orders WHERE customer = 'Ewa'; -- 0.00
```

Jeśli żaden wiersz nie pasuje do warunku, "SUM" zwraca "NULL", a nie 0, dlatego często łączy się ją z "COALESCE".

#### MIN i MAX

Zwracają najmniejszą i największą wartość. Działają nie tylko na liczbach, ale też na datach i tekstach.

```sql
SELECT MIN(amount) FROM orders; -- 30.00
SELECT MAX(amount) FROM orders; -- 100.00
```

#### GROUP_CONCAT

Łączy wartości z wielu wierszy grupy w jeden tekst, domyślnie rozdzielając je przecinkiem. Można określić kolejność
i własny separator.

```sql
SELECT GROUP_CONCAT(DISTINCT customer ORDER BY customer SEPARATOR ', ') FROM orders; -- Anna, Piotr
```

Domyślnie wynik jest ucinany do 1024 bajtów, limit można zmienić ustawieniem "group_concat_max_len".

### Konwersja typów

#### CAST

Zamienia wartość na podany typ, np.: "SIGNED", "UNSIGNED", "DECIMAL", "CHAR", "DATE", "DATETIME".

```sql
SELECT CAST('2026-12-22 14:30:00' AS DATE); -- 2026-12-22
SELECT CAST('19.99' AS DECIMAL(10, 2));     -- 19.99
SELECT CAST('123abc' AS UNSIGNED);          -- 123
```

W ostatnim przykładzie MySQL użyje cyfr z początku tekstu i zwróci tylko ostrzeżenie. Jednak przy zapisie takiej wartości,
np.: w zapytaniu "INSERT", w domyślnym trybie ścisłym (ang.: strict mode) zakończy się to błędem.

"CAST" przydaje się też, gdy liczby są zapisane jako tekst. Teksty porównywane są znak po znaku, więc '10' jest mniejsze niż '9':

```sql
SELECT '10' < '9';                                     -- 1
SELECT CAST('10' AS UNSIGNED) < CAST('9' AS UNSIGNED); -- 0
```
