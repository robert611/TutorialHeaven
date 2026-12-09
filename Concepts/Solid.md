## 1. Single responsibility principle (Zasada pojedyńczej odpowiedzialności)

Ta zasada mówi, że każda klasa w projekcie powinna skupiać się na jednym zagadnieniu.

Jest to antyteza wielkich plików, składających się z tysięcy linii kodu o ogólnych nazwach. Np.: klasa `ProductManager`,
która będzie zajmowała się tworzeniem zasobu produktu, powiązanych zasobów jak `ProductCategory`, `ProductParameter`,
zawierać pomocnicze funkcje do budowy widoków związanych z zarządzaniem produktów oraz każdej wyobrażalnej metody 
jakkolwiek powiązanej z zarządzaniem produktami.

Poprawną implementacją jest precyzyjnie nazwana klasa o jasno zakreślonych granicach tego, czym się zajmuje. Np.:
1. `ValidateProductDataService.php`
2. `ValidateProductCategoryDataService.php`
3. `ValidateProductParameterDataService.php`

Każda z wyżej wymienionych klas mogłaby przyjmować dane, na podstawie których chcemy utworzyć jeden z zasobów, następnie
zwracać listę potencjalnych naruszeń poprawności danych i na tym kończy się odpowiedzialność tych klas. Logika odpowiedzialna
za utworzenie zasobu w bazie danych, wysłaniu powiadomień mailowych, propagacji wydarzeń w systemie bądź przygotowaniu
komunikatów błędów będzie znajdować się w osobnych klasach.

Nie znaczy to jednak, że klasa musi składać się z tylko jednej metody i zadania, mogą znajdować się w niej powiązane funkcjonalności,
jeśli są skupione w okół jednego aktora (zasobu, wydarzenia). Np.: w porządku będzie umieścić wszystkie operacje crud
dla danej encji w tej samej klasie, jeśli logika nie jest na tyle zawiła, że wymaga klas pomocniczych.

Praktycznym skutkiem ubocznym wielki klas przy pracy w zespole są konflikty Git, nawet gdy dwie osoby pracują nad pozornie
innymi funkcjonalnościami, mogą edytować sekcje importów oraz konstruktor w tym samych klasach.

## 2. Open/closed principle (Zasada otwarte-zamknięte)

Kod powinien być otwarty na rozszerzenia, ale zamknięty na modyfikację.

W tej zasadzie chodzi o zastąpienie rozbudowanych warunków kondycyjnych jak `if` oraz `switch` obiektami o tym samym interfejsie.
Wyobraźmy sobie metodę, która zajmuje się wyświetlaniem opisu pokemonów, w projekcie znajdują się dane o 10 pokemonach a
my chcemy dodać jedenastego. Metoda budując opis pokemona zawiera jego statystyki, wygląd, ataki, opis zachowania, 
miejsce występowania. Podczas dodawania każdego pokemona dodawany jest nowy warunek if porównywany do nazwy pokemona. 
Wraz z każdym nowym pokemonem musimy edytować tę metodę, tak jak inne metody zajmujące się wyliczaniem ataków pokemona, spotykaniem go w dziczy, łapaniem pokemona itd. Wszędzie tam trzeba dopisać nowy warunek kondycyjny.

Alternatywą jest oprzeć takie metody na obiektach o wspólnym typie, np.: `PokemonInterface`, interfejs będzie gwarantował, że podana w argumencie klasa zawiera wszystkie niezbędne dane. Przy dodawaniu nowego pokemona wystarczy będzie implementować interfejs a klasę będzie można przekazać do wszystkich metod opierający się na `PokemonInterface` bez żadnych zmian w ich ciele.

```php
public function presentPokemon(PokemonInterface $pokemon)
{
    $description = '';
    $description .= 'Nazwa pokemona: ' . $pokemon->getName();
    $description .= 'Typ pokemona: ' . $pokemon->getType();
    $description .= 'Zachowanie pokemona: ' . $pokemon->getBehaviour();
}
```

W przypadku gdy nasz wysoko poziomowy kod opiera się już na klasie, warto przemyśleć czy ta klasa będzie kiedyś wymienialna
na inny obiekt o podobnym interfejsie. Np.:

```php
public function createTestDatabase(MysqlDatabaseConnector $connector)
{
    $this->connector->createTestDatabase();
    
    // reszta kodu
}
```

Używamy specyficznie klasy łączącej się z bazą danych MySQL, jeśli w przyszłości będziemy dawać możliwości używania 
PostgreSql lub SQLite będzie trzeba edytować funkcję `createTestDatabase` żeby nie przyjmowała za-hard-kodowanej klasy
łączącej się z MySQL tylko interfejsu za którym będzie stać jeden z wielu silników bazy danych.

```php
interface DatabaseConnectorInterface
{
    public function createTestDatabase(): void;
}

class MysqlDatabaseConnector implements DatabaseConnectorInterface
{
    public function createTestDatabase(): void
    {
        // do something        
    }
}

class MysqlPostgreSQLConnector implements DatabaseConnectorInterface
{
    public function createTestDatabase(): void
    {
        // do something        
    }
}

public function createTestDatabase(DatabaseConnectorInterface $connector)
{
    $this->connector->createTestDatabase();
    
    // reszta kodu
}
```

Nie znaczy to jednak, że istniejącego kodu nigdy nie wolno modyfikować. Celem tej zasady nie jest całkowite wyeliminowanie zmian, lecz ograniczenie konieczności modyfikowania stabilnego kodu za każdym razem, gdy chcemy rozszerzyć jego funkcjonalność. Jeżeli zmieniają się wymagania biznesowe albo dotychczasowa implementacja zawiera błędy, modyfikacja kodu może być jak najbardziej uzasadniona.

Open/Closed Principle nie oznacza, że do każdej klasy należy od razu dodawać interfejsy i osobne implementacje. Warto je stosować tam, gdzie istnieje realna potrzeba rozszerzania funkcjonalności. W przeciwnym razie można niepotrzebnie skomplikować prosty kod.

## 3. Liskov substitution principle (Metoda podstawienia Liskov)

Załóżmy, że mamy w projekcie trzy klasy, klasę bazową o nazwie `Auto` oraz dwie klasy pochodne `Audi` i `Mercedes`, które dziedziczą po klasie `Auto`.

Zgodnie z `Liskov substitution principle` każda z tych klas musi być zamienna w kodzie klienckim. Następująca funkcja powinna zadziałać tak samo, niezależnie, którą z klas przekażemy jej jako argument:

```php
function presentAuto(Auto $auto): void
{
    echo $auto->getName();
    echo $auto->getColor();
    echo $auto->getProductionYear();
    echo $auto->getCargoBed();
}
```

Złamalibyśmy tę zasadę, gdyby klasa `Mercedes` nie implementowała jednej z metod analogicznie do swoich odpowiedników, przykładowo metoda `getCargoBed` rzucałaby wyjątek, ponieważ samochody marki Mercedes nie mają otwartego bagażnika, tak jak w samochodach Pick-up. To sprawia, że zachowanie różnych klas o tym samym typie `Auto` się różni i nie jest zamienne.

Można też powiedzieć, że klasa pochodna dziedzicząca typ klasy bazowej, powinna również dziedziczyć jej zachowanie.

Żeby dalej zapewniać zgodność zachowania pomiędzy klasami tego samego typu, ich korespondencyjne metody powinny zwracać odpowiedzi w tym samym formacie.

## 4. Interface Segregation Principle (Zasada segregacji interfejsów)

Klasy implementujące interfejsy nie powinny być zmuszane do implementowania metod, których nie używają.

Jest to prawdopodobnie najprostsza zasada SOLID, ujmując to inaczej, chodzi w niej o to, żeby nie implementować 
interfejsu, jeśli klasa go implementująca, nie będzie używać wszystkich jego metod.

Z akapitu powyżej możemy wyciągnąć, że interfejsy nie powinny być przeładowane wieloma metodami, które nie są ze sobą 
blisko powiązane, jeśli tak by było, mało która klasa implementująca interfejs będzie rzeczywiście potrzebować 
wszystkich tych metod.

Dobry interfejs powinien zawierać powiązane ze sobą metody, tak, żeby klasa go implementująca ich wszystkich używała.

Naruszając tę zasadę, automatycznie naruszamy też `Liskov substituion principle`, ponieważ oznaczałoby to, 
że nie wszystkie pochodne interfejsu implementujące wszystkie jego metody są ze sobą zamienne.

Wykluczając bardziej zawiły kod, to właśnie złamanie `Liskov substitution principle` jest tutaj największym zagrożeniem,
brak implementacji wszystkich metod interfejsu może skończyć się niewłaściwym użyciem jego pochodnej klasy. Gdzie ufając
kontraktowi, nieświadomie podsuniemy klasę niespełniającą jego wymagań.

Wiele dedykowanych interfejsów jest lepsze niż jeden ogólny.

Gdy interfejsy są mniej ogóle, a bardziej dedykowane konkretnemu zagadnieniu, łatwiej jest je dokładnie nazwać,
czyni to kod czytelniejszym.

## 5. Dependency Inversion Principle (Zasada odwrócenia zależności)

Definicja tej zasady:

High-level modules should not depend on low-level modules. Both should depend on abstractions.
Abstractions should not depend on details. Details should depend on abstractions.

Jest to chyba najtrudniejsza z zasad SOLID. Jednak wczytując się w definicje poprzednich zasad oraz uwzględniając nacisk
na używanie interfejsów, klas ogólnych, po których klasy bardziej szczegółowe dziedziczą, rysuje się dość jasny obraz
tego, o co tu chodzi.

Fundamentalne jest zastosowanie interfejsu jako bariery pomiędzy nisko poziomowymi oraz wysoko poziomowymi klasami.
- Nisko poziomowe klasy to implementacje interfejsu. Np.: klasa `RenaultMegane` jest nisko poziomową klasę 
implementujące interfejs `RenaultModel`.
- Wysoko poziomowe klasy to te, które używają interfejsu a przez to jego implementacji do wykonania jakiegoś działania.
Np.: metoda `suggestRenaultCarModelToUser(RenaultModel $car)`.

Gdyby pomiędzy klasą nisko i wysoko poziomową nie było interfejsu, klasy wysokopoziomowe musiałyby korzystać
bezpośrednio z za-hard-kodowanych klas nisko poziomowych. Czyli zamiast interfejsu `Auto`, 
używałyby od razu jego implementacji `Mercedes` lub `Ford`.

```php
function presentCar(Auto $car)
{
    echo $car->describeEngine();
    echo $car->describeSeats();
}

function presentCar(Ford $ford)
{
    echo $ford->describeEngine();
    echo $ford->describeSeats();
}

function presentCar(Mercedes $mercedes)
{
    echo $mercedes->describeEngine();
    echo $mercedes->describeSeats();
}

```

Bez interfejsu oddzielającego klasy nisko i wysoko poziomowe nie stosujemy zasady `Liskov Substitution Principle`. Ponieważ nie mamy kontraktu, który zadbałby o jednakowe działanie klas reprezentujących różne samochody.
Dodatkowo naruszamy zasadę `Open/Closed Principle`, ponieważ skoro wysoko poziomowa funkcja używa konkretnej
implementacji samochodu, podczas dodania nowej implementacji, musimy jakoś tę metodę edytować, żeby dostosować ją do 
nowego typu samochodu.

Z kolei staranna implementacja zasad `Liskov Substitution Principle` oraz `Open/Closed Principle` automatycznie sprawia,
że stosujemy się także do zasady `Dependency Inversion Principle`.

https://stackify.com/dependency-inversion-principle/
