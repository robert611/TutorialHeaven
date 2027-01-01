Klasy to szablony obiektów. Obiekt to egzemplarz klasy.

## Metody statyczne
- Metody i pola statyczne są wspólne dla wszystkich egzemplarzy (obiektów) klasy
- Z metod statycznych nie można odwoływać się do składowych obiektu, tak jak to robi zwykła metoda przez `$this` bo metoda statyczna nie jest częścią żadnego
konkretnego obiektu, można odwoływać się z niej do innych metod statycznych i pól statycznych
- Wewnątrz klasy do odwołania się do elementów statycznych używamy słowa kluczowego `self::`, jest to odpowiednik `$this` w obiektach
- W metodzie statycznej nie można odwoływać się do pseudo-zmiennej `$this`
- W obiektach, żeby odwołać się do metod klasy rodzica, po której dziedziczymy używa się słowa kluczowego
`parent::`, więc dwa razy dwukropek jak w przypadku `self::`, `parent::` sugeruje, że mamy do czynienia z metodą statyczną, jednak tej samej składni używa się dla metod nie-statycznych.


### Ciekawostki

- Jeśli metoda statyczna przyjmie jako argument obiekt swojej klasy, ma dostęp także do jego prywatnych składowych.
Można by pomyśleć, że do prywatnych pól dostęp ma tylko obiekt, do którego należy dane pole, ale tak nie jest, `PHP` 
patrzy na to, w jakiej klasie napisano kod, a nie, który obiekt go wykonuje. Czyli Słowo `private` oznacza, że ze 
składowej może korzystać tylko kod napisany wewnątrz tej samej klasy. Metoda statyczna jest częścią klasy, 
więc spełnia ten warunek

```php
<?php

class User
{
    public function __construct(
        private string $email,
    ) {
    }

    public static function haveSameEmail(User $first, User $second): bool
    {
        return $first->email === $second->email; // pole email jest prywatne, ale jesteśmy wewnątrz klasy User
    }
}

$mark = new User('kontakt@example.com');
$john = new User('kontakt@example.com');

var_dump(User::haveSameEmail($mark, $john)); // bool(true)
// echo $mark->email; // Błąd: poza klasą nie ma dostępu do prywatnego pola
```

- Przez `self::` można wywołać także zwykłą, niestatyczną metodę, z drugiej zwykłej metody. Wywoływana metoda nie staje się przez to statyczna, nadal działa na
tym samym obiekcie i ma dostęp do `$this`

```php
<?php

class User
{
    private bool $loggedIn = false;

    public function login(): void
    {
        self::logout(); // najpierw kończymy poprzednią sesję

        $this->loggedIn = true;
        echo "Zalogowano\n";
    }

    public function logout(): void
    {
        $this->loggedIn = false; // $this działa, mimo wywołania przez self::
        echo "Wylogowano\n";
    }
}

class Admin extends User
{
    public function logout(): void
    {
        echo "Wylogowano administratora\n";
    }
}

$admin = new Admin();
$admin->login();
// Wylogowano
// Zalogowano

// User::logout(); // Błąd: poza klasą nie ma obiektu, na którym metoda miałaby działać
```

Klasa `Admin` nadpisuje metodę `logout()`, ale `self::logout()` i tak wywołuje wersję z klasy `User`, bo to w niej napisano
ten kod. Gdybyśmy użyli `$this->logout()`, zobaczylibyśmy "Wylogowano administratora". Dlatego zwykłe metody najlepiej
wywoływać przez `$this->`, a `self::` zostawić dla elementów statycznych i stałych.

### Late static binding

Wyobraźmy sobie klasę bazową `Model`, która buduje zapytanie SQL. Klasa potomna podaje tylko nazwę swojej tabeli:

```php
<?php

class Model
{
    public static function table(): string
    {
        return 'brak';
    }

    public static function query(): string
    {
        return 'SELECT * FROM ' . self::table();
    }
}

class User extends Model
{
    public static function table(): string
    {
        return 'users';
    }
}

echo User::query(); // SELECT * FROM brak
```

Chcieliśmy dostać tabelę `users`, ale `self` oznacza klasę, w której napisano kod. Metoda `query()` znajduje się w klasie
`Model`, więc `self::table()` zawsze wywoła `Model::table()`. W zwykłej metodzie użylibyśmy `$this->table()`, ale w metodzie
statycznej nie ma `$this`.

Rozwiązaniem jest późne wiązanie statyczne (ang.: late static binding). Wprowadzamy je, zamieniając `self` na `static`:

```php
return 'SELECT * FROM ' . static::table();
```

Słowo `static` oznacza klasę, na której wywołano metodę:

| Wywołanie        | Z `self::table()`    | Ze `static::table()`  |
|------------------|----------------------|-----------------------|
| `Model::query()` | `SELECT * FROM brak` | `SELECT * FROM brak`  |
| `User::query()`  | `SELECT * FROM brak` | `SELECT * FROM users` |

Możemy to porównać do formularza z polem "Nazwa firmy". `self` to nazwa wydrukowana na stałe przez autora formularza,
a `static` to puste pole, które wypełnia ten, kto z formularza korzysta.

Wiązanie to ustalenie, do której klasy odnosi się dane słowo. Nazywamy je późnym, bo przy `static` dzieje się to dopiero
podczas wywołania metody.

Ta sama zasada działa przy tworzeniu obiektów:

```php
<?php

class Model
{
    public static function createSelf(): self
    {
        return new self();
    }

    public static function createStatic(): static
    {
        return new static();
    }
}

class User extends Model
{
}

echo User::createSelf()::class; // Model
echo User::createStatic()::class; // User
```

Podsumowanie:
- `self` — klasa, w której napisano kod
- `static` — klasa, na której wywołano metodę

### Po co nam metody statyczne?
- Są one dostępne w dowolnym miejscu skryptu, gdzie jest dostęp do danej klasy. Więc możemy korzystać z klasy bez przekazywania
  jej obiektów w kodzie
- Składowe statyczne są dostępne dla każdego obiektu klasy, więc można za ich pośrednictwem udostępniać pewne zestawy wartości
  obiektom, na przykład jakieś wartości konfiguracyjne
- Dają one prostotę w odwołaniu się do pewnych funkcji w klasach, nie trzeba tworzyć samych obiektów

## Składowe stałe klas

Ich definiowanie:

```php
class Status
{
    public const ACTIVE = 'active';
    public const INACTIVE = 'inactive';
    public const PENDING = 'pending';
}

// użycie
Status::ACTIVE; // wypisze: active
```

Ich cechy:
- Są niezmienne po zdefiniowaniu
- Są statyczne — dostępne bez tworzenia obiektu
- Można do nich odwołać się przez `ClassName::CONSTANT_NAME` 
- Od php 7.1 Można określić widoczność stałych, czyli, `PUBLIC`, `PROTECTED`, `PRIVATE`
- Stałe są dziedziczone przez klasy pochodne

Od php8.2 pojawiło się słowo kluczowe `readonly`. Tym słowem oznaczamy właściwościami obiektów, które można ustawić tylko jeden raz, na przykład w konstruktorze. Tak więc `readonly` pełni inną rolę niż stała.

```php
<?php

class User
{
    public readonly string $id;

    public function __construct(string $id)
    {
        $this->id = $id; // można przypisać tylko raz
    }
}

$user = new User('123');
// $user->id = '456'; // Błąd: właściwość readonly
```

Podsumowanie:
- Const — stała na poziomie klasy
- Readonly — Właściwość na poziomie obiektu, zapisana tylko raz

### Od php8.1 można definiować stałe nie tylko w klasach, ale także w interfejsach i enumach.

W interfejsach można definiować tylko publiczne stałe (public const), ale słowo public jest opcjonalne
— wszystkie stałe w interfejsach są zawsze publiczne.

```php
<?php

interface HttpStatus
{
    public const int OK = 200;
    public const int NOT_FOUND = 404;
    const int INTERNAL_ERROR = 500; // też publiczna
}

echo HttpStatus::OK; // 200
```

Podsumowanie:
- Interfejsy nie mogą mieć właściwości ani implementacji metod, ale stałe są dozwolone.
- Klasy implementujące interfejs mogą używać tych stałych, ale nie mogą ich nadpisywać.

Przykład użycia interfejsu ze stałymi:

```php
<?php

class ApiResponse implements HttpStatus
{
    public function sendSuccess(): void
    {
        echo 'Status: ' . self::OK;
    }
}

$response = new ApiResponse();
$response->sendSuccess(); // Status: 200
```

### Stałe w enumach

Wprowadzone w PHP 8.1 enumy (wyliczenia) mogą również zawierać stałe.
To przydaje się np. do definiowania dodatkowych wartości lub metadanych związanych z wyliczeniem.


```php
<?php

enum Role: string
{
    case ADMIN = 'admin';
    case USER = 'user';
    case GUEST = 'guest';

    public const DEFAULT = self::USER;
}

echo Role::DEFAULT->value; // "user"
```

Cechy stałych w enumach:
- Mogą być używane jako aliasy do case lub jako dodatkowe dane pomocnicze.
- Są statyczne i niezależne od konkretnych instancji enumów.

## Klasy abstrakcyjne

Klasa abstrakcyjna to taka, której nie da się skonkretyzować, nie można utworzyć jej obiektu. Jej funkcją jest
definiowanie metod, ewentualnie częściowe implementowania ich dla klas pochodnych. Służy jako taki interfejs z dodatkową
możliwością implementowania metod.

Główne własności klas abstrakcyjnych:
1. Metody abstrakcyjne
- Można w klasie abstrakcyjnej zadeklarować metodę bez implementacji, czyli: `abstract public function someMethod();`
- Klasa dziedzicząca musi zaimplementować wszystkie metody abstrakcyjne (o ile sama nie jest abstrakcyjna).
- W sygnaturze metody w klasie potomnej muszą być zachowane zasady zgodności: dostęp (public/protected) nie może być bardziej restrykcyjny niż w bazowej, liczba obowiązkowych parametrów musi być taka sama itp.
2. Metody zwykłe (z implementacją)
- Klasa abstrakcyjna może zawierać także metody z pełną implementacją — nie wszystkie metody muszą być abstrakcyjne.
- Dzięki temu można w bazie zapewnić pewien „domyślny” kod wspólny dla wszystkich klas potomnych.
3. Właściwości (properties)
- Klasa abstrakcyjna może mieć właściwości — zarówno zwykłe, jak i (od pewnej wersji PHP) właściwości abstrakcyjne z blokadą `get/set` (tzw. hooki).
- W dokumentacji: "As of PHP 8.4, an abstract class may declare an abstract property, either public or protected."

```php
abstract class A {
  abstract public string $readable { get; }
  abstract protected string $writeable { set; }
  abstract protected string $both { get; set; }
}
```

4. Dziedziczenie
- Klasa abstrakcyjna może być rozszerzana (extends). Potomna klasa może być konkretna lub też abstrakcyjna.
- Jeśli klasa abstrakcyjna dziedziczy po innej abstrakcyjnej klasie, może "przekazać" obowiązek implementacji metod abstrakcyjnych dalej — nie musi ich od razu implementować, jeśli sama jest zadeklarowana jako abstrakcyjna.

5. Budowniczy (constructor) i inne metody magiczne
- Klasa abstrakcyjna może zawierać konstruktor, destruktor, statyczne metody, etc. Nie ma ograniczenia, że wszystkie metody muszą być abstrakcyjne.

### Kiedy używać klasy abstrakcyjnej?
- Gdy masz grupę klas, które powinny mieć wspólne cechy (właściwości/metody) i wspólną część implementacji.
- Gdy chcesz nałożyć na klasy potomne wymóg: „musisz zaimplementować te konkretne metody”.
- Gdy interfejs byłby za ubogi (ponieważ interfejs nie zawiera implementacji), a zwykła klasa nie wystarczy (ponieważ potrzebujesz anty-instancjonowania i wymogu implementacji).

## Interfejsy

Interfejs (interface) to kontrakt, który określa jakie metody klasa musi zaimplementować, nie definiując ich działania.
W skrócie: interfejs mówi "co klasa ma robić", ale nie "jak ma to robić".

Definiowanie interfejsu

```php
<?php

interface Logger
{
    public function log(string $message): void;
}
```

Implementacja interfejsu przez klasę

```php
<?php

class FileLogger implements Logger
{
    public function log(string $message): void
    {
        echo "Zapisano do pliku: $message";
    }
}

$logger = new FileLogger();
$logger->log("Test wiadomości");
```

Klasa musi zaimplementować wszystkie metody z interfejsu, inaczej PHP zgłosi błąd.

Kluczowe cechy interfejsów:
- Brak implementacji metod — Interfejs definiuje tylko nagłówki metod (bez ciała).
- Brak właściwości obiektowych — Nie można definiować pól ($property) w interfejsie.
- Stałe są dozwolone — Można definiować const, np. public const VERSION = '1.0';.
- Zawsze publiczne — Wszystkie metody interfejsu są domyślnie public — nie można używać private ani protected.
- Wielokrotna implementacja — Klasa może implementować wiele interfejsów jednocześnie.
- Dziedziczenie interfejsów — Jeden interfejs może dziedziczyć po innym.

Dziedziczenie interfejsów:

```php
interface Readable
{
    public function read(): string;
}

interface Writable
{
    public function write(string $data): void;
}

interface Storage extends Readable, Writable
{
    public const TYPE = 'disk';
}
```

Interfejs Storage łączy Readable i Writable — każda klasa implementująca Storage musi mieć zarówno `read()`, jak i `write()`.

Stałe w interfejsach

Od dawna interfejsy mogą zawierać stałe publiczne:

```php
interface HttpStatus
{
    public const OK = 200;
    public const NOT_FOUND = 404;
}
```

Stałe w interfejsach:
- są zawsze publiczne,
- można ich używać poprzez `InterfaceName::CONSTANT_NAME`,
- nie można ich nadpisywać w klasie.

## Trait

Tait to specjalny mechanizm PHP pozwalający na wielokrotne użycie klasy (metod, właściwości) w różnych klasach bez konieczności dziedziczenia.
Można to traktować jako sposób na „wstrzykiwanie” wspólnych fragmentów kodu do wielu klas.

```php
trait LoggerTrait
{
    public function log(string $message): void
    {
        echo "[LOG] $message\n";
    }
}
```

Tworzymy trait za pomocą słowa kluczowego trait.

Wewnątrz można definiować metody, właściwości oraz stałe (od PHP 8.2).

Cechy traitów:
- Nie są klasami — Nie można utworzyć instancji traitu (new LoggerTrait() ❌).
- Nie są interfejsami — Zawierają faktyczną implementację metod, a nie tylko ich definicję.
- Można ich używać w wielu klasach — use TraitName; w każdej klasie.
- Wspierają własne właściwości i stałe — Od PHP 8.2 można definiować również const.
- Można używać wielu traitów jednocześnie — use TraitA, TraitB;.
- Nie mogą mieć konstruktora (__construct) - Ale mogą definiować metody o dowolnej nazwie i zasięgu.
- Traity mogą używać innych traitów

### Konflikt metod w traitach

Jeśli dwa traity mają metody o tej samej nazwie, PHP wymaga jawnego rozwiązania konfliktu.

```php
<?php

trait A
{
    public function test() { echo "A"; }
}

trait B
{
    public function test() { echo "B"; }
}

class Example
{
    use A, B {
        A::test insteadof B; // użyj wersji z A
        B::test as testFromB; // alias do metody z B
    }
}

$obj = new Example();
$obj->test();       // A
$obj->testFromB();  // B
```

Od wersji PHP 8.2 można definiować stałe (const) w traitach — podobnie jak w klasach.

Traity i właściwości typu readonly (PHP 8.2–8.4)

W PHP 8.2+ można łączyć trait z readonly class.
Oznacza to, że klasa z readonly może używać traitu, ale jego właściwości nie mogą naruszać zasad readonly.

### Kiedy używać traitów

Użyj traitu, gdy:
- kilka niepowiązanych klas potrzebuje tej samej logiki (np. LoggerTrait, TimestampTrait),
- chcesz uniknąć duplikacji kodu bez skomplikowanego dziedziczenia,
- chcesz grupować wspólne funkcje (helpery) lub implementacje dla wielu klas.
