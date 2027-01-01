### Czym jest znak NUL?

NUL to znak o kodzie 0. Nie widać go na ekranie. Mimo podobnej nazwy to nie to samo co `null`, czyli brak wartości, który
znamy z baz danych i wielu języków programowania. W PHP znak NUL zapisujemy jako `"\0"`, a w JSON jako `\u0000`.

Sam w sobie jest niegroźny. Problem w tym, że różne narzędzia rozumieją go inaczej:

- w PHP to zwykły znak, tekst `"Victor_1\0a"` ma 10 znaków
- w języku C oznacza koniec tekstu, więc z `"Victor_1\0a"` zostaje samo `Victor_1`

PHP często korzysta pod spodem z bibliotek napisanych w C. Gdy tekst ze znakiem NUL przechodzi z jednego świata do
drugiego, jego końcówka może po cichu zniknąć. Taką podatność nazywa się "zatrutym znakiem NUL" (ang.: poison null byte),
a w katalogu słabości oprogramowania CWE ma ona numer 626.

### Jaki problem powoduje?

Wyobraźmy sobie grę, w której gracz loguje się nazwą użytkownika i hasłem. Ktoś mógłby zgadywać cudze hasło, próbując po
kolei tysięcy popularnych haseł. Taki atak nazywa się atakiem siłowym (ang.: brute force).

Dlatego włączamy ograniczanie liczby prób logowania (ang.: login throttling). W Symfony robimy to w `security.yaml`:

```yaml
security:
    firewalls:
        main:
            login_throttling:
                max_attempts: 5 # na minutę
```

Od teraz działają dwa limity nieudanych prób na minutę:

- 5 prób dla pary nazwa użytkownika i adres IP
- 25 prób (5 razy `max_attempts`) dla samego adresu IP, niezależnie od nazwy użytkownika

Hasło nie ma tu znaczenia, liczy się tylko to, na jaką nazwę i z jakiego adresu ktoś próbuje się zalogować.

Atakujący wysyła więc 5 błędnych haseł dla gracza `Victor_1` i zostaje zablokowany. Wtedy dopisuje do nazwy znak NUL i
dowolną literę:

```json
{"username": "Victor_1\u0000a", "password": "kolejne-haslo"}
```

Ta sama nazwa jest teraz rozumiana na dwa sposoby:

| Wysłana nazwa      | Limit prób liczony jest dla | Baza szuka użytkownika |
|--------------------|-----------------------------|------------------------|
| `Victor_1`         | `victor_1`                  | `Victor_1`             |
| `Victor_1\u0000a`  | `victor_1a`                 | `Victor_1`             |
| `Victor_1\u0000b`  | `victor_1b`                 | `Victor_1`             |

Każda nowa końcówka daje 5 kolejnych prób na to samo konto. Zatrzymuje je dopiero limit dla adresu IP, więc zamiast 5 haseł
na minutę można sprawdzić 25. To pięciokrotnie osłabia ochronę.

### Dlaczego tak się dzieje?

**Ograniczanie prób** nie używa nazwy dokładnie takiej, jaką wysłano. Symfony zamienia litery na małe i usuwa między innymi
znaki niewidoczne, żeby różne zapisy tej samej nazwy miały wspólny limit. Znak NUL znika, ale litera po nim zostaje, stąd
`victor_1a`.

**Zapytanie do bazy** przechodzi przez sterownik `pdo_pgsql`, a ten korzysta z `libpq`, czyli biblioteki PostgreSQL napisanej
w C. Biblioteka czyta tekst znak po znaku i kończy na pierwszym znaku NUL, bo w C tak oznacza się koniec tekstu. Litery `a`
już nie zobaczy, więc do bazy trafia samo `Victor_1`.

Możemy to zobaczyć w krótkim przykładzie. W tabeli `player` jest jeden gracz o nazwie `Victor_1`:

```php
$username = "Victor_1\0a";

var_dump($username === 'Victor_1'); // false, dla PHP to dwa różne teksty

$statement = $pdo->prepare('SELECT username FROM player WHERE username = :username');
$statement->execute(['username' => $username]);

var_dump($statement->fetchColumn()); // "Victor_1", gracz został znaleziony
```

Żadne z narzędzi nie jest tu samo w sobie zepsute. Luka powstaje na ich styku, bo zabezpieczenie sprawdza inną wartość niż
ta, której potem używamy.

### Rozwiązanie

Poprawna nazwa użytkownika nigdy nie zawiera znaku NUL, więc takie logowanie możemy po prostu odrzucić. W Symfony dobrym
miejscem jest metoda, która szuka użytkownika. Repozytorium musi implementować `UserLoaderInterface`:

```php
use Symfony\Bridge\Doctrine\Security\User\UserLoaderInterface;

class UserRepository extends ServiceEntityRepository implements UserLoaderInterface
{
    // ...

    public function loadUserByIdentifier(string $identifier): ?User
    {
        // Sterownik bazy ucina tekst na znaku NUL, a limit prób logowania liczony jest dla całej nazwy
        if (str_contains($identifier, "\0")) {
            return null;
        }

        return $this->findOneBy(['username' => $identifier]);
    }
}
```

Trzeba też usunąć opcję `property` z konfiguracji. Jeśli zostanie, Symfony będzie szukać użytkownika samo i nigdy nie wywoła
naszej metody:

```yaml
security:
    providers:
        app_user_provider:
            entity:
                class: App\Entity\User
                # property: username - tę linię usuwamy
```

Zwrócenie `null` oznacza "nie ma takiego użytkownika". Atakujący dostaje więc ten sam komunikat co przy złym haśle, a próba
nadal liczy się do limitu dla jego adresu IP.

### O czym trzeba pamiętać?

**1. Walidacja przy rejestracji nie chroni logowania**

Przy rejestracji zwykle sprawdzamy nazwę, na przykład wyrażeniem `/^\w+$/D`, które nie przepuści znaku NUL. Logowanie to
jednak osobne wejście do aplikacji i dane trafiają tam bez tego sprawdzenia. Każde miejsce, które przyjmuje dane z zewnątrz,
musi zadbać o nie samo.

**2. Formularz na stronie niczego tu nie zabezpiecza**

Wpisanie `\u0000a` w formularzu nie zadziała, bo zostanie wysłane jako zwykłe znaki. Atakujący nie musi jednak używać naszego
formularza, może wysłać dowolne żądanie przez Postmana lub `curl`.

**3. Parametry w zapytaniu nie rozwiązują tego problemu**

Zapytania z parametrami chronią przed SQL injection, czyli wstrzyknięciem własnego kodu SQL. Tutaj zapytanie jest poprawne,
zmienia się tylko wartość, o którą pytamy.

**4. W PHP znak NUL zapisujemy w podwójnym cudzysłowie**

`"\0"` to jeden znak NUL, a `'\0'` to dwa zwykłe znaki: ukośnik i zero. Z pojedynczym cudzysłowem nasze sprawdzenie nigdy by
nie zadziałało.

**5. Limit dla adresu IP to nie wszystko**

Ktoś, kto ma wiele adresów IP, dostaje osobny limit na każdym z nich. OWASP zaleca, żeby licznik nieudanych prób był powiązany
z kontem, a nie z adresem IP. Ma to jednak swoją cenę, bo wtedy ktoś obcy może celowo zablokować nasze konto.

### Gdzie jeszcze może wystąpić podobny problem?

Znak NUL to tylko jeden z przykładów szerszego problemu, czyli różnej interpretacji tych samych danych (ang.: interpretation
conflict, CWE-436). Warto o nim pomyśleć zawsze, gdy jedna część systemu sprawdza dane, a inna ich używa.

Znanym przykładem są ścieżki do plików. Dokumentacja PHP ostrzega przed kodem, który dopisuje rozszerzenie do nazwy od
użytkownika, na przykład `$file . '.php'`. Nazwa zakończona znakiem NUL mogła sprawić, że dopisane `.php` zostało ucięte i
otwierał się zupełnie inny plik.

Dobra zasada na przyszłość: zabezpieczenie powinno sprawdzać dokładnie tę samą wartość, której potem używamy. Jeśli nie mamy
takiej pewności, odrzucamy dane, które można zrozumieć na dwa sposoby.

### Źródła

- [CWE-626: Null Byte Interaction Error (Poison Null Byte)](https://cwe.mitre.org/data/definitions/626.html)
- [CWE-436: Interpretation Conflict](https://cwe.mitre.org/data/definitions/436.html)
- [Symfony: Limiting Login Attempts](https://symfony.com/doc/current/security.html#limiting-login-attempts)
- [Symfony: User Providers](https://symfony.com/doc/current/security/user_providers.html)
- [PostgreSQL: libpq, Command Execution Functions](https://www.postgresql.org/docs/current/libpq-exec.html)
- [Kod źródłowy PHP 8.5: pdo_pgsql](https://github.com/php/php-src/blob/PHP-8.5/ext/pdo_pgsql/pgsql_statement.c)
- [PHP: Null bytes related issues](https://www.php.net/manual/en/security.filesystem.nullbytes.php)
- [PHP: Strings](https://www.php.net/manual/en/language.types.string.php)
- [RFC 8259: JSON](https://www.rfc-editor.org/rfc/rfc8259.txt)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
