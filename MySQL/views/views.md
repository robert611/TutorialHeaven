### Czym jest widok?

Widok (ang.: view) to zapytanie `SELECT` zapisane w bazie danych pod własną nazwą. Możemy z niego czytać tak samo jak ze
zwykłej tabeli, dlatego nazywa się go też wirtualną tabelą.

Widok nie przechowuje danych, przechowuje tylko zapytanie. Gdy z niego czytamy, MySQL sięga do prawdziwych tabel, więc
widzimy ich aktualną zawartość.

Można to porównać do okna wychodzącego na ogród. Okno pokazuje tylko jego fragment i niczego nie przechowuje. Gdy ktoś
posadzi w tym miejscu drzewo, od razu je zobaczymy, a gdy zamurujemy okno, z ogrodem nic się nie stanie.

### Jaki problem rozwiązują widoki?

Wyobraźmy sobie sklep internetowy z dwiema tabelami:

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    deleted_at DATETIME DEFAULT NULL
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    status VARCHAR(20) NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer (id)
);

INSERT INTO customer (name, email, password_hash, deleted_at) VALUES
    ('Ania', 'ania@example.com', 'hash1', NULL),
    ('Bartek', 'bartek@example.com', 'hash2', NULL),
    ('Celina', 'celina@example.com', 'hash3', '2026-03-10 12:00:00');

INSERT INTO orders (customer_id, status, total) VALUES
    (1, 'paid', 100.00),
    (1, 'paid', 250.00),
    (1, 'cancelled', 80.00),
    (2, 'new', 40.00),
    (3, 'paid', 60.00);
```

Gdy klient usuwa konto, nie kasujemy rekordu, tylko wpisujemy datę do `deleted_at`. Takie rozwiązanie nazywa się miękkim
usuwaniem (ang.: soft delete).

Od tej pory w każdym zapytaniu o klientów musimy pamiętać o tym samym warunku:

```sql
SELECT id, name, email FROM customer WHERE deleted_at IS NULL;
```

Ten warunek powtarza się w panelu administracyjnym, w raportach i w eksporcie do pliku. Wystarczy, że w jednym miejscu o nim
zapomnimy, i na liście pojawi się Celina, która usunęła konto.

### Jak utworzyć widok?

Przed zapytaniem dopisujemy `CREATE VIEW nazwa AS`:

```sql
CREATE VIEW active_customer AS
SELECT id, name, email
FROM customer
WHERE deleted_at IS NULL;
```

Teraz możemy czytać z widoku jak z tabeli, czyli filtrować, sortować i łączyć go z innymi tabelami:

```sql
SELECT * FROM active_customer;
```

| id | name   | email              |
|----|--------|--------------------|
| 1  | Ania   | ania@example.com   |
| 2  | Bartek | bartek@example.com |

Pozostałe przydatne polecenia:

```sql
-- zmienia definicję widoku, a jeśli widok nie istnieje, tworzy go
CREATE OR REPLACE VIEW active_customer AS
SELECT id, name, email
FROM customer
WHERE deleted_at IS NULL;

-- pokazuje listę widoków w bazie
SHOW FULL TABLES WHERE Table_type = 'VIEW';

-- pokazuje zapytanie zapisane w widoku
SHOW CREATE VIEW active_customer;

-- usuwa widok, dane w tabeli customer zostają
DROP VIEW active_customer;
```

Widoki i tabele w jednej bazie mają wspólną pulę nazw, więc widok nie może nazywać się tak samo jak istniejąca tabela.

### Do czego używa się widoków w prawdziwych aplikacjach?

**1. Raporty i statystyki**

Raporty często wymagają łączenia kilku tabel i liczenia sum. Zamiast kopiować takie zapytanie, zapisujemy je w widoku:

```sql
CREATE VIEW customer_sales AS
SELECT
    c.id AS customer_id,
    c.name,
    COUNT(o.id) AS paid_orders,
    COALESCE(SUM(o.total), 0) AS total_spent
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
WHERE c.deleted_at IS NULL
GROUP BY c.id, c.name;
```

```sql
SELECT * FROM customer_sales;
```

| customer_id | name   | paid_orders | total_spent |
|-------------|--------|-------------|-------------|
| 1           | Ania   | 2           | 350.00      |
| 2           | Bartek | 0           | 0.00        |

Zasada "liczymy tylko opłacone zamówienia" jest teraz w jednym miejscu. Z tego samego widoku może korzystać aplikacja
i narzędzie do tworzenia wykresów, więc oba pokażą te same liczby.

**2. Ograniczenie dostępu do danych**

Załóżmy, że dział analiz potrzebuje listy klientów, ale nie powinien widzieć kolumny `password_hash`. Dajemy mu dostęp do
widoku, a do tabeli już nie:

```sql
CREATE USER 'reports'@'%' IDENTIFIED BY 'tutaj_silne_haslo';
GRANT SELECT ON shop.active_customer TO 'reports'@'%';
```

Użytkownik `reports` odczyta dane z `active_customer`, ale przy próbie odczytu z `customer` dostanie błąd
`SELECT command denied`.

Działa to dlatego, że widok domyślnie korzysta z uprawnień konta, które zostało zapisane jako jego właściciel
(ang.: definer), zwykle tego, które go utworzyło. Odpowiada za to ustawienie `SQL SECURITY DEFINER`. Przy
`SQL SECURITY INVOKER` użytkownik musiałby mieć uprawnienia także do tabeli.

**3. Jeden warunek używany w wielu miejscach**

Często w wielu zapytaniach powtarza się ten sam warunek. Tak było z `deleted_at IS NULL`, dlatego zapisaliśmy go w widoku
`active_customer`. Teraz panel administracyjny i eksport do pliku mogą czytać z widoku i nie muszą pamiętać o warunku.

Podobnie jest na blogu, na którym czytelnicy mogą zobaczyć tylko opublikowane artykuły, a szkice nie. Warunek zapisujemy raz,
w widoku:

```sql
CREATE VIEW published_article AS
SELECT id, title, content
FROM article
WHERE status = 'published';
```

Strona główna, wyszukiwarka i lista najnowszych wpisów czytają z `published_article`, więc szkic nie pojawi się w żadnym
z tych miejsc przez zapomniany warunek.

**4. Zmiana struktury bazy bez psucia starego kodu**

Załóżmy, że chcemy zmienić nazwę tabeli `orders` na `purchase`, ale korzysta z niej też starsza aplikacja, której nie możemy
zmienić od razu. Zmieniamy więc nazwę tabeli, a pod starą nazwą zostawiamy widok:

```sql
RENAME TABLE orders TO purchase;

CREATE VIEW orders AS
SELECT id, customer_id, status, total
FROM purchase;
```

Stara aplikacja nadal czyta z `orders`, a nawet może tam zapisywać, bo tak prosty widok na to pozwala. Pomiędzy tymi dwoma
poleceniami nazwa `orders` przez chwilę nie istnieje, więc taką zmianę lepiej robić, gdy nikt nie korzysta z aplikacji.
Gdy starsza aplikacja przejdzie na nową nazwę, usuwamy widok.

### Widoki w Symfony

Widok jest częścią struktury bazy, więc tworzymy go w migracji. Doctrine nie wygeneruje jej za nas, dlatego zaczynamy od
pustej migracji, `php bin/console doctrine:migrations:generate`, i sami wpisujemy zapytania:

```php
public function up(Schema $schema): void
{
    $this->addSql(<<<'SQL'
        CREATE VIEW active_customer AS
        SELECT id, name, email
        FROM customer
        WHERE deleted_at IS NULL
        SQL);
}

public function down(Schema $schema): void
{
    $this->addSql('DROP VIEW active_customer');
}
```

Najprościej czytać z widoku zwykłym zapytaniem SQL, przez połączenie z Doctrine DBAL:

```php
use Doctrine\DBAL\Connection;

class CustomerSalesReport
{
    public function __construct(private Connection $connection)
    {
    }

    public function findBestCustomers(int $minimum): array
    {
        return $this->connection->fetchAllAssociative(
            'SELECT customer_id, name, total_spent
             FROM customer_sales
             WHERE total_spent >= :minimum
             ORDER BY total_spent DESC',
            ['minimum' => $minimum],
        );
    }
}
```

Możemy też przygotować encję, która zamiast tabeli wskazuje na widok. Oznaczamy ją jako `readOnly`, wtedy Doctrine nie
będzie zapisywać zmian w jej polach:

```php
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity(readOnly: true)]
#[ORM\Table(name: 'customer_sales')]
class CustomerSales
{
    #[ORM\Id, ORM\Column]
    public int $customerId;

    #[ORM\Column(length: 100)]
    public string $name;

    #[ORM\Column]
    public int $paidOrders;

    #[ORM\Column(type: 'decimal', precision: 32, scale: 2)]
    public string $totalSpent;
}
```

Jest tu jednak pułapka. Doctrine nie wie, że `customer_sales` to widok, i polecenie `doctrine:migrations:diff` doda do
migracji `CREATE TABLE customer_sales`. Żeby tak się nie działo, każemy mu pomijać tę nazwę:

```yaml
# config/packages/doctrine.yaml
doctrine:
    dbal:
        schema_filter: ~^(?!customer_sales$)~
```

### Ograniczenia widoków

**1. Widok sam z siebie nie przyspiesza zapytań**

To najczęstsze nieporozumienie. Widok nie zapamiętuje wyniku, a jedynie skraca to, co piszemy. Nie można też założyć na nim
indeksu, indeksy zakładamy na tabelach, z których korzysta.

MySQL wewnętrznie wykonuje zapytanie do widoku na jeden z dwóch sposobów:

| Sposób                                 | Co robi MySQL?                                            | Kiedy?                                                          |
|----------------------------------------|-----------------------------------------------------------|-----------------------------------------------------------------|
| Scalenie (ang.: merge)                 | Łączy nasze zapytanie z zapytaniem widoku w jedno         | Proste widoki, na przykład `active_customer`                    |
| Materializacja (ang.: materialization) | Zapisuje wynik widoku w tabeli tymczasowej i czyta z niej | Między innymi `GROUP BY`, `DISTINCT`, `LIMIT`, `UNION`, `SUM()` |

Zobaczmy scalenie na przykładzie. Mamy widok i zapytanie do niego:

```sql
CREATE VIEW active_customer AS
SELECT id, name, email
FROM customer
WHERE deleted_at IS NULL;

SELECT * FROM active_customer WHERE id = 1;
```

MySQL połączy je w jedno zapytanie, które działa tak, jakbyśmy napisali:

```sql
SELECT id, name, email
FROM customer
WHERE deleted_at IS NULL AND id = 1;
```

Sam widok nadal istnieje w bazie, ale w połączonym zapytaniu jego miejsce zajęła tabela `customer`. Dzięki temu MySQL może
skorzystać z jej klucza głównego i od razu znaleźć klienta o `id = 1`.

Przy materializacji dużo zależy od warunku. Dla `customer_sales` warunek `customer_id = 1` MySQL potrafi zastosować przed
grupowaniem, więc policzy zamówienia jednego klienta. Przy `total_spent > 300` musi najpierw policzyć sumy wszystkich
klientów, bo dopiero wtedy wie, kto spełnia warunek. Jak to sprawdzić, opisuje poradnik o
[EXPLAIN](../explain_and_analyze/explain_and_analyze.md).

MySQL 8.4 nie ma też widoków zmaterializowanych (ang.: materialized views), czyli takich, które przechowują gotowy wynik na
stałe. Gdy raport liczy się zbyt długo, możemy zapisywać jego wynik w zwykłej tabeli i co jakiś czas ją odświeżać.

**2. Nie przez każdy widok można zmieniać dane**

Przez prosty widok możemy zmienić dane w tabeli:

```sql
UPDATE active_customer SET name = 'Anna' WHERE id = 1;
```

Każdy rekord widoku musi jednak odpowiadać dokładnie jednemu rekordowi tabeli. Dlatego `UPDATE` na `customer_sales` zakończy
się błędem `The target table customer_sales of the UPDATE is not updatable`. Nie da się zmienić sumy, bo nie wiadomo, które
zamówienia miałyby się na nią złożyć.

Z dodawaniem rekordów jest jeszcze trudniej. `INSERT` do `active_customer` też się nie uda, bo widok nie zawiera kolumny
`password_hash`, a jest ona wymagana i nie ma wartości domyślnej.

**3. Rekord może zniknąć z widoku po zmianie**

Utwórzmy widok z nowymi zamówieniami:

```sql
CREATE VIEW new_order AS
SELECT id, customer_id, status, total
FROM orders
WHERE status = 'new';
```

Gdy przez ten widok zmienimy status na `paid`, zapis się uda, ale zamówienie przestanie być w nim widoczne. Jeśli chcemy
zablokować takie zmiany, na końcu definicji widoku dopisujemy `WITH CHECK OPTION`. MySQL odrzuci wtedy zapis z błędem
`CHECK OPTION failed`.

**4. Widok nie nadąża za zmianami w tabeli**

Lista kolumn jest ustalana w momencie tworzenia widoku, nawet jeśli użyliśmy `SELECT *`. Nowa kolumna w tabeli nie pojawi się
w widoku, dopóki nie zmienimy jego definicji.

Gorzej, gdy usuniemy kolumnę, z której widok korzysta, albo zmienimy jej nazwę. MySQL pozwoli na to bez ostrzeżenia, a błąd
`View ... references invalid table(s) or column(s)` zobaczymy dopiero przy odczycie. Po zmianach w tabeli możemy sprawdzić
widok poleceniem:

```sql
CHECK TABLE active_customer;
```

**5. Widok nie przyjmuje parametrów**

W definicji nie możemy użyć zmiennych, na przykład `@customer_id`, ani parametrów zapytania. Warunek, który za każdym razem
jest inny, dopisujemy przy odczycie:

```sql
SELECT * FROM customer_sales WHERE customer_id = 1;
```

Widok nie może też korzystać z tabel tymczasowych.

**6. Widoki oparte na innych widokach szybko stają się nieczytelne**

MySQL na to pozwala, ale krótkie `SELECT * FROM report` może wtedy ukrywać kilkanaście połączonych tabel. Trudno zauważyć,
dlaczego takie zapytanie jest wolne, więc lepiej unikać wielu poziomów.

### Kiedy używać widoków, a kiedy nie?

| Sytuacja                                                      | Czy widok pasuje?                               |
|---------------------------------------------------------------|-------------------------------------------------|
| To samo zapytanie jest potrzebne w kilku aplikacjach          | Tak                                             |
| Ktoś ma widzieć tylko część kolumn lub rekordów               | Tak                                             |
| Zmieniamy strukturę bazy, a stary kod musi jeszcze działać    | Tak                                             |
| Zapytanie jest używane w jednym miejscu aplikacji             | Raczej nie, wystarczy metoda w repozytorium     |
| Zapytanie jest wolne i chcemy je przyspieszyć                 | Nie, potrzebny jest indeks lub zapisanie wyniku |

### Źródła

- [MySQL 8.4: CREATE VIEW Statement](https://dev.mysql.com/doc/refman/8.4/en/create-view.html)
- [MySQL 8.4: View Processing Algorithms](https://dev.mysql.com/doc/refman/8.4/en/view-algorithms.html)
- [MySQL 8.4: Updatable and Insertable Views](https://dev.mysql.com/doc/refman/8.4/en/view-updatability.html)
- [MySQL 8.4: The View WITH CHECK OPTION Clause](https://dev.mysql.com/doc/refman/8.4/en/view-check-option.html)
- [MySQL 8.4: Restrictions on Views](https://dev.mysql.com/doc/refman/8.4/en/view-restrictions.html)
- [MySQL 8.4: Stored Object Access Control](https://dev.mysql.com/doc/refman/8.4/en/stored-objects-security.html)
- [MySQL 8.4 FAQ: Views](https://dev.mysql.com/doc/refman/8.4/en/faqs-views.html)
- [MySQL 8.4: Optimizing Derived Tables and View References](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html)
- [MySQL 8.4: Derived Condition Pushdown Optimization](https://dev.mysql.com/doc/refman/8.4/en/derived-condition-pushdown-optimization.html)
- [Doctrine ORM: Attributes Reference](https://www.doctrine-project.org/projects/doctrine-orm/en/3.6/reference/attributes-reference.html)
- [DoctrineMigrationsBundle: Manual Tables](https://symfony.com/bundles/DoctrineMigrationsBundle/current/index.html)
