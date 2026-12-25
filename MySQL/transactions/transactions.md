### Czym są transakcje w SQL?

Transakcje są kluczowym pojęciem w systemach baz danych pozwalającym na zachowanie integralności danych.
Transakcja w SQL to zbiór jednego lub więcej zapytań, które są wykonywane jako jednostka pracy (unit of work). 
Wszystkie zapytania są traktowane jako jedna całość (czytaj: atomowo), więc albo wszystkie zakończą się sukcesem,
albo jeśli choć jedno skończy się błędem, wszystkie zapytania objęte transakcją zostaną wycofane
a ich skutki odwrócone do stanu początkowego.

W ten sposób nie pozwala się na zapis niekompletnych danych.

Fundamentalne właściwości transakcji, często nazywane "ACID" to:
- Atomowość (ang.: Atomicity)
- Konsekwentność (ang.: Consistency)
- Izolacja (ang.: Isolation)
- Trwałość (ang.: Durability)

#### Atomowość (ang.: Atomicity)
Atomowość zapewnia, że wszystkie zapytania w transakcji są traktowane jako całość. Jako niepodzielna jednostka pracy.
Albo wszystkie zmiany zostaną zapisane w bazie danych, albo żadne. Jeśli jakakolwiek część transakcji skończy się błędem,
wszystkie zmiany są przywracane do poprzedniego stanu.

#### Konsekwentność (ang.: Consistency)
Konsekwentność zapewnia, że transakcja przeprowadza bazę danych z jednego poprawnego stanu do kolejnego. To znaczy, że
baza danych musi spełniać wszystkie ograniczenia takie jak "NOT NULL" czy "UNIQUE" przed i po transakcji. Jeśli transakcja
naruszy jedno z takich ograniczeń, wszystkie zmiany muszą zostać przywrócone do poprzedniego stanu.

#### Izolacja (ang.: Isolation)
Izolacja zapewnia, że wykonanie jednej transakcji będzie odizolowane od wszystkich innych transakcji. Choć w praktyce
wiele transakcji może być wykonywanych jednocześnie, finałowy rezultat będzie taki, jakby transakcje były wykonywane
jedna po drugiej, sekwencyjnie.

#### Trwałość (ang.: Durability)
Trwałość zapewnia, że po potwierdzeniu transakcji, czyli wykonaniu operacji "COMMIT", zmiany zostaną trwale zapisane i
żadne przyszłe awarie ich nie wymażą. Zmiany wykonane przez transakcję są zapisywane na trwałych typach pamięci, jak
dysk twardy, żeby można było je odzyskać w wypadku awari systemu.

### Transakcje wewnątrz sql

Warto zaznaczyć, że nie tylko my programiści możemy używać transakcji w miarę potrzeby, systemy bazodanowe wewnętrznie
również ich używają i to powszechnie. Na przykład MYSQL posiada ustawienie "autocommit", które ma domyślnie wartość "1".
Co oznacza, że MYSQL automatycznie wykonuje trwale wszystkie zapytania, które najpierw zostaną opakowane w transakcje
przez system bazodanowy. Gdy sami rozpoczynamy transakcję poleceniem `START TRANSACTION`, MYSQL na czas jej trwania sam
wyłącza "autocommit", więc to my decydujemy o potwierdzeniu zmian. Po `COMMIT` lub `ROLLBACK` wraca on do poprzedniego stanu.

Więc tak proste zapytanie:

```sql
UPDATE episode SET title = 'Dom niespodzianek' WHERE id = 2293;
```

Zostanie w praktyce zamienione na:

```sql
START TRANSACTION;
UPDATE episode SET title = 'Dom niespodzianek' WHERE id = 2293;
COMMIT;
```

Jednak nie przy wszystkich zapytaniach MYSQL (dotyczy to konkretnie MYSQL) używa transakcji, wyjątkiem są operacje:
- CREATE
- ALTER
- DROP
- TRUNCATE
- LOCK TABLE

Takie zjawisko nazywa się "implicit commit".

### Transakcje a wydajność pisanych zapytań

Na początku warto stwierdzić, że tym więcej transakcji tym gorzej. Każda transakcja to kosztowne operacje same w sobie,
dlatego właśnie w Symfony nie chcemy robić za dużo operacji `flush` podczas masowych zmian w bazie danych. Wiąże się to z wewnętrznymi
operacjami transakcji jak zapisywanie danych do logu, z którego są przywracane w przypadku błędu.

Transakcje ponadto powinny krótkie, bo mogą blokować inne operacje.

### Jak wygląda składnia pisania transakcji w SQL?

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;

UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;
```

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;

UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- jeśli wykryto, że coś jest nie tak:
ROLLBACK;
```

Polecenie `COMMIT` utrwala zmiany z transakcji, zapisując je na zawsze w bazie danych. Jeśli chcemy cofnąć zmiany,
to znaczy wykonać polecenie `ROLLBACK`, musimy wykryć, że doszło do jakiegoś błędu przed zrobieniem `COMMIT` i wykonać
`ROLLBACK`. Ponieważ wszystkie polecenia SQL po rozpoczęciu transakcji wykonują się na prawdziwej bazie danych i zmieniają
jej stan, a polecenia `COMMIT` i `ROLLBACK` rozstrzygają czy zmiany mają zostać definitywnie zapisane czy anulowane.

### Jak wygląda składnia pisania transakcji w PHP i Symfony?

#### W czystym PHP

```php
$pdo = new PDO(
    'mysql:host=localhost;dbname=mydb;charset=utf8mb4',
    'user',
    'password',
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ],
);

try {
    // START TRANSACTION
    $pdo->beginTransaction();

    $stmt = $pdo->prepare(
        "UPDATE episode SET title = :title WHERE id = :id"
    );
    $stmt->execute([
        'title' => 'Dom z Nadprzestrzeni (test)',
        'id'    => 2293,
    ]);

    $stmt = $pdo->prepare(
        "INSERT INTO episode_log (episode_id, message)
         VALUES (:id, :msg)"
    );
    $stmt->execute([
        'id'  => 2293,
        'msg' => 'Zmieniono tytuł odcinka',
    ]);

    // COMMIT
    $pdo->commit();

} catch (Throwable $e) {
    // ROLLBACK przy błędzie
    $pdo->rollBack();
    throw $e;
}
```

#### W Symfony (1 sposób)

```php
use Doctrine\ORM\EntityManagerInterface;

public function updateEpisode(EntityManagerInterface $entityManager): void
{
    $entityManager->beginTransaction();

    try {
        $episode = $entityManager->find(Episode::class, 2293);
        $episode->setTitle('Dom z Nadprzestrzeni (test)');

        $log = new EpisodeLog();
        $log->setEpisode($episode);
        $log->setMessage('Zmieniono tytuł odcinka');

        $entityManager->persist($log);
        $entityManager->flush();

        $entityManager->commit();
    } catch (\Throwable $e) {
        $entityManager->rollback();
        throw $e;
    }
}
```

#### W Symfony (2 sposób)

```php
$entityManager->wrapInTransaction(function (EntityManagerInterface $entityManager) {
    $episode = $entityManager->find(Episode::class, 2293);
    $episode->setTitle('Dom z Nadprzestrzeni (test)');

    $log = new EpisodeLog();
    $log->setEpisode($episode);
    $log->setMessage('Zmieniono tytuł odcinka');

    $entityManager->persist($log);
    $entityManager->flush();
});
```

### Działanie "SAVEPOINT"

Dodatkowo możliwe jest zapisywanie bezpiecznego stanu w trakcie transakcji, do którego można później wrócić. To jak
dzielenie transakcji na pomniejsze części.

```sql
START TRANSACTION;
-- Step 1: Create a savepoint
SAVEPOINT step1;
-- Step 2: Execute an operation
UPDATE inventory SET quantity = quantity - 10 WHERE product_id = 1;
-- Step 3: Create another savepoint
SAVEPOINT step2;
-- Step 4: Execute another operation
UPDATE inventory SET quantity = quantity + 10 WHERE product_id = 2;
-- Roll back to a savepoint if needed
ROLLBACK TO step2;
-- Finalize the transaction
COMMIT;
```

### Kiedy używać transakcji

Jak wcześniej wspomniałem, najważniejsza w transakcjach jest atomowość, możliwość cofnięcia zmian, jeśli część z nich
zakończy się niepowodzeniem. Tutaj są dwa praktyczne przykłady.

Przykład 1, przenoszenie salda pomiędzy dwoma kontami w banku.

```sql
START TRANSACTION;
-- Deduct $500 from account A
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
-- Add $500 to account B
UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
-- Commit the transaction
COMMIT;
```

Jeśli wystąpi błąd, na przykład na koncie zabraknie środków, transakcję można wycofać:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
-- Check for errors (pseudocode for demonstration)
-- IF insufficient_balance THEN
ROLLBACK;
-- ELSE Commit the transaction
COMMIT;
```

Przykład 2, zarządzanie inwentarzem w sklepie.

```sql
START TRANSACTION;
-- Reduce inventory for the purchased product
UPDATE inventory SET stock = stock - 1 WHERE product_id = 101;
-- Record the sale in the orders table
INSERT INTO orders (order_id, product_id, quantity) VALUES (12345, 101, 1);
-- Commit the transaction
COMMIT;
```

Jeśli wystąpi błąd, na przykład spróbujemy sprzedać produkt, którego nie ma w magazynie, transakcję można wycofać, żeby
zachować spójność danych:

```sql
START TRANSACTION;
UPDATE inventory SET stock = stock - 1 WHERE product_id = 101;
-- Check stock levels (pseudocode)
-- IF stock < 0 THEN
ROLLBACK;
-- ELSE Record the sale and commit
INSERT INTO orders (order_id, product_id, quantity) VALUES (12345, 101, 1);
COMMIT;
```

## Bardziej Zaawansowane zagadnienia

### Nested transactions

### Distributed transactions

