### Czym są relacje między tabelami?

Relacja (ang.: relationship) mówi, ile wierszy jednej tabeli może być powiązanych z iloma wierszami drugiej. Wyróżniamy
trzy podstawowe rodzaje:

- **many to one** (wiele do jednego), na przykład wiele zamówień jednego użytkownika
- **one to one** (jeden do jednego), na przykład użytkownik i jego profil
- **many to many** (wiele do wielu), na przykład studenci i kursy

MySQL nie ma osobnych poleceń dla tych rodzajów. Wszystkie budujemy za pomocą klucza obcego (ang.: foreign key), czyli
kolumny, która wskazuje wiersz w innej tabeli. O rodzaju relacji decyduje to, gdzie umieścimy klucz obcy i czy jego
wartości mogą się powtarzać.

Tabelę, na którą wskazuje klucz obcy, nazywamy tabelą nadrzędną (ang.: parent table), a tabelę, w której ten klucz się
znajduje, tabelą podrzędną (ang.: child table).

### Jaki problem rozwiązują?

Wyobraźmy sobie sklep, w którym tabela zamówień ma kolumnę `user_id`, ale bez klucza obcego. Dla bazy danych jest to
zwykła liczba. Możemy więc zapisać zamówienie użytkownika o numerze 99, choć nikt taki nie istnieje. Możemy też usunąć
użytkownika, a jego zamówienia zostaną w bazie bez właściciela.

Klucz obcy sprawia, że baza sama pilnuje takich powiązań i odrzuca zapytania, które by je zepsuły.

W przykładach z zamówieniami i profilami tabelą nadrzędną będzie tabela użytkowników:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

INSERT INTO users (name) VALUES ('Ania'), ('Bartek');
```

### Many to one

Użytkownik może złożyć wiele zamówień, ale każde zamówienie należy do jednego użytkownika. Klucz obcy umieszczamy po
stronie "wiele", czyli w tabeli zamówień:

```sql
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users (id)
);

INSERT INTO orders (user_id, total) VALUES (1, 120.00), (1, 35.50), (2, 80.00);
```

W tabeli mamy teraz takie zamówienia:

| id | user_id | total  |
|----|---------|--------|
| 1  | 1       | 120.00 |
| 2  | 1       | 35.50  |
| 3  | 2       | 80.00  |

Wartość 1 w kolumnie `user_id` powtarza się, bo Ania złożyła dwa zamówienia. Zamówienia nieistniejącego użytkownika
już nie dodamy, ponieważ to zapytanie zakończy się błędem:

```sql
INSERT INTO orders (user_id, total) VALUES (99, 50.00);
```

**One to many** (jeden do wielu) to ta sama relacja, tylko widziana z drugiej strony. Wiele zamówień należy do jednego
użytkownika, więc jeden użytkownik ma wiele zamówień. Tabele w obu przypadkach wyglądają tak samo.

### One to one

Użytkownik może mieć tylko jeden profil, a profil należy do jednego użytkownika. Ponownie używamy klucza obcego, ale
dodajemy do niego ograniczenie `UNIQUE`, które nie pozwala na powtórzenie wartości w kolumnie:

```sql
CREATE TABLE profiles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL UNIQUE,
    bio TEXT,
    FOREIGN KEY (user_id) REFERENCES users (id)
);

INSERT INTO profiles (user_id, bio) VALUES (1, 'Lubi seriale');
```

Ania ma już profil, więc próba dodania drugiego zakończy się błędem:

```sql
INSERT INTO profiles (user_id, bio) VALUES (1, 'Drugi profil');
```

Bez `UNIQUE` drugi profil zostałby zapisany i mielibyśmy zwykłą relację many to one.

Baza pilnuje, żeby profili nie było za dużo, ale nie wymaga, żeby profil istniał. Bartek nie ma go wcale i jest to
poprawne. Dokładniej mówiąc, użytkownik ma więc zero lub jeden profil.

### Many to many

Student może zapisać się na wiele kursów, a na jeden kurs może chodzić wielu studentów. Kolumna `course_id` w tabeli
studentów nie wystarczy, bo zmieści się w niej tylko jeden kurs. Kolumna `student_id` w tabeli kursów ma ten sam problem.

Można to porównać do listy zapisów na zajęcia. Nie dopisujemy kursów do legitymacji studenta ani studentów do
podręcznika. Prowadzimy osobną listę, na której każda linijka mówi: ten student chodzi na ten kurs.

W bazie danych taką listą jest tabela łącząca (ang.: junction table lub join table):

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);

CREATE TABLE student_course (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students (id),
    FOREIGN KEY (course_id) REFERENCES courses (id)
);

INSERT INTO students (name) VALUES ('Ania'), ('Bartek');
INSERT INTO courses (title) VALUES ('SQL'), ('PHP');
INSERT INTO student_course (student_id, course_id) VALUES (1, 1), (1, 2), (2, 1);
```

Tabela `student_course` zawiera teraz trzy zapisy:

| student_id | course_id | Znaczenie                    |
|------------|-----------|------------------------------|
| 1          | 1         | Ania chodzi na kurs SQL      |
| 1          | 2         | Ania chodzi na kurs PHP      |
| 2          | 1         | Bartek chodzi na kurs SQL    |

Klucz główny składa się tu z dwóch kolumn. Numer studenta i numer kursu mogą się powtarzać osobno, ale ta sama para może
wystąpić tylko raz. Dzięki temu nie zapiszemy Ani dwa razy na ten sam kurs.

Many to many to w praktyce dwie relacje many to one, które spotykają się w tabeli łączącej: wiele zapisów należy do
jednego studenta i wiele zapisów należy do jednego kursu.

Aby pobrać kursy Ani, łączymy tabele za pomocą [JOIN](../joins/joins.md):

```sql
SELECT courses.title
FROM courses
JOIN student_course ON student_course.course_id = courses.id
WHERE student_course.student_id = 1;
```

Wynikiem są dwa kursy: SQL i PHP.

### Relacje w Doctrine

W Symfony tabele zwykle opisujemy encjami (ang.: entities), czyli klasami PHP, których obiekty Doctrine zapisuje w bazie.
Zamiast kolumny `user_id` encja ma pole z całym obiektem `User`, a kluczem obcym zajmuje się Doctrine.

Rodzaj relacji wybieramy atrybutem: `ManyToOne`, `OneToMany`, `OneToOne` lub `ManyToMany`. Poniższe encje tworzą te same
tabele, które wcześniej napisaliśmy w SQL. Jedyną ważną różnicę opisujemy przy many to many.

#### Many to one i one to many

```php
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'orders')]
class Order
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\ManyToOne(inversedBy: 'orders')]
    #[ORM\JoinColumn(nullable: false)]
    private User $user;

    #[ORM\Column(type: 'decimal', precision: 10, scale: 2)]
    private string $total;

    public function __construct(User $user, string $total)
    {
        $this->user = $user;
        $this->total = $total;
    }
}

#[ORM\Entity]
#[ORM\Table(name: 'users')]
class User
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    private string $name;

    #[ORM\OneToMany(targetEntity: Order::class, mappedBy: 'user')]
    private Collection $orders;

    public function __construct(string $name)
    {
        $this->name = $name;
        $this->orders = new ArrayCollection();
    }

    public function getOrders(): Collection
    {
        return $this->orders;
    }
}
```

Relacja ma tu dwie strony:

- **Strona właścicielska** (ang.: owning side) to `Order`, bo w jej tabeli jest klucz obcy. Doctrine zapisuje relację na
  podstawie tej strony.
- **Strona odwrotna** (ang.: inverse side) to `User`. Pole `$orders` nie tworzy żadnej kolumny, służy tylko do wygodnego
  pobierania zamówień użytkownika.

Strony łączymy ze sobą nazwami pól. `mappedBy: 'user'` wskazuje pole w `Order`, a `inversedBy: 'orders'` pole w `User`.

Strona odwrotna nie jest obowiązkowa. Jeśli nie potrzebujemy metody `getOrders()`, usuwamy pole `$orders` razem z
`inversedBy`, a tabele się nie zmienią.

#### One to one

```php
#[ORM\Entity]
#[ORM\Table(name: 'profiles')]
class Profile
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\OneToOne]
    #[ORM\JoinColumn(nullable: false)]
    private User $user;

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $bio;

    public function __construct(User $user, ?string $bio)
    {
        $this->user = $user;
        $this->bio = $bio;
    }
}
```

O `UNIQUE` nie musimy pamiętać, bo przy `OneToOne` Doctrine sam doda je do kolumny `user_id`.

#### Many to many

```php
#[ORM\Entity]
#[ORM\Table(name: 'students')]
class Student
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    private string $name;

    #[ORM\ManyToMany(targetEntity: Course::class)]
    #[ORM\JoinTable(name: 'student_course')]
    private Collection $courses;

    public function __construct(string $name)
    {
        $this->name = $name;
        $this->courses = new ArrayCollection();
    }

    public function addCourse(Course $course): void
    {
        if (!$this->courses->contains($course)) {
            $this->courses->add($course);
        }
    }
}

#[ORM\Entity]
#[ORM\Table(name: 'courses')]
class Course
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    private string $title;

    public function __construct(string $title)
    {
        $this->title = $title;
    }
}
```

Dla tabeli `student_course` nie piszemy encji. Doctrine sam ją utworzy, a potem będzie dodawać i usuwać w niej wiersze:

```php
$student = new Student('Ania');
$course = new Course('SQL');
$student->addCourse($course);

$entityManager->persist($student);
$entityManager->persist($course);
$entityManager->flush();
```

Jest jednak różnica względem naszego SQL. W tabeli łączącej Doctrine domyślnie dodaje do obu kluczy obcych
`ON DELETE CASCADE`. Usunięcie studenta usunie więc także jego zapisy na kursy, ale same kursy zostaną.

Jeśli o zapisie chcemy przechowywać coś więcej, na przykład datę, `ManyToMany` nie wystarczy. Tworzymy wtedy osobną encję,
na przykład `Enrollment`, z dwiema relacjami `ManyToOne`: do studenta i do kursu. Podobny przykład jest w poradniku o
[postaciach normalnych](../normal_forms/normal_forms.md).

### O czym trzeba pamiętać?

**1. Typy kolumn muszą do siebie pasować**

Jeśli `users.id` ma typ `INT`, to `user_id` również musi mieć typ `INT`. Przy typie `BIGINT` MySQL nie utworzy tabeli.
Tak samo jest z `UNSIGNED`, musi być przy obu kolumnach albo przy żadnej.

**2. Nie usuniemy wiersza, na który coś wskazuje**

Domyślnie MySQL odrzuci usunięcie Ani, dopóki w bazie są jej zamówienia lub profil. Możemy to zmienić, dopisując do klucza
obcego `ON DELETE CASCADE`. Wtedy usunięcie użytkownika usunie również powiązane z nim wiersze. Trzeba z tym uważać, bo
razem z kontem moglibyśmy stracić na przykład historię zamówień.

**3. Klucz obcy zapisujmy w osobnej linii**

Istnieje też krótszy zapis, bezpośrednio przy kolumnie: `user_id INT NOT NULL REFERENCES users (id)`. MySQL 8.4 przyjmie go
bez błędu, ale zignoruje i nie utworzy klucza obcego. Działa on dopiero od MySQL 9.0. Zapis `FOREIGN KEY (...) REFERENCES`
działa w obu wersjach.

**4. Przy one to one kolumna powinna mieć NOT NULL**

`UNIQUE` pozwala na wiele wartości `NULL`. Bez `NOT NULL` moglibyśmy więc zapisać wiele profili, które nie należą do
żadnego użytkownika.

**5. W Doctrine zmiana samej strony odwrotnej nie zostanie zapisana**

Jeśli dodamy zamówienie tylko do kolekcji `$orders` w `User`, relacja nie zapisze się w bazie. Trzeba ustawić pole `$user` w
`Order`, czyli po stronie właścicielskiej. W naszym przykładzie wymusza to konstruktor.

**6. W Doctrine klucz obcy domyślnie może być pusty**

Bez `JoinColumn(nullable: false)` kolumna `user_id` przyjmie wartość `NULL`, więc zapisalibyśmy zamówienie bez użytkownika.

**7. Pobieranie relacji w pętli może wykonać bardzo dużo zapytań**

Doctrine domyślnie pobiera zamówienia użytkownika dopiero wtedy, gdy ich użyjemy. Dla listy stu użytkowników może to
oznaczać sto dodatkowych zapytań. Opisujemy to w poradniku o [problemie N+1](../n_plus_one/n_plus_one.md).

### Którą relację wybrać?

Najłatwiej zadać pytanie w obie strony, na przykład: "Czy użytkownik może mieć wiele zamówień?" oraz "Czy zamówienie może
mieć wielu użytkowników?".

| Relacja      | Czy A może mieć wiele B?          | Czy B może mieć wiele A?               | Jak ją zbudować?                       |
|--------------|-----------------------------------|----------------------------------------|----------------------------------------|
| Many to one  | Tak, użytkownik ma wiele zamówień | Nie, zamówienie ma jednego użytkownika | Klucz obcy po stronie "wiele"          |
| One to one   | Nie, użytkownik ma jeden profil   | Nie, profil ma jednego użytkownika     | Klucz obcy z `UNIQUE`                  |
| Many to many | Tak, student ma wiele kursów      | Tak, kurs ma wielu studentów           | Tabela łącząca z dwoma kluczami obcymi |

Przy one to one warto się jeszcze zastanowić, czy druga tabela jest w ogóle potrzebna. Często wystarczy dodać kolumnę,
na przykład `bio`, do tabeli użytkowników. Osobna tabela przydaje się między innymi wtedy, gdy dodatkowe dane ma tylko
część użytkowników.

O tym, jak dzielić dane na tabele, piszemy więcej w poradniku o [postaciach normalnych](../normal_forms/normal_forms.md).

### Źródła

- [MySQL 8.4: FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)
- [MySQL 8.4: Using Foreign Keys](https://dev.mysql.com/doc/refman/8.4/en/example-foreign-keys.html)
- [MySQL 8.4: CREATE TABLE Statement](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)
- [MySQL 8.4: FOREIGN KEY Constraint Differences](https://dev.mysql.com/doc/refman/8.4/en/ansi-diff-foreign-keys.html)
- [MySQL 9.0.0: Release Notes](https://dev.mysql.com/doc/relnotes/mysql/9.0/en/news-9-0-0.html)
- [Doctrine ORM: Association Mapping](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/association-mapping.html)
- [Doctrine ORM: Association Updates: Owning Side and Inverse Side](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/unitofwork-associations.html)
- [Symfony: How to Work with Doctrine Associations / Relations](https://symfony.com/doc/current/doctrine/associations.html)
- [Metabase: Database table relationships](https://www.metabase.com/learn/grow-your-data-skills/data-fundamentals/table-relationships)
