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

### Optimistic locking

Optimistic locking, czyli blokowanie optymistyczne, to drugi sposób na ochronę danych przed sytuacją, w której dwie osoby
zmieniają ten sam rekord w tym samym czasie. W przeciwieństwie do `FOR UPDATE` niczego z góry nie blokujemy. Zakładamy
optymistycznie, że konfliktu nie będzie, a dopiero podczas zapisu sprawdzamy, czy ktoś nas nie wyprzedził.

Można to porównać do listy zakupów wiszącej na lodówce, na której w rogu zapisujemy numer wersji. Robimy zdjęcie listy
z wersją 1 i w pracy zastanawiamy się, co zmienić. Po powrocie, zanim zapiszemy zmiany, patrzymy na numer. Jeśli nadal jest
to 1, zapisujemy zmiany i wpisujemy 2. Jeśli jest tam już 2, to znaczy, że ktoś z domowników zmienił listę przed nami, więc
najpierw musimy zobaczyć, co się na niej zmieniło.

Mimo nazwy "locking" nie jest to polecenie bazy danych, tak jak `FOR UPDATE`, a sposób pisania zapytań w aplikacji.

#### Jaki problem rozwiązuje optimistic locking?

Wyobraźmy sobie panel administracyjny, w którym Ania i Bartek edytują ten sam odcinek serialu:

1. Ania otwiera formularz i widzi tytuł "Dom"
2. Bartek otwiera ten sam formularz i też widzi tytuł "Dom"
3. Ania zmienia tytuł na "Dom niespodzianek" i zapisuje
4. Bartek zmienia tytuł na "Dom z Nadprzestrzeni" i zapisuje

Zmiana Ani zniknęła, a Bartek nawet nie wie, że coś nadpisał. Taką sytuację nazywa się "lost update", czyli utraconą
aktualizacją.

`FOR UPDATE` tutaj nie pomoże. Otwarcie formularza i jego zapis to dwa osobne żądania HTTP, a pomiędzy nimi może minąć nawet
godzina. Musielibyśmy przez cały ten czas trzymać otwartą transakcję i blokować rekord, choć Bartek mógł po prostu pójść
na obiad.

#### Rozwiązanie

Do tabeli dodajemy kolumnę z numerem wersji:

```sql
ALTER TABLE episode ADD COLUMN version INT NOT NULL DEFAULT 1;
```

Podczas odczytu, oprócz danych, pobieramy również wersję:

```sql
SELECT id, title, version FROM episode WHERE id = 2293;
```

A podczas zapisu sprawdzamy, czy wersja jest nadal taka sama i jednocześnie zwiększamy ją o 1:

```sql
UPDATE episode
SET title = 'Dom niespodzianek', version = version + 1
WHERE id = 2293 AND version = 1;
```

Na koniec sprawdzamy, ile rekordów zostało zmienionych, w PHP zrobimy to metodą `rowCount()`:

- 1 oznacza, że nikt nas nie wyprzedził i zmiany zostały zapisane
- 0 oznacza, że rekord o tej wersji już nie istnieje, bo ktoś go zmienił albo usunął

Teraz edycja odcinka wygląda tak:

| Krok | Ania                                       | Bartek                                          |
|------|--------------------------------------------|-------------------------------------------------|
| 1    | Odczytuje tytuł "Dom", wersja 1            |                                                 |
| 2    |                                            | Odczytuje tytuł "Dom", wersja 1                 |
| 3    | `UPDATE ... AND version = 1`, 1 rekord     |                                                 |
| 4    |                                            | `UPDATE ... AND version = 1`, 0 rekordów        |
| 5    |                                            | Dostaje informację, że ktoś już zmienił odcinek |

Ważne jest, żeby sprawdzenie wersji i zapis były w jednym zapytaniu. Gdybyśmy najpierw sprawdzili wersję zwykłym `SELECT`,
a potem wykonali `UPDATE` bez warunku na wersję, ktoś mógłby zmienić rekord pomiędzy tymi zapytaniami.

#### Co zrobić, gdy dojdzie do konfliktu?

Baza danych nie zwróci żadnego błędu, bo `UPDATE`, który nie zmienił żadnego rekordu, jest dla niej zupełnie poprawny. To
aplikacja musi zareagować. Najczęściej wybiera się jedną z dwóch możliwości:

- Pokazujemy użytkownikowi komunikat, na przykład "Ktoś zmienił ten odcinek, odśwież stronę i spróbuj ponownie". To dobry
  wybór, gdy dane edytuje człowiek, bo tylko on wie, która wersja tytułu jest właściwa.
- Ponawiamy operację automatycznie, czyli odczytujemy świeże dane i próbujemy jeszcze raz. Sprawdza się to przy operacjach,
  które można bezpiecznie przeliczyć od nowa, jak dodanie punktów do konta. Warto ograniczyć liczbę prób.

Przy ponawianiu trzeba zacząć nową transakcję. Przy domyślnym poziomie izolacji MySQL zwykły `SELECT` powtórzony w tej samej
transakcji zwróci te same, nieaktualne już dane.

#### Optimistic locking w Symfony

Doctrine ma wbudowaną obsługę tego mechanizmu, wystarczy oznaczyć jedno z pól encji atrybutem `Version`:

```php
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Episode
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $title;

    #[ORM\Version]
    #[ORM\Column(type: 'integer')]
    private int $version;

    public function getVersion(): int
    {
        return $this->version;
    }

    public function setTitle(string $title): void
    {
        $this->title = $title;
    }
}
```

Od teraz przy każdym `flush`, który zmienia tę encję, Doctrine sam dopisze warunek na wersję i zwiększy ją o 1. Nie musimy, a
nawet nie powinniśmy, zmieniać jej ręcznie.

Zostaje jeszcze formularz. Wersję, którą użytkownik zobaczył przy jego otwarciu, trzeba zapamiętać, na przykład w ukrytym
polu formularza, i przekazać przy zapisie:

```php
use Doctrine\DBAL\LockMode;
use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\OptimisticLockException;

public function changeTitle(
    EntityManagerInterface $entityManager,
    int $episodeId,
    string $title,
    int $expectedVersion, // wersja z ukrytego pola formularza
): void {
    try {
        // Rzuci wyjątek, jeśli wersja w bazie jest inna niż oczekiwana
        $episode = $entityManager->find(Episode::class, $episodeId, LockMode::OPTIMISTIC, $expectedVersion);

        if ($episode === null) {
            throw new \DomainException('Odcinek nie istnieje');
        }

        $episode->setTitle($title);

        // Rzuci wyjątek, jeśli ktoś zmienił odcinek już po wykonaniu find
        $entityManager->flush();
    } catch (OptimisticLockException $e) {
        throw new \DomainException('Ktoś zmienił ten odcinek, odśwież stronę i spróbuj ponownie', previous: $e);
    }
}
```

#### O czym trzeba pamiętać?

**1. Samo dodanie pola z wersją nie ochroni formularza**
d
To najczęstsza pułapka. Jeśli przy zapisie formularza pobierzemy encję zwykłym `find`, bez podania oczekiwanej wersji,
Doctrine odczyta najnowszą wersję z bazy i uzna, że wszystko się zgadza. Bartek znowu nadpisze zmianę Ani. Dlatego musimy
przekazać wersję, którą użytkownik widział przy otwieraniu formularza.

**2. Każdy zapis musi zwiększać wersję**

Jeśli w jakimś miejscu zmienimy rekord z pominięciem wersji, inni nie dowiedzą się o zmianie. W Doctrine dotyczy to na
przykład zapytań `UPDATE` napisanych w DQL lub czystym SQL, one same nie zwiększą wersji.

**3. Lepiej używać liczby niż daty**

Doctrine pozwala, żeby wersją była data ostatniej zmiany, ale zaleca liczbę. Dwie zmiany mogą nastąpić tak szybko po sobie, że
będą miały tę samą datę i konflikt pozostanie niezauważony.

**4. Po nieudanym flush EntityManager jest zamknięty**

Gdy `flush` rzuci wyjątek, Doctrine wycofa transakcję i zamknie `EntityManager`. Do ponowienia operacji potrzebujemy nowego, w
Symfony możemy go uzyskać przez metodę `resetManager()` z `ManagerRegistry`.

#### Optimistic locking czy FOR UPDATE?

|                                 | Optimistic locking                            | `FOR UPDATE`                                 |
|---------------------------------|-----------------------------------------------|----------------------------------------------|
| Założenie                       | Konflikt raczej się nie zdarzy                | Konflikt jest prawdopodobny                  |
| Co robi druga osoba?            | Pracuje dalej, konflikt wyjdzie przy zapisie  | Czeka na swoją kolej                         |
| Blokada od odczytu do zapisu    | Nie                                           | Tak                                          |
| Działa pomiędzy żądaniami HTTP? | Tak                                           | Nie, tylko w ramach jednej transakcji        |
| Przykład                        | Edycja artykułu w panelu administracyjnym     | Zakup ostatniej sztuki produktu              |

Jeśli konflikty są rzadkie, optimistic locking będzie wygodniejszy, bo nikt na nikogo nie czeka. Jeśli jednak wiele osób
ciągle zmienia ten sam rekord, większość prób zapisu będzie kończyć się konfliktem i ponawianiem, wtedy lepiej sprawdzi się
`FOR UPDATE`.

#### Źródła

- [Doctrine ORM: Transactions and Concurrency](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html)
- [MySQL 8.4: Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL 8.4: ROW_COUNT()](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_row-count)
- [PHP: PDOStatement::rowCount](https://www.php.net/manual/en/pdostatement.rowcount.php)
- [Martin Fowler: Optimistic Offline Lock](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)
- [Wikipedia: Optimistic concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)

### Nested transactions

### Distributed transactions

