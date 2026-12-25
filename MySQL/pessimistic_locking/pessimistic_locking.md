### Czym jest pessimistic locking?

Pessimistic locking, czyli blokowanie pesymistyczne, to strategia ochrony danych przed sytuacją, w której kilka osób lub
procesów chce zmienić ten sam rekord w tym samym czasie. Z góry zakładamy, że do takiego konfliktu dojdzie, więc na wszelki
wypadek blokujemy dane, zanim zaczniemy z nimi pracować. Inni muszą poczekać, aż skończymy.

Można to porównać do przymierzalni w sklepie. Kiedy do niej wchodzimy, zamykamy drzwi na zamek. Kolejna osoba, która chce
z niej skorzystać, musi poczekać, aż wyjdziemy.

Przeciwieństwem jest [optimistic locking](../optimistic_locking/optimistic_locking.md), czyli blokowanie optymistyczne. Tam
niczego z góry nie blokujemy, a dopiero podczas zapisu sprawdzamy, czy ktoś nas nie wyprzedził.

### Pessimistic locking a FOR UPDATE

Te dwa pojęcia często są używane zamiennie, ale nie oznaczają tego samego. Pessimistic locking to strategia, a `FOR UPDATE`
to narzędzie, konkretne polecenie SQL, którym możemy tę strategię wprowadzić w życie. Wracając do przymierzalni, pessimistic
locking to zasada "zamykam drzwi, zanim zacznę się przebierać", a `FOR UPDATE` to zamek w tych drzwiach.

`FOR UPDATE` jest najczęściej używanym narzędziem, ale nie jedynym. W MySQL mamy do dyspozycji również:

- `SELECT ... FOR SHARE` pozwala innym odczytywać rekord, ale nie pozwala go zmieniać
- `LOCK TABLES` blokuje całe tabele, a nie pojedyncze rekordy
- `GET_LOCK()` zakłada blokadę o wybranej przez nas nazwie, która nie jest związana z żadnym rekordem ani tabelą

W dalszej części skupimy się na `FOR UPDATE`.

### Polecenie "FOR UPDATE"

Polecenie `FOR UPDATE` dopisujemy na końcu zapytania `SELECT`. Mówimy w ten sposób bazie danych: "odczytuję te rekordy,
bo zaraz będę chciał je zmienić, więc nie pozwól nikomu innemu ich modyfikować ani zablokować dla siebie, dopóki nie
skończę". Zwykły `SELECT` nadal może je w tym czasie odczytać.

```sql
SELECT * FROM products WHERE id = 1 FOR UPDATE;
```

W naszym porównaniu przymierzalnia to rekord w bazie danych, zamek to blokada założona przez `FOR UPDATE`, a wyjście
z przymierzalni to `COMMIT` lub `ROLLBACK`.

Opisane tutaj zachowanie dotyczy MySQL i jego domyślnego silnika InnoDB. Inne bazy danych, na przykład PostgreSQL, również
posiadają `FOR UPDATE`, ale mogą różnić się w szczegółach.

### Jaki problem rozwiązuje FOR UPDATE?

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

### Rozwiązanie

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

### Co dokładnie jest blokowane?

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

### O czym trzeba pamiętać?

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

### Co, jeśli nie chcemy czekać?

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

### FOR UPDATE w Symfony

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

Nazwa trybu `PESSIMISTIC_WRITE` pochodzi właśnie od pessimistic locking. Doctrine posiada też tryb `PESSIMISTIC_READ`, który
jest odpowiednikiem `FOR SHARE`. W MySQL wygeneruje on starszy zapis `LOCK IN SHARE MODE`, który działa tak samo.

### Kiedy FOR UPDATE nie jest potrzebne?

Jeśli cały warunek da się zapisać w jednym zapytaniu `UPDATE`, nie potrzebujemy wcześniejszego odczytu:

```sql
UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock > 0;
```

Następnie sprawdzamy liczbę zmienionych rekordów. Jeśli wynosi 1, zakup się udał, a jeśli 0, to zabrakło towaru.

Po `FOR UPDATE` warto sięgnąć, gdy pomiędzy odczytem a zapisem musimy wykonać w aplikacji logikę, której nie da się
wygodnie zapisać w jednym zapytaniu, na przykład sprawdzić limity klienta, naliczyć rabat i dopiero potem zmienić dane.

### Źródła

- [MySQL 8.4: Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)
- [MySQL 8.4: Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html)
- [MySQL 8.4: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.4: innodb_lock_wait_timeout](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_lock_wait_timeout)
- [MySQL 8.4: How to Minimize and Handle Deadlocks](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)
- [Doctrine ORM: Transactions and Concurrency](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html)
- [MySQL 8.4: LOCK TABLES](https://dev.mysql.com/doc/refman/8.4/en/lock-tables.html)
- [MySQL 8.4: Locking Functions (GET_LOCK)](https://dev.mysql.com/doc/refman/8.4/en/locking-functions.html)
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Wikipedia: Lock (computer science)](https://en.wikipedia.org/wiki/Lock_(computer_science))
