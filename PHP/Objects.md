Klasy to szablony obiektów. Obiekt to egzemplarz klasy.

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
