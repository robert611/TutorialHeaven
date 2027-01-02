## Metody statyczne

Metoda statyczna (ang.: static method) to metoda, która należy do klasy, a nie do konkretnego obiektu. Możemy ją wywołać
bez tworzenia obiektu. Tak samo działają pola statyczne (ang.: static properties), czyli pola należące do klasy.

Wyobraźmy sobie klasę, która przelicza stopnie Celsjusza na Fahrenheita. Ze zwykłą metodą najpierw musimy utworzyć obiekt:

```php
<?php

class TemperatureConverter
{
    public function toFahrenheit(float $celsius): float
    {
        return $celsius * 1.8 + 32;
    }
}

$converter = new TemperatureConverter();
echo $converter->toFahrenheit(20); // 68
```

Ten obiekt do niczego nie jest nam potrzebny. Nie przechowuje żadnych danych, a wynik zależy tylko od podanej temperatury.
Możemy więc dodać do metody słowo `static` i wywołać ją bezpośrednio na klasie, używając `::` zamiast `->`:

```php
<?php

class TemperatureConverter
{
    public static function toFahrenheit(float $celsius): float
    {
        return $celsius * 1.8 + 32;
    }
}

echo TemperatureConverter::toFahrenheit(20); // 68
```

Gdyby metoda korzystała z danych obiektu, na przykład z adresu e-mail konkretnego użytkownika, powinna pozostać zwykłą
metodą.

### Podstawowe zasady

- Metody i pola statyczne są wspólne dla wszystkich egzemplarzy (obiektów) klasy
- Z metod statycznych nie można odwoływać się do składowych obiektu, tak jak to robi zwykła metoda przez `$this` bo
metoda statyczna nie jest częścią żadnego konkretnego obiektu, można odwoływać się z niej do innych metod statycznych
i pól statycznych
- Wewnątrz klasy do odwołania się do elementów statycznych używamy słowa kluczowego `self::`, jest to odpowiednik `$this` w obiektach
- W metodzie statycznej nie można odwoływać się do pseudo-zmiennej `$this`
- W obiektach, żeby odwołać się do metod klasy rodzica, po której dziedziczymy używa się słowa kluczowego
`parent::`, więc dwa razy dwukropek jak w przypadku `self::`, `parent::` sugeruje, że mamy do czynienia z metodą statyczną,
jednak tej samej składni używa się dla metod nie-statycznych.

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

- Przez `self::` można wywołać także zwykłą, niestatyczną metodę, z drugiej zwykłej metody. Wywoływana metoda nie staje
się przez to statyczna, nadal działa na tym samym obiekcie i ma dostęp do `$this`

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

### Źródła

- [PHP: Static Keyword](https://www.php.net/manual/en/language.oop5.static.php)
- [PHP: Late Static Bindings](https://www.php.net/manual/en/language.oop5.late-static-bindings.php)
- [PHP: Scope Resolution Operator (::)](https://www.php.net/manual/en/language.oop5.paamayim-nekudotayim.php)
- [PHP: Visibility](https://www.php.net/manual/en/language.oop5.visibility.php)
