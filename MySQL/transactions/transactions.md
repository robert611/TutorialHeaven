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

### Polecenie "FOR UPDATE"

Polecenie `FOR UPDATE` dopisujemy na końcu zapytania `SELECT`. Mówimy w ten sposób bazie danych: "odczytuję te rekordy,
bo zaraz będę chciał je zmienić, więc nie pozwól nikomu innemu ich modyfikować, dopóki nie skończę".

```sql
SELECT * FROM products WHERE id = 1 FOR UPDATE;
```

Można to porównać do przymierzalni w sklepie. Kiedy do niej wchodzimy, zamykamy drzwi na zamek. Kolejna osoba, która chce
z niej skorzystać, musi poczekać, aż wyjdziemy. Przymierzalnia to nasz rekord w bazie danych, zamek to blokada założona
przez `FOR UPDATE`, a wyjście z przymierzalni to `COMMIT` lub `ROLLBACK`.

Opisane tutaj zachowanie dotyczy MySQL i jego domyślnego silnika InnoDB. Inne bazy danych, na przykład PostgreSQL, również
posiadają `FOR UPDATE`, ale mogą różnić się w szczegółach.

#### Jaki problem rozwiązuje FOR UPDATE?

Wyobraźmy sobie sklep internetowy, w którym została ostatnia sztuka konsoli. Dwóch klientów, Ania i Bartek, klika "Kup teraz"
w tym samym momencie. Dla każdego z nich aplikacja najpierw sprawdza stan magazynu, a potem go zmniejsza:

| Krok | Transakcja Ani                      | Transakcja Bartka                   |
|------|-------------------------------------|-------------------------------------|
| 1    | Odczytuje stan magazynu: 1          |                                     |
| 2    |                                     | Odczytuje stan magazynu: 1          |
| 3    | Jest jedna sztuka, zmniejsza stan   |                                     |
| 4    | `COMMIT`                            |                                     |
| 5    |                                     | Jest jedna sztuka, zmniejsza stan   |
| 6    |                                     | `COMMIT`                            |

Sprzedaliśmy dwie konsole, choć mieliśmy tylko jedną, a stan magazynu wynosi teraz -1. Zwróć uwagę, że obie operacje były
wykonane w transakcjach i to nie pomogło. Zwykły `SELECT` nie zakłada blokady, więc pomiędzy odczytem a zapisem ktoś
inny może zmienić dane, a my podejmiemy decyzję na podstawie nieaktualnej informacji.

Taką sytuację, w której wynik zależy od tego, kto pierwszy zdąży wykonać swoją operację, nazywa się "race condition", czyli
wyścigiem.

#### Rozwiązanie

Wystarczy, że odczytamy stan magazynu z użyciem `FOR UPDATE`:

```sql
START TRANSACTION;

-- Odczytujemy rekord i jednocześnie go blokujemy
SELECT stock FROM products WHERE id = 1 FOR UPDATE;

-- Aplikacja sprawdza, czy stock > 0, jeśli tak, to zmniejszamy stan magazynu
UPDATE products SET stock = stock - 1 WHERE id = 1;

-- Zapisujemy zmiany i zwalniamy blokadę
COMMIT;
```

Teraz zakupy wyglądają tak:

| Krok | Transakcja Ani                                   | Transakcja Bartka                              |
|------|--------------------------------------------------|------------------------------------------------|
| 1    | `SELECT ... FOR UPDATE`, odczytuje 1             |                                                |
| 2    |                                                  | `SELECT ... FOR UPDATE`, czeka na Anię         |
| 3    | Zmniejsza stan magazynu do 0                     | Nadal czeka                                    |
| 4    | `COMMIT`, blokada zostaje zwolniona              |                                                |
| 5    |                                                  | Odczytuje 0, więc nie może kupić konsoli       |

Transakcja Bartka po odczekaniu na swoją kolej otrzymała aktualną wartość, ponieważ `FOR UPDATE` zawsze odczytuje
najnowsze zatwierdzone dane.

#### Co dokładnie jest blokowane?

Dopóki nasza transakcja trwa, inne transakcje, które chcą na zablokowanym rekordzie wykonać jedną z poniższych operacji,
muszą poczekać:

- `UPDATE`
- `DELETE`
- `SELECT ... FOR UPDATE`
- `SELECT ... FOR SHARE`

Natomiast zwykły `SELECT` przy domyślnych ustawieniach MySQL nadal działa i nie musi na nic czekać. Zobaczy on po prostu
ostatnią zatwierdzoną wersję danych, bez naszych niezapisanych jeszcze zmian. Dlatego `FOR UPDATE` ochroni nas tylko wtedy,
gdy użyjemy go w każdym miejscu aplikacji, które odczytuje dany rekord po to, żeby go później zmienić.

Wspomniane `FOR SHARE` to łagodniejsza wersja blokady. Pozwala innym transakcjom odczytywać rekord, również z użyciem
`FOR SHARE`, ale nie pozwala go zmieniać. Przydaje się, gdy sami nie chcemy modyfikować rekordu, a jedynie mieć pewność,
że nikt go nie zmieni ani nie usunie, dopóki nie skończymy.

#### O czym trzeba pamiętać?

**1. FOR UPDATE ma sens tylko wewnątrz transakcji**

Blokada jest zwalniana w momencie wykonania `COMMIT` lub `ROLLBACK`. Jeśli nie rozpoczniemy transakcji, to przez domyślnie
włączony "autocommit" zapytanie `SELECT ... FOR UPDATE` samo będzie całą transakcją, więc blokada zniknie zaraz po jego
wykonaniu. To tak, jakby zamknąć przymierzalnię na zamek i od razu go otworzyć.

**2. Kolumna, po której szukamy, powinna mieć indeks**

InnoDB blokuje rekordy, które musi przejrzeć, a nie tylko te, które ostatecznie zwróci. Jeśli wyszukujemy po kolumnie bez
indeksu, baza danych musi przejrzeć całą tabelę i przy domyślnym poziomie izolacji zablokuje w niej wszystkie rekordy:

```sql
-- Kolumna "id" to klucz główny, zablokowany zostanie jeden rekord
SELECT * FROM products WHERE id = 1 FOR UPDATE;

-- Kolumna "name" nie ma indeksu, zablokowane zostaną wszystkie rekordy w tabeli!
SELECT * FROM products WHERE name = 'Konsola' FOR UPDATE;
```

To jakby zamknąć cały sklep, bo chcemy skorzystać z jednej przymierzalni.

**3. Transakcja powinna być krótka**

Im dłużej trwa transakcja, tym dłużej czekają inni. Dlatego nie warto pomiędzy `FOR UPDATE` a `COMMIT` robić powolnych
rzeczy, jak wysyłanie maili czy odpytywanie zewnętrznego API.

Czekanie nie trwa jednak w nieskończoność. Domyślnie po 50 sekundach (ustawienie `innodb_lock_wait_timeout`) czekająca
transakcja otrzyma błąd:

```
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

Co ważne, domyślnie wycofane zostanie wtedy tylko zapytanie, które czekało, a nie cała transakcja. Więc to my powinniśmy
po takim błędzie wykonać `ROLLBACK`.

**4. Można doprowadzić do zakleszczenia (ang.: deadlock)**

Zakleszczenie powstaje, gdy dwie transakcje czekają na siebie nawzajem. Wyobraź sobie dwójkę dzieci, z których jedno trzyma
kartkę, a drugie kredki. Każde chce rysować i żadne nie odda swojej rzeczy, dopóki nie dostanie tej drugiej.

W bazie danych wygląda to tak:

| Krok | Transakcja A                         | Transakcja B                            |
|------|--------------------------------------|-----------------------------------------|
| 1    | Blokuje rekord 1                     |                                      |
| 2    |                                      | Blokuje rekord 2                     |
| 3    | Chce zablokować rekord 2, czeka      |                                      |
| 4    |                                      | Chce zablokować rekord 1, zakleszczenie |

MySQL domyślnie sam wykrywa taką sytuację i od razu wycofuje jedną z transakcji, zwracając błąd:

```
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

Najprostszym sposobem na zmniejszenie ryzyka zakleszczenia jest blokowanie rekordów zawsze w tej samej kolejności, na przykład
od najmniejszego id. Nie wyeliminuje to jednak wszystkich przypadków, dlatego aplikacja powinna być gotowa na ponowienie
całej transakcji.

#### Co, jeśli nie chcemy czekać?

Od MySQL 8.0 możemy zdecydować, co ma się stać, gdy rekord jest już zablokowany przez kogoś innego.

`NOWAIT` oznacza "jeśli zajęte, to od razu zwróć błąd". Przydaje się, gdy wolimy szybko poinformować użytkownika, żeby
spróbował ponownie później.

```sql
SELECT * FROM products WHERE id = 1 FOR UPDATE NOWAIT;
```

`SKIP LOCKED` oznacza "pomiń zajęte rekordy i daj mi tylko te wolne". To jak ominięcie zamkniętej przymierzalni i wejście
do następnej, która jest otwarta.

```sql
SELECT * FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` dobrze sprawdza się w tabelach, które działają jak kolejka zadań. Wiele procesów może wtedy jednocześnie
pobierać zadania i żadne dwa nie dostaną tego samego, dopóki trwa transakcja. Dlatego przed `COMMIT` trzeba oznaczyć zadanie
jako pobrane, na przykład zmieniając jego status. `SKIP LOCKED` nie należy jednak używać w zwykłych zapytaniach, bo wynik będzie
niekompletny, brakuje w nim pominiętych rekordów.

#### FOR UPDATE w Symfony

W Doctrine nie musimy pisać `FOR UPDATE` ręcznie, wystarczy przekazać do metody `find` odpowiedni tryb blokady:

```php
use Doctrine\DBAL\LockMode;
use Doctrine\ORM\EntityManagerInterface;

public function buyProduct(EntityManagerInterface $entityManager, int $productId): void
{
    $entityManager->wrapInTransaction(function (EntityManagerInterface $entityManager) use ($productId): void {
        // Doctrine wykona SELECT ... FOR UPDATE
        $product = $entityManager->find(Product::class, $productId, LockMode::PESSIMISTIC_WRITE);

        if ($product === null || $product->getStock() < 1) {
            throw new \DomainException('Produkt jest niedostępny');
        }

        $product->setStock($product->getStock() - 1);
    });
}
```

Metoda `wrapInTransaction` sama wykona `flush` i `COMMIT`, a jeśli zostanie rzucony wyjątek, wykona `ROLLBACK`. Gdybyśmy
użyli blokady bez rozpoczętej transakcji, Doctrine rzuci wyjątek `TransactionRequiredException`.

Trzeba tylko pamiętać, że po wyjątku `wrapInTransaction` zamyka też `EntityManager`, więc nie można go już dalej używać do
zapisywania zmian.

Nazwa "PESSIMISTIC" bierze się od pojęcia "pessimistic locking", czyli blokowania pesymistycznego. Z góry zakładamy, że ktoś
będzie chciał zmienić te same dane, więc na wszelki wypadek od razu je blokujemy.

#### Kiedy FOR UPDATE nie jest potrzebne?

Jeśli cały warunek da się zapisać w jednym zapytaniu `UPDATE`, nie potrzebujemy wcześniejszego odczytu:

```sql
UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock > 0;
```

Następnie sprawdzamy liczbę zmienionych rekordów. Jeśli wynosi 1, zakup się udał, a jeśli 0, to zabrakło towaru.

Po `FOR UPDATE` warto sięgnąć, gdy pomiędzy odczytem a zapisem musimy wykonać w aplikacji logikę, której nie da się
wygodnie zapisać w jednym zapytaniu, na przykład sprawdzić limity klienta, naliczyć rabat i dopiero potem zmienić dane.

#### Źródła

- [MySQL 8.4: Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)
- [MySQL 8.4: Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html)
- [MySQL 8.4: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.4: innodb_lock_wait_timeout](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_lock_wait_timeout)
- [MySQL 8.4: How to Minimize and Handle Deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)
- [Doctrine ORM: Transactions and Concurrency](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html)
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)

### Optimistic locking

### Nested transactions

### Distributed transactions

