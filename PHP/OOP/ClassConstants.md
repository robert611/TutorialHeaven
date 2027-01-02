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

### Źródła

- [PHP: Class Constants](https://www.php.net/manual/en/language.oop5.constants.php)
- [PHP: Object Interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php)
- [PHP: Enum Constants](https://www.php.net/manual/en/language.enumerations.constants.php)
- [PHP: Properties](https://www.php.net/manual/en/language.oop5.properties.php)
