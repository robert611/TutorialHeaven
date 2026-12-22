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


