### Czym są postacie normalne?

Postacie normalne (ang.: normal forms) to zasady, które pomagają zdecydować, jakie tabele utworzyć i które kolumny do nich
włożyć. Ich głównym celem jest to, żeby każda informacja była zapisana tylko w jednym miejscu. Samo przebudowywanie tabel
według tych zasad nazywamy normalizacją (ang.: normalization).

Podstawowych postaci jest pięć. Oznacza się je skrótami od 1NF do 5NF, a każda kolejna wymaga spełnienia wszystkich
poprzednich. Pomiędzy trzecią i czwartą jest jeszcze postać Boyce'a-Codda (BCNF), czyli nieco ostrzejsza wersja trzeciej.

Można to porównać do numeru telefonu znajomego. Jeśli zapiszemy go na pięciu karteczkach w różnych miejscach, to po
zmianie numeru musimy odnaleźć i poprawić wszystkie pięć. Wystarczy, że zapomnimy o jednej, i nie będziemy wiedzieć,
który numer jest prawdziwy. Jeśli numer jest tylko w kontaktach w telefonie, poprawiamy go raz.

Postacie normalne nie są funkcją MySQL, a częścią teorii relacyjnych baz danych. MySQL nie sprawdzi, czy nasze tabele je
spełniają. Daje nam jednak narzędzia, którymi je wprowadzamy, na przykład klucze główne i obce.

### Jaki problem rozwiązują?

Wyobraźmy sobie sklep internetowy, który wszystko o zamówieniach trzyma w jednej tabeli:

| order_id | customer_id | customer_name | customer_email     | products              |
|----------|-------------|---------------|--------------------|-----------------------|
| 1        | 10          | Ania          | ania@example.com   | Kubek x2, Koszulka x1 |
| 2        | 10          | Ania          | ania@example.com   | Kubek termiczny x1    |
| 3        | 11          | Bartek        | bartek@example.com | Koszulka x3           |

Dane Ani powtarzają się w dwóch wierszach. Takie zbędne powtórzenia to nadmiarowość, inaczej redundancja
(ang.: redundancy). Prowadzi ona do trzech rodzajów problemów, nazywanych anomaliami (ang.: anomalies):

- Przy aktualizacji: Ania zmienia adres e-mail, a my poprawiamy go tylko w zamówieniu 1. Teraz w bazie są dwa różne adresy
  i nie wiadomo, który jest właściwy.
- Przy dodawaniu: nie możemy zapisać nowego klienta, dopóki nie złoży zamówienia, bo nie mamy dla niego `order_id`.
- Przy usuwaniu: gdy usuniemy zamówienie 3, razem z nim znikną jedyne dane Bartka.

Naprawimy tę tabelę krok po kroku.

### Dwa pojęcia, które warto znać

**Klucz kandydujący** (ang.: candidate key) to najmniejszy zestaw kolumn, który jednoznacznie wskazuje wiersz. Tabela może
mieć kilka takich kluczy, a jeden z nich wybieramy na klucz główny (ang.: primary key). Jeśli klucz składa się z kilku
kolumn, nazywamy go złożonym (ang.: composite key). Powtórzę, że klucz kandydujący nie musi być kluczem obcym. W tabeli zawierającej kolumny `id`, `order_id`, `user_id` formalnie to `id` jest kluczem głównym, jednak `order_id` i `user_id` dalej opisują wiersz i wchodzą w skład klucza kandydującego.


**Zależność funkcyjna** (ang.: functional dependency) oznacza, że jedna wartość wyznacza drugą. Jeśli znamy `customer_id`,
to znamy też e-mail klienta, bo klient o danym numerze ma u nas tylko jeden adres. Mówimy, że `customer_email` zależy od
`customer_id`.

O tym, jakie są zależności, decydują zasady działania naszej aplikacji, a nie dane, które akurat są w tabeli.

### Pierwsza postać normalna (1NF)

**Zasada:** w każdym polu jest jedna wartość, a nie lista wartości.

W naszej tabeli powyżej łamie ją kolumna `products`. Spróbujmy znaleźć zamówienia, w których jest zwykły kubek:

```sql
SELECT order_id FROM order_raw WHERE products LIKE '%Kubek%';
```

Dostaniemy zamówienia 1 i 2, choć w drugim jest kubek termiczny. Trudno też policzyć sprzedane sztuki, bo liczba jest
częścią tekstu.

Rozwiązaniem jest osobny wiersz dla każdego produktu w zamówieniu. Przy okazji nadajemy produktom numery:

| order_id | product_id | product_name    | quantity | customer_id | customer_name | customer_email     |
|----------|------------|-----------------|----------|-------------|---------------|--------------------|
| 1        | 100        | Kubek           | 2        | 10          | Ania          | ania@example.com   |
| 1        | 101        | Koszulka        | 1        | 10          | Ania          | ania@example.com   |
| 2        | 102        | Kubek termiczny | 1        | 10          | Ania          | ania@example.com   |
| 3        | 101        | Koszulka        | 3        | 11          | Bartek        | bartek@example.com |

Pojedynczy wiersz wskazuje teraz para `order_id` i `product_id`, więc to ona jest kluczem głównym.

Kolumny `product_1`, `product_2` i `product_3` nie są dobrym rozwiązaniem. Przy czwartym produkcie musielibyśmy zmieniać
tabelę, a szukając produktu, sprawdzać każdą z tych kolumn.

Powtórzeń na razie jest nawet więcej niż na początku. Zajmą się nimi następne postacie.

### Druga postać normalna (2NF)

**Zasada:** tabela spełnia 1NF, a żadna kolumna spoza klucza kandydującego nie zależy tylko od części takiego klucza.

Ta zasada ma znaczenie tylko wtedy, gdy tabela ma klucz złożony, czyli składający się z co najmniej dwóch kolumn. Klucz z
jednej kolumny nie ma części, od której coś mogłoby zależeć. Jeśli więc wszystkie klucze kandydujące tabeli są
jednokolumnowe i spełnia ona 1NF, to automatycznie spełnia też 2NF.

Najczęściej chodzi po prostu o złożony klucz główny. Zasada mówi jednak o kluczach kandydujących, bo złożony klucz może
istnieć w tabeli także wtedy, gdy kluczem głównym jest osobna kolumna `id`. Wracamy do tego w
[pułapkach](#o-czym-trzeba-pamiętać).

W naszej tabeli kluczem głównym jest para `order_id` i `product_id`. Innych kluczy kandydujących nie ma, więc dalej piszemy
krótko "klucz". Sprawdźmy, od czego zależą pozostałe kolumny:

| Kolumna                                          | Od czego zależy?          | Czy to cały klucz? |
|--------------------------------------------------|---------------------------|--------------------|
| `quantity`                                       | `order_id` i `product_id` | Tak                |
| `product_name`                                   | tylko `product_id`        | Nie                |
| `customer_id`, `customer_name`, `customer_email` | tylko `order_id`          | Nie                |

Zależność od części klucza nazywamy zależnością częściową (ang.: partial dependency). To przez nią nazwa "Koszulka" jest
zapisana dwa razy. Kolumny przenosimy więc do tabel, w których będą zależeć od całego klucza:

- produkty: `id`, `name`
- zamówienia: `id`, `customer_id`, `customer_name`, `customer_email`
- pozycje zamówienia: `order_id`, `product_id`, `quantity`

### Trzecia postać normalna (3NF)

**Zasada:** tabela spełnia 2NF, a kolumny spoza kluczy kandydujących nie zależą od innych kolumn spoza tych kluczy.

Tabela zamówień wygląda teraz tak:

| id | customer_id | customer_name | customer_email     |
|----|-------------|---------------|--------------------|
| 1  | 10          | Ania          | ania@example.com   |
| 2  | 10          | Ania          | ania@example.com   |
| 3  | 11          | Bartek        | bartek@example.com |

Numer zamówienia wyznacza klienta, a dopiero klient wyznacza imię i e-mail. Taka zależność przez pośrednika to zależność
przechodnia (ang.: transitive dependency). E-mail jest informacją o kliencie, a nie o zamówieniu, więc klienci dostają
własną tabelę. Ostatecznie mamy cztery tabele:

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE customer_order (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer (id)
);

CREATE TABLE order_item (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES customer_order (id),
    FOREIGN KEY (product_id) REFERENCES product (id)
);
```

Wszystkie trzy anomalie zniknęły. E-mail zmieniamy w jednym wierszu, klienta możemy dodać bez zamówienia, a usunięcie
zamówienia nie usuwa klienta.

Gdy potrzebujemy danych w jednym miejscu, łączymy tabele za pomocą [JOIN](../joins/joins.md):

```sql
SELECT o.id AS order_id, c.name AS customer, p.name AS product, i.quantity
FROM customer_order o
INNER JOIN customer c ON c.id = o.customer_id
INNER JOIN order_item i ON i.order_id = o.id
INNER JOIN product p ON p.id = i.product_id
ORDER BY o.id, p.id;
```

Drugą i trzecią postać łatwo zapamiętać dzięki zdaniu Williama Kenta: kolumna spoza klucza ma mówić o kluczu, o całym
kluczu i o niczym innym niż klucz.

### Postać normalna Boyce'a-Codda (BCNF)

**Zasada:** jeśli jakaś kolumna lub zestaw kolumn wyznacza inną kolumnę, to musi jednoznacznie wskazywać cały wiersz.

3NF dotyczy kolumn spoza kluczy, a BCNF obejmuje również kolumny, które do nich należą. Różnica pojawia się rzadko, tylko
wtedy, gdy tabela ma kilka kluczy kandydujących, które mają wspólne kolumny.

Załóżmy, że klienci naszego sklepu mają stałych konsultantów. Obowiązują dwie zasady:

- w danej kategorii klient ma jednego konsultanta
- konsultant zajmuje się tylko jedną kategorią

| customer | category | consultant |
|----------|----------|------------|
| Ania     | Odzież   | Celina     |
| Bartek   | Odzież   | Celina     |
| Ania     | Kuchnia  | Darek      |

Wiersz wskazuje para `customer` i `category`, ale również para `customer` i `consultant`. Każda kolumna należy więc do
któregoś klucza i 3NF jest spełniona. Mimo to informacja, że Celina zajmuje się odzieżą, powtarza się. Konsultant wyznacza
kategorię, ale sam nie wskazuje wiersza, więc BCNF nie jest spełniona.

Rozwiązaniem są dwie tabele:

- konsultanci: `consultant`, `category`, z kluczem `consultant`
- przypisania: `customer`, `consultant`, z kluczem złożonym z obu kolumn

Ma to swoją cenę. Klucze tych tabel nie dopilnują już pierwszej zasady, więc Ania mogłaby dostać dwóch konsultantów od
odzieży. Musielibyśmy sprawdzać to w inny sposób, na przykład w aplikacji. Dlatego w takim przypadku czasem świadomie
zostaje się przy 3NF.

### Czwarta postać normalna (4NF)

**Zasada:** tabela spełnia BCNF i nie łączy dwóch niezależnych od siebie list dotyczących tej samej rzeczy.

Każdy produkt ma kilka tagów i kilka sposobów dostawy. Zapiszmy je w jednej tabeli, w której kluczem są wszystkie trzy
kolumny:

| product | tag     | delivery  |
|---------|---------|-----------|
| Kubek   | prezent | kurier    |
| Kubek   | prezent | paczkomat |
| Kubek   | kuchnia | kurier    |
| Kubek   | kuchnia | paczkomat |

Tagi nie mają nic wspólnego z dostawą, więc musimy zapisać każdy tag z każdym sposobem dostawy. Dodanie jednego tagu to dwa
nowe wiersze, a przy pięciu sposobach dostawy byłoby ich pięć. Taką sytuację opisuje zależność wielowartościowa
(ang.: multivalued dependency): produkt wyznacza całą listę tagów, niezależnie od dostawy.

Każda lista powinna mieć własną tabelę:

```sql
CREATE TABLE product_tag (
    product_id INT NOT NULL,
    tag VARCHAR(50) NOT NULL,
    PRIMARY KEY (product_id, tag),
    FOREIGN KEY (product_id) REFERENCES product (id)
);

CREATE TABLE product_delivery (
    product_id INT NOT NULL,
    delivery VARCHAR(50) NOT NULL,
    PRIMARY KEY (product_id, delivery),
    FOREIGN KEY (product_id) REFERENCES product (id)
);
```

Ważne jest słowo "niezależnych". Gdyby tabela przechowywała dostępne kolory i rozmiary koszulki, a czerwona była tylko w
rozmiarze M, to połączenie koloru z rozmiarem byłoby ważną informacją. Wtedy jedna tabela jest poprawna.

### Piąta postać normalna (5NF)

**Zasada:** tabela spełnia 4NF i nie da się jej podzielić na mniejsze tabele, z których zawsze odtworzymy te same dane.
Nie liczy się podział, w którym każda z mniejszych tabel zachowuje klucz pierwotnej tabeli.

Nasz sklep kupuje towar od przedstawicieli handlowych. Zapisujemy, kto oferuje jaki produkt i której firmy:

| agent | company | product    |
|-------|---------|------------|
| Jan   | Alfa    | wiertarka  |
| Jan   | Alfa    | szlifierka |
| Jan   | Beta    | wiertarka  |
| Jan   | Beta    | szlifierka |
| Ola   | Alfa    | wiertarka  |

Zwykle taka tabela jest poprawna. Załóżmy jednak, że obowiązuje zasada: jeśli przedstawiciel reprezentuje firmę, firma
produkuje dany produkt, a przedstawiciel sprzedaje ten rodzaj produktu, to na pewno oferuje ten produkt tej firmy.

Wtedy wiersze wynikają z trzech prostszych informacji i to je powinniśmy zapisać:

```sql
CREATE TABLE agent_company (
    agent VARCHAR(50) NOT NULL,
    company VARCHAR(50) NOT NULL,
    PRIMARY KEY (agent, company)
);

CREATE TABLE company_product (
    company VARCHAR(50) NOT NULL,
    product VARCHAR(50) NOT NULL,
    PRIMARY KEY (company, product)
);

CREATE TABLE agent_product (
    agent VARCHAR(50) NOT NULL,
    product VARCHAR(50) NOT NULL,
    PRIMARY KEY (agent, product)
);
```

Pierwotną tabelę odtworzymy zapytaniem:

```sql
SELECT ac.agent, ac.company, cp.product
FROM agent_company ac
INNER JOIN company_product cp ON cp.company = ac.company
INNER JOIN agent_product ap ON ap.agent = ac.agent AND ap.product = cp.product;
```

Potrzebne są wszystkie trzy tabele. Bez `agent_product` wyszłoby, że Ola oferuje też szlifierkę firmy Alfa, a to nieprawda.
Taką zależność, w której dane można odtworzyć przez złączenie mniejszych tabel, nazywamy zależnością złączeniową
(ang.: join dependency).

Jeśli podobnej zasady nie ma, tabeli nie wolno tak dzielić, bo po złączeniu mogłyby pojawić się nieprawdziwe wiersze.

### Podsumowanie postaci

| Postać | Pytanie kontrolne                                                 | Co robimy, gdy odpowiedź brzmi "tak"?       |
|--------|-------------------------------------------------------------------|---------------------------------------------|
| 1NF    | Czy w jednym polu jest lista wartości?                            | Zapisujemy każdą wartość w osobnym wierszu  |
| 2NF    | Czy kolumna spoza klucza zależy tylko od części klucza złożonego? | Przenosimy ją do tabeli z tą częścią klucza |
| 3NF    | Czy kolumna spoza klucza zależy od innej kolumny spoza klucza?    | Tworzymy tabelę dla tej innej kolumny       |
| BCNF   | Czy coś, co nie wskazuje całego wiersza, wyznacza inną kolumnę?   | Wydzielamy tę zależność do osobnej tabeli   |
| 4NF    | Czy tabela łączy dwie niezależne listy?                           | Każda lista dostaje własną tabelę           |
| 5NF    | Czy wiersze wynikają z kilku prostszych informacji?               | Zapisujemy te prostsze informacje           |

### Postacie normalne w Symfony

W Doctrine tabele powstają z encji, więc te same zasady stosujemy, projektując klasy. Zamówienie nie ma pól z imieniem i
adresem e-mail klienta, a relację do encji `Customer`. Pozycja zamówienia ma własną encję, bo oprócz połączenia zamówienia z
produktem przechowuje liczbę sztuk:

```php
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'customer_order')]
class Order
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    public function __construct(
        #[ORM\ManyToOne]
        #[ORM\JoinColumn(nullable: false)]
        private Customer $customer,
    ) {
    }
}

#[ORM\Entity]
class OrderItem
{
    public function __construct(
        #[ORM\Id, ORM\ManyToOne]
        #[ORM\JoinColumn(nullable: false)]
        private Order $order,

        #[ORM\Id, ORM\ManyToOne]
        #[ORM\JoinColumn(nullable: false)]
        private Product $product,

        #[ORM\Column]
        private int $quantity,
    ) {
    }
}
```

Atrybut `Id` przy obu relacjach tworzy klucz złożony z zamówienia i produktu, taki sam jak w naszej tabeli `order_item`.

### O czym trzeba pamiętać?

**1. Dodanie kolumny id nie naprawia tabeli**

Gdybyśmy do tabeli z rozdziału o 1NF dodali kolumnę `id` i zrobili z niej klucz główny, nazwa produktu nadal by się
powtarzała. Para `order_id` i `product_id` wciąż jest kluczem kandydującym, a zasady dotyczą wszystkich takich kluczy, nie
tylko głównego.

**2. Nie każde powtórzenie jest błędem**

Cena produktu i cena, po której ktoś go kupił, to dwie różne informacje. Pierwsza zależy od produktu, a druga od konkretnej
pozycji zamówienia. Jeśli zapiszemy cenę zakupu w `order_item`, nie złamiemy 3NF, a późniejsza zmiana ceny produktu nie
zmieni starych zamówień.

**3. Same osobne tabele nie wystarczą**

Bez klucza obcego (ang.: foreign key) moglibyśmy zapisać zamówienie klienta, który nie istnieje. Klucz obcy na to nie
pozwoli. MySQL sam utworzy też indeks na jego kolumnie, jeśli odpowiedniego jeszcze nie ma.

**4. Postacie normalne nie wykryją powtórzeń pomiędzy tabelami**

Każdą tabelę oceniamy osobno. Jeśli ten sam e-mail zapiszemy w tabeli klientów i w drugiej tabeli z kluczem `customer_id`,
obie mogą spełniać wszystkie postacie, a informacja i tak będzie w dwóch miejscach.

### Do której postaci dążyć?

Dobrym celem na początek jest trzecia postać normalna. Dokumentacja MySQL zaleca, żeby zwykle unikać powtarzania danych i
wskazuje właśnie 3NF. Dalsze postacie są potrzebne rzadziej, ale warto je rozpoznawać, szczególnie czwartą, bo dwie
niezależne listy łatwo przez przypadek połączyć w jednej tabeli.

Czasem świadomie robimy krok w drugą stronę i powtarzamy dane, żeby szybciej je odczytywać. To denormalizacja
(ang.: denormalization).

|                     | Tabele znormalizowane          | Tabele zdenormalizowane                      |
|---------------------|--------------------------------|----------------------------------------------|
| Zmiana informacji   | W jednym miejscu               | W każdym miejscu, w którym jest powtórzona   |
| Odczyt              | Częściej wymaga złączeń        | Częściej wystarczy jedna tabela              |
| Ryzyko sprzeczności | Mniejsze                       | Większe, o zgodność kopii musimy zadbać sami |
| Przykład            | Zamówienia i klienci w sklepie | Tabela z podsumowaniem sprzedaży do raportów |

Najbezpieczniej zacząć od tabel znormalizowanych, a dane powtarzać dopiero wtedy, gdy pomiary pokażą, że odczyt jest za
wolny. Pomoże w tym [EXPLAIN](../explain_and_analyze/explain_and_analyze.md).

### Źródła

- [MySQL 8.4: Optimizing Data Size](https://dev.mysql.com/doc/refman/8.4/en/data-size.html)
- [MySQL 8.4: FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)
- [William Kent: A Simple Guide to Five Normal Forms in Relational Database Theory (PDF)](https://www.cs.helsinki.fi/u/ahslaaks/tikape/kent.pdf)
- [Microsoft: Database normalization description](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/access/database-normalization-description)
- [Doctrine ORM: Association Mapping](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/association-mapping.html)
- [Doctrine ORM: Composite and Foreign Keys as Primary Key](https://www.doctrine-project.org/projects/doctrine-orm/en/current/tutorials/composite-primary-keys.html)
- [Wikipedia: Database normalization](https://en.wikipedia.org/wiki/Database_normalization)
- [Wikipedia: Second normal form](https://en.wikipedia.org/wiki/Second_normal_form)
- [Wikipedia: Third normal form](https://en.wikipedia.org/wiki/Third_normal_form)
- [Wikipedia: Boyce–Codd normal form](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form)
- [Wikipedia: Fourth normal form](https://en.wikipedia.org/wiki/Fourth_normal_form)
- [Wikipedia: Fifth normal form](https://en.wikipedia.org/wiki/Fifth_normal_form)
