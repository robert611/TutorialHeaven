### Czym jest problem N+1?

Problem N+1 (ang.: N+1 query problem) polega na tym, że zamiast pobrać potrzebne dane jednym lub dwoma zapytaniami,
aplikacja wykonuje:

- 1 zapytanie, które pobiera listę N rekordów
- N kolejnych zapytań, po jednym dla każdego rekordu z listy, żeby pobrać dane z nim powiązane

Można to porównać do zakupów z listą dziesięciu produktów. Zamiast wziąć wszystko za jednym razem, jedziemy do sklepu po
mleko, wracamy do domu, jedziemy po chleb, wracamy i tak dziesięć razy. Każda wizyta w sklepie jest krótka, ale dojazdy
zajmują całe popołudnie.

Nie jest to błąd bazy danych. Każde z tych zapytań jest poprawne i zwykle szybkie, problemem jest złe podejście programisty do pobierania rekordów, co powoduje wielką liczbę zapytań.

### Jaki problem z tego wynika?

Wyobraźmy sobie stronę z listą seriali, na której przy każdym serialu pokazujemy jego odcinki. Najpierw pobieramy seriale:

```sql
SELECT id, name FROM series;
```

A potem dla każdego z nich osobno pobieramy odcinki:

```sql
SELECT id, title FROM episode WHERE series_id = 1;
SELECT id, title FROM episode WHERE series_id = 2;
SELECT id, title FROM episode WHERE series_id = 3;
-- i tak dalej, dla każdego serialu
```

Liczba zapytań rośnie razem z liczbą danych:

| Liczba seriali | Liczba zapytań | Skąd ta liczba?                                                    |
|----------------|----------------|--------------------------------------------------------------------|
| 10             | 11             | 1 główne zapytanie + 10 zapytań o odcinki poszczególnych seriali   |
| 100            | 101            | 1 główne zapytanie + 100 zapytań o odcinki poszczególnych seriali  |
| 1000           | 1001           | 1 główne zapytanie + 1000 zapytań o odcinki poszczególnych seriali |

Każde zapytanie to osobna podróż do bazy danych i z powrotem. Na komputerze programisty, gdzie w bazie są trzy seriale,
niczego nie zauważymy. Kłopot pojawi się dopiero na produkcji.

### Rozwiązanie w SQL

Te same dane możemy pobrać jednym zapytaniem, korzystając z [JOIN](../joins/joins.md):

```sql
SELECT s.id, s.name, e.id AS episode_id, e.title
FROM series s
LEFT JOIN episode e ON e.series_id = s.id;
```

Możemy też użyć dwóch zapytań, niezależnie od tego, ile jest seriali:

```sql
SELECT id, name FROM series;
SELECT id, title, series_id FROM episode WHERE series_id IN (1, 2, 3);
```

### Skąd ten problem w Doctrine?

Pisząc zapytania ręcznie, raczej zauważymy, że wykonujemy je w pętli. W Doctrine zapytania powstają za nas, więc
łatwo je przeoczyć. W przykładach użyjemy dwóch encji, serialu i odcinka:

```php
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity(repositoryClass: SeriesRepository::class)]
class Series
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $name;

    #[ORM\OneToMany(targetEntity: Episode::class, mappedBy: 'series')]
    private Collection $episodes;

    public function __construct(string $name)
    {
        $this->name = $name;
        $this->episodes = new ArrayCollection();
    }

    // gettery
}

#[ORM\Entity(repositoryClass: EpisodeRepository::class)]
class Episode
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $title;

    #[ORM\ManyToOne(inversedBy: 'episodes')]
    #[ORM\JoinColumn(nullable: false)]
    private Series $series;

    // konstruktor i gettery
}
```

Domyślnie Doctrine stosuje leniwe ładowanie (ang.: lazy loading). Gdy pobieramy serial, jego odcinki nie są jeszcze
wczytane. Doctrine pobierze je dodatkowym zapytaniem dopiero wtedy, gdy ich użyjemy.

Samo leniwe ładowanie nie jest wadą. Jeśli odcinków nie potrzebujemy, nie tracimy czasu na ich pobieranie. Problem pojawia
się, gdy sięgamy po powiązane dane w pętli.

### Jak nieświadomie doprowadzić do N+1?

W każdym przykładzie w bazie jest 10 seriali, a każdy z nich ma 3 odcinki.

**1. Kolekcja użyta w pętli**

```php
$seriesList = $seriesRepository->findAll(); // 1 zapytanie

foreach ($seriesList as $series) {
    echo $series->getName();
    echo count($series->getEpisodes()); // 1 zapytanie dla każdego serialu
}
```

Razem 11 zapytań. Warto zauważyć, że potrzebowaliśmy tylko liczby odcinków, a Doctrine wczytał je wszystkie.
Jak policzyć je jednym zapytaniem, pokazuje [sposób 3](#jak-to-naprawić-w-doctrine).

**2. Pętla w szablonie Twig**

Kontroler wygląda niewinnie, bo wykonuje tylko jedno zapytanie:

```php
#[Route('/episodes')]
public function list(EpisodeRepository $episodeRepository): Response
{
    return $this->render('episode/list.html.twig', [
        'episodes' => $episodeRepository->findAll(),
    ]);
}
```

Pozostałe wykona szablon:

```twig
{% for episode in episodes %}
    <p>{{ episode.title }} ({{ episode.series.name }})</p>
{% endfor %}
```

`episode.series.name` wygląda jak zwykłe odczytanie wartości, ale przy pierwszym użyciu danego serialu wysyła zapytanie
do bazy.

Odcinków jest 30, wszystkie jednak należą do łącznie 10 seriali, po 3 odcinki na serial, więc zapytań jest tylko 11, a nie 31. Doctrine pamięta wczytane już encje, więc każdy serial pobiera raz.
W relacji `ManyToOne` liczba dodatkowych zapytań zależy więc od liczby różnych seriali, a nie od liczby odcinków. Jeśli każdy
odcinek należałby do innego serialu, zapytań byłoby 31.

Szablonu nie musimy zmieniać. Wystarczy, że w `EpisodeRepository` przygotujemy metodę, która pobierze odcinki razem
z serialami, i użyjemy jej w kontrolerze zamiast `findAll()`:

```php
/** @return Episode[] */
public function findAllWithSeries(): array
{
    return $this->createQueryBuilder('e')
        ->addSelect('s')
        ->join('e.series', 's')
        ->getQuery()
        ->getResult();
}
```

Teraz wykona się tylko 1 zapytanie.

**3. Zamiana encji na JSON**

```php
return $this->json($seriesRepository->findAll(), context: ['groups' => 'series:list']);
```

Serializer odczytuje wszystkie pola, które należą do podanej grupy. Jeśli kiedyś ktoś doda atrybut
`#[Groups('series:list')]` nad polem `$episodes`, zapytań zrobi się 11, chociaż kod kontrolera się nie zmienił.

Jeśli odcinki mają być w odpowiedzi, pobieramy je razem z serialami, na przykład metodą `findAllWithEpisodes()`, którą
napiszemy w następnym punkcie. Jeśli nie są potrzebne, usuwamy pole `$episodes` z tej grupy.

**4. JOIN, który niczego nie pobiera**

To podstępny przypadek, bo wygląda jak rozwiązanie problemu. W `SeriesRepository` dołączamy odcinki:

```php
// Źle: odcinki są dołączone, ale nie zostaną wczytane
return $this->createQueryBuilder('s')
    ->leftJoin('s.episodes', 'e')
    ->getQuery()
    ->getResult();
```

Doctrine wykona jednak takie zapytanie:

```sql
SELECT s.id, s.name
FROM series s
LEFT JOIN episode e ON s.id = e.series_id;
```

Jest w nim `LEFT JOIN`, ale w `SELECT` są tylko kolumny serialu. Doctrine nie dostał danych odcinków, więc użycie ich
w pętli znowu da 11 zapytań.

Samo dołączenie tabeli pozwala na przykład filtrować lub sortować po jej kolumnach. Żeby pobrać z niej dane, trzeba
o to poprosić metodą `addSelect('e')`:

```php
// Dobrze: odcinki zostaną wczytane razem z serialami
/** @return Series[] */
public function findAllWithEpisodes(): array
{
    return $this->createQueryBuilder('s')
        ->addSelect('e')
        ->leftJoin('s.episodes', 'e')
        ->getQuery()
        ->getResult();
}
```

Teraz w `SELECT` są również kolumny odcinka:

```sql
SELECT s.id, s.name, e.id, e.title, e.series_id
FROM series s
LEFT JOIN episode e ON s.id = e.series_id;
```

Ta sama pętla wykona teraz tylko 1 zapytanie. Różnica w kodzie to jedna linia:

| Zapytanie                       | Co jest w `SELECT`?       | Liczba zapytań razem z pętlą |
|---------------------------------|---------------------------|------------------------------|
| `leftJoin`                      | Tylko kolumny serialu     | 11                           |
| `leftJoin` i `addSelect('e')`   | Kolumny serialu i odcinka | 1                            |

**5. Relacja OneToOne od strony bez klucza obcego**

Załóżmy, że użytkownik ma jeden profil, a kolumna `user_id` znajduje się w tabeli profilu:

```php
#[ORM\Entity]
class User
{
    #[ORM\OneToOne(targetEntity: Profile::class, mappedBy: 'user')]
    private ?Profile $profile = null;

    // ...
}
```

Pobieramy 10 użytkowników i w ogóle nie używamy ich profili:

```php
$users = $entityManager->createQuery('SELECT u FROM App\Entity\User u')->getResult();
```

Mimo to wykona się 11 zapytań. W tabeli użytkownika nie ma informacji o profilu, więc Doctrine musi sprawdzić, czy on
istnieje, żeby wiedzieć, czy wpisać tam `null`. Metoda `findAll()` nie ma tego problemu, ponieważ sama dołącza profil przez
`LEFT JOIN`.

W zapytaniu DQL musimy dołączyć go sami, dodając `p` również do `SELECT`:

```php
$users = $entityManager->createQuery(
    'SELECT u, p FROM App\Entity\User u LEFT JOIN u.profile p'
)->getResult();
```

Wtedy wykona się tylko 1 zapytanie.

**6. Pobieranie po jednym rekordzie**

Do tego problemu nie potrzeba nawet relacji:

```php
foreach ($episodeIds as $id) {
    $episodes[] = $episodeRepository->find($id);
}
```

Zamiast tego możemy pobrać wszystkie odcinki jednym zapytaniem:

```php
$episodes = $episodeRepository->findBy(['id' => $episodeIds]);
```

### Jak zauważyć problem?

Najprościej spojrzeć na pasek narzędzi Symfony na dole strony, który pokazuje liczbę zapytań. Po kliknięciu zobaczymy ich
treść. Jeśli wiele razy powtarza się to samo zapytanie, różniące się tylko wartością parametru, to najpewniej mamy N+1.

Jeśli paska nie ma, instalujemy go poleceniem:

```bash
composer require --dev symfony/profiler-pack
```

Pasek pojawia się tylko na stronach HTML. Przy odpowiedziach JSON adres profilera znajdziemy w nagłówku
`X-Debug-Token-Link`.

Dobrym testem jest też dodanie danych. Jeśli po dodaniu dziesięciu seriali liczba zapytań wzrosła o dziesięć, znaleźliśmy
problem.

### Jak to naprawić w Doctrine?

**Sposób 1: JOIN razem z addSelect**

W Doctrine nazywa się to fetch join. Dzięki `addSelect` Doctrine pobiera także odcinki i od razu wypełnia nimi kolekcje.
Tak działa metoda `findAllWithEpisodes()` z punktu 4:

```php
$seriesList = $seriesRepository->findAllWithEpisodes();
```

Wykona się tylko 1 zapytanie. Używamy `leftJoin`, a nie `innerJoin`, żeby nie pominąć seriali bez odcinków.

**Sposób 2: osobne zapytanie z IN**

Możemy poprosić Doctrine o wczytanie odcinków od razu, ale tylko w tym jednym zapytaniu:

```php
use Doctrine\ORM\Mapping\ClassMetadata;

return $this->createQueryBuilder('s')
    ->getQuery()
    ->setFetchMode(Series::class, 'episodes', ClassMetadata::FETCH_EAGER)
    ->getResult();
```

Wykonają się 2 zapytania: jedno o seriale i jedno o odcinki, z warunkiem `WHERE series_id IN (...)`. Przy większej
liczbie seriali Doctrine podzieli je na paczki, domyślnie po 100.

**Sposób 3: pobieramy tylko to, co potrzebne**

Jeśli chcemy pokazać samą liczbę odcinków, nie musimy ich wczytywać. Niech policzy je baza danych, a wynik zapiszemy
w prostym obiekcie:

```php
final readonly class SeriesRow
{
    public function __construct(
        public string $name,
        public int $episodeCount,
    ) {
    }
}
```

```php
/** @return SeriesRow[] */
public function findRows(): array
{
    return $this->getEntityManager()->createQuery(
        'SELECT NEW App\Dto\SeriesRow(s.name, COUNT(e.id))
         FROM App\Entity\Series s
         LEFT JOIN s.episodes e
         GROUP BY s.id, s.name'
    )->getResult();
}
```

Wykona się 1 zapytanie, które zwróci jeden wiersz na serial.

| Sposób                        | Liczba zapytań | Kiedy się sprawdza?                                       |
|-------------------------------|----------------|-----------------------------------------------------------|
| `leftJoin` i `addSelect`      | 1              | Potrzebujemy encji razem z jedną relacją                  |
| `setFetchMode`                | 2              | Potrzebujemy dużej kolekcji lub kilku kolekcji            |
| `SELECT NEW` z `COUNT`        | 1              | Potrzebujemy tylko podsumowania, a nie całych encji       |

Liczba zapytań dotyczy naszego przykładu z 10 serialami i jedną relacją.

### O czym trzeba pamiętać?

**1. LIMIT liczy wiersze, a nie seriale**

Po dołączeniu odcinków każdy serial zajmuje tyle wierszy, ile ma odcinków. Jeśli do zapytania z `addSelect('e')` dodamy
`setMaxResults(5)`, dostaniemy 5 wierszy, czyli w naszym przykładzie tylko 2 seriale, z czego drugi bez jednego odcinka.
Przy stronicowaniu używamy klasy `Paginator`:

```php
use Doctrine\ORM\Tools\Pagination\Paginator;

$query = $this->createQueryBuilder('s')
    ->addSelect('e')
    ->leftJoin('s.episodes', 'e')
    ->orderBy('s.id')
    ->setMaxResults(5)
    ->getQuery();

$seriesList = new Paginator($query);
```

Paginator najpierw znajdzie identyfikatory 5 seriali, a potem pobierze je z wszystkimi odcinkami.

**2. Dołączanie kilku kolekcji mnoży wiersze**

Jeśli serial ma 3 odcinki i 2 tagi, po dołączeniu obu kolekcji baza zwróci dla niego 3 × 2 = 6 wierszy. Przy 100 odcinkach
i 20 tagach będzie to już 2000 wierszy dla jednego serialu. Wtedy lepiej pobrać kolekcje osobnymi zapytaniami, na przykład
sposobem 2.

**3. Warunek na dołączonej relacji daje niepełną kolekcję**

Jeśli do zapytania z `addSelect('e')` dodamy warunek na odcinki, na przykład `where('e.title LIKE :title')`, metoda
`getEpisodes()` zwróci tylko pasujące odcinki, tak jakby innych nie było. Jeśli chcemy filtrować seriale, ale potrzebujemy
wszystkich ich odcinków, warunek trzeba sprawdzić osobnym dołączeniem, bez `addSelect`.

**4. EXTRA_LAZY nie usuwa problemu**

Po ustawieniu `fetch: 'EXTRA_LAZY'` na relacji metoda `count()` nie wczytuje całej kolekcji, tylko wykonuje
`SELECT COUNT(*)`. Każde zapytanie jest lżejsze, ale w pętli nadal będzie ich 11.

### Czy zawsze trzeba usuwać N+1?

Nie. Warto to zrobić, gdy lista może rosnąć lub strona jest często odwiedzana. Jeśli lista ma zawsze kilka pozycji,
dodatkowe zapytania mogą być niezauważalne.

Nie warto też na wszelki wypadek dołączać wszystkich relacji do każdego zapytania. Pobieralibyśmy wtedy dane, których nikt
nie używa. Najlepiej przygotować w repozytorium osobną metodę dla konkretnego widoku, taką jak `findAllWithEpisodes()`.

### Źródła

- [Doctrine ORM: DQL, Joins](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/dql-doctrine-query-language.html)
- [Doctrine ORM: Working with Objects](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/working-with-objects.html)
- [Doctrine ORM: Pagination](https://www.doctrine-project.org/projects/doctrine-orm/en/current/tutorials/pagination.html)
- [Doctrine ORM: Extra Lazy Associations](https://www.doctrine-project.org/projects/doctrine-orm/en/current/tutorials/extra-lazy-associations.html)
- [Doctrine ORM: FAQ, Performance](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/faq.html)
- [Symfony: Databases and the Doctrine ORM](https://symfony.com/doc/current/doctrine.html)
- [Symfony: Doctrine Associations](https://symfony.com/doc/current/doctrine/associations.html)
- [Symfony: Serializer](https://symfony.com/doc/current/serializer.html)
- [Symfony: Profiler](https://symfony.com/doc/current/profiler.html)
