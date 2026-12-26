### Czym jest wskaźnik?

Wskaźnik (ang.: pointer) to zmienna, której wartością jest adres innego miejsca w pamięci. Zwykła zmienna typu `int`
przechowuje liczbę, na przykład 10. Wskaźnik przechowuje informację o tym, gdzie ta liczba leży.

Można to porównać do karteczki z adresem domu. Karteczka nie jest domem, ale dzięki niej możemy do niego trafić i na
przykład przemalować drzwi. Jeśli przepiszemy adres na drugą karteczkę, dom nadal będzie jeden, a drzwi przemalowane przez
jedną osobę zobaczy też druga.

### Jaki problem rozwiązują wskaźniki?

Wyobraźmy sobie grę, w której chcemy dodać graczowi 5 punktów. Piszemy do tego funkcję:

```c
#include <stdio.h>

void add_points(int points)
{
    points = points + 5;
}

int main(void)
{
    int points = 10;

    add_points(points);
    printf("%d\n", points); // 10

    return 0;
}
```

Gracz nadal ma 10 punktów. W języku C argumenty są zawsze przekazywane przez wartość (ang.: pass by value), czyli funkcja
dostaje kopię. Zmienna `points` w funkcji `add_points` to inna zmienna niż `points` w funkcji `main`, mimo że nazywają się
tak samo. Zwiększyliśmy kopię, która zniknęła po zakończeniu funkcji.

Żeby funkcja mogła zmienić oryginał, musi wiedzieć, gdzie on leży. Do tego potrzebujemy wskaźnika.

### Jak używać wskaźników?

Wystarczą nam dwa operatory:

- `&` pobiera adres zmiennej
- `*` pozwala dostać się do wartości, która leży pod danym adresem. Nazywa się to dereferencją (ang.: dereference)

```c
#include <stdio.h>

int main(void)
{
    int points = 10;
    int *p = &points; // p przechowuje adres zmiennej points

    printf("%d\n", *p); // 10, odczytujemy wartość spod adresu

    *p = 15; // zapisujemy nową wartość pod tym adresem
    printf("%d\n", points); // 15

    return 0;
}
```

Zmieniliśmy zmienną `points`, choć po jej utworzeniu nic do niej bezpośrednio nie przypisaliśmy. W pamięci mogłoby to
wyglądać tak (adresy są wymyślone i skrócone):

| Zmienna  | Adres zmiennej | Wartość po `int *p = &points` | Wartość po `*p = 15` |
|----------|----------------|-------------------------------|----------------------|
| `points` | 1000           | 10                            | 15                   |
| `p`      | 2000           | 1000                          | 1000                 |

Wartość `p` się nie zmieniła, bo wskaźnik cały czas wskazuje na to samo miejsce. Zmieniło się to, co w tym miejscu leży.

Gwiazdka ma tutaj dwa znaczenia, co na początku bywa mylące:

- w deklaracji `int *p` mówi, że `p` jest wskaźnikiem na `int`
- w wyrażeniu `*p = 15` jest operatorem dereferencji

Jeśli chcemy zobaczyć prawdziwy adres, możemy go wypisać: `printf("%p\n", (void *)p);`. Przy kolejnych uruchomieniach
programu może on być inny.

### Rozwiązanie problemu z punktami

Teraz możemy poprawić funkcję z początku. Zamiast liczby przyjmuje ona wskaźnik na liczbę:

```c
#include <stdio.h>

void add_points(int *points)
{
    *points = *points + 5;
}

int main(void)
{
    int points = 10;

    add_points(&points); // przekazujemy adres
    printf("%d\n", points); // 15

    return 0;
}
```

Argument nadal jest przekazywany przez wartość, tylko że teraz kopiowany jest adres. Kopia adresu prowadzi do tego samego
miejsca, dlatego funkcja może zmienić oryginał. Z tego samego powodu do `scanf("%d", &points)` przekazujemy adres, funkcja
musi wiedzieć, gdzie zapisać wczytaną liczbę.

### Wskaźniki i tablice

W większości wyrażeń nazwa tablicy jest automatycznie zamieniana na wskaźnik na jej pierwszy element. Do wskaźnika możemy
dodać liczbę, żeby przejść do kolejnych elementów:

```c
#include <stdio.h>

int main(void)
{
    int numbers[3] = {10, 20, 30};
    int *p = numbers; // to samo co &numbers[0]

    printf("%d\n", *p);       // 10
    printf("%d\n", *(p + 1)); // 20
    printf("%d\n", p[2]);     // 30, to samo co *(p + 2)

    return 0;
}
```

`p + 1` oznacza "następny element", a nie "następny bajt". Kompilator wie, że `p` wskazuje na `int`, więc sam przesunie
adres o rozmiar jednego `int`. Dlatego wskaźnik musi mieć typ.

Tablica nie jest jednak wskaźnikiem. Różnicę widać na przykład po `sizeof`: dla tablicy zwróci rozmiar wszystkich jej
elementów, a dla wskaźnika rozmiar samego wskaźnika.

Ma to ważną konsekwencję. Gdy przekazujemy tablicę do funkcji, funkcja dostaje tylko wskaźnik na pierwszy element i nie wie,
ile elementów ma tablica. Liczbę elementów musimy przekazać osobno:

```c
#include <stdio.h>

int sum(const int *numbers, size_t count)
{
    int result = 0;

    for (size_t i = 0; i < count; i++) {
        result += numbers[i];
    }

    return result;
}

int main(void)
{
    int numbers[3] = {10, 20, 30};

    printf("%d\n", sum(numbers, 3)); // 60

    return 0;
}
```

Słowo `const` w `const int *numbers` oznacza, że przez ten wskaźnik nie możemy zmieniać liczb, tylko je odczytywać. Próba
zapisu, na przykład `numbers[0] = 1`, skończy się błędem kompilacji.

### Wskaźniki i struktury

Do struktury też możemy mieć wskaźnik. Do jej pól dostajemy się wtedy operatorem `->`:

```c
#include <stdio.h>

struct player {
    int points;
    int lives;
};

void lose_life(struct player *player)
{
    player->lives = player->lives - 1; // to samo co (*player).lives = (*player).lives - 1
}

int main(void)
{
    struct player player = {10, 3};

    lose_life(&player);
    printf("%d\n", player.lives); // 2

    return 0;
}
```

Przekazanie wskaźnika ma tu jeszcze jedną zaletę: kopiujemy tylko adres, a nie całą strukturę, co ma znaczenie, gdy
struktura jest duża.

### Wskaźniki i dynamiczna pamięć

Zwykła zmienna lokalna istnieje tylko do końca bloku, w którym ją utworzyliśmy. Czasem potrzebujemy pamięci, która przetrwa
dłużej albo której rozmiar poznamy dopiero w trakcie działania programu. Prosimy o nią funkcją `malloc`, która zwraca
wskaźnik na przydzielone miejsce:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t count = 3;
    int *numbers = malloc(count * sizeof *numbers); // miejsce na 3 liczby

    if (numbers == NULL) {
        return 1; // nie udało się przydzielić pamięci
    }

    for (size_t i = 0; i < count; i++) {
        numbers[i] = 0; // malloc nie zeruje pamięci, robimy to sami
    }

    numbers[0] = 10;
    printf("%d\n", numbers[0]); // 10

    free(numbers); // oddajemy pamięć

    return 0;
}
```

`NULL` to specjalna wartość oznaczająca, że wskaźnik na nic nie wskazuje. `malloc` zwraca ją, gdy nie uda się przydzielić
pamięci, dlatego zawsze sprawdzamy wynik.

Pamięć z `malloc` nie zwolni się sama po wyjściu z funkcji, musimy oddać ją przez `free`. Jeśli o tym zapomnimy i zgubimy
wskaźnik, pamięć pozostanie zajęta do końca działania programu, choć nikt już z niej nie skorzysta. Nazywa się to wyciekiem
pamięci (ang.: memory leak).

### O czym trzeba pamiętać?

Większość poniższych błędów to niezdefiniowane zachowanie (ang.: undefined behavior). Oznacza to, że standard języka C nie
określa, co się wtedy stanie. Program może się zakończyć błędem, zwrócić dziwny wynik albo pozornie działać poprawnie.

**1. Wskaźnik trzeba ustawić przed użyciem**

```c
int *p;
*p = 10; // błąd, nie wiemy, na co wskazuje p
```

Sama deklaracja lokalnego wskaźnika nie tworzy miejsca na liczbę i nie ustawia sensownego adresu. Jeśli nie mamy jeszcze
adresu, przypiszmy `NULL`.

**2. Nie wolno robić dereferencji NULL**

Jeśli wskaźnik może być równy `NULL`, sprawdzamy to przed użyciem:

```c
if (p != NULL) {
    printf("%d\n", *p);
}
```

Taki warunek chroni tylko przed `NULL`. Nie wykryje wskaźnika, który ma nieprawidłowy adres.

**3. Nie zwracamy adresu zmiennej lokalnej**

```c
int *create_points(void)
{
    int points = 10;

    return &points; // błąd, points przestaje istnieć po wyjściu z funkcji
}
```

To tak, jakbyśmy dali komuś adres domu, który za chwilę zostanie zburzony. Taki wskaźnik nazywa się wiszącym (ang.: dangling
pointer). Zamiast tego możemy zwrócić samą wartość albo użyć `malloc`.

**4. Po free nie używamy już tej pamięci**

`free` zwalnia pamięć, ale nie zmienia naszej zmiennej na `NULL`. Odczyt lub zapis przez taki wskaźnik jest błędem, tak samo
jak ponowne wywołanie na nim `free`. Dobrym zwyczajem jest ustawienie go na `NULL`, bo `free(NULL)` nic nie robi:

```c
free(numbers);
numbers = NULL;
```

Jeśli ten sam adres mamy zapisany też w innych wskaźnikach, one nadal będą wiszące.

**5. Nie wychodzimy poza tablicę**

Tablica z 3 elementami ma indeksy 0, 1 i 2. C nie sprawdza za nas, czy `numbers[3]` istnieje. Możemy wyliczyć adres tuż za
ostatnim elementem, na przykład żeby porównywać z nim wskaźnik w pętli, ale nie wolno niczego spod niego odczytać ani tam
zapisać.

**6. Gwiazdka dotyczy jednej zmiennej**

```c
int *a, b; // a jest wskaźnikiem, b jest zwykłą liczbą
```

Żeby uniknąć pomyłki, najlepiej deklarować każdą zmienną w osobnej linii.

### Jak znaleźć błędy we wskaźnikach?

Warto włączyć ostrzeżenia kompilatora i AddressSanitizer, narzędzie, które podczas działania programu wykrywa między innymi
wyjście poza tablicę i użycie zwolnionej pamięci. W GCC wygląda to tak:

```bash
gcc -Wall -Wextra -g -fsanitize=address main.c -o main
./main
```

AddressSanitizer spowalnia program, więc używamy go podczas pisania i testowania. Wykryje błąd tylko w tym kodzie, który
faktycznie się wykonał.

### Kiedy używać wskaźników, a kiedy nie?

| Sytuacja                                                | Czy używać wskaźnika?                      |
|---------------------------------------------------------|--------------------------------------------|
| Funkcja ma zmienić zmienną, która do niej nie należy    | Tak                                        |
| Przekazujemy do funkcji tablicę                         | Tak, funkcja i tak dostanie wskaźnik       |
| Przekazujemy dużą strukturę                             | Tak, a jeśli jej nie zmieniamy, to `const` |
| Rozmiar danych znamy dopiero podczas działania          | Zwykle tak, razem z `malloc` i `free`      |
| Funkcja tylko odczytuje małą wartość, na przykład `int` | Nie, wystarczy przekazać wartość           |
| Funkcja oblicza jeden prosty wynik                      | Nie, wystarczy `return`                    |

### Źródła

- [cppreference: Pointer declaration](https://en.cppreference.com/w/c/language/pointer)
- [cppreference: Member access operators](https://en.cppreference.com/w/c/language/operator_member_access)
- [cppreference: Arithmetic operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
- [cppreference: Array declaration](https://en.cppreference.com/w/c/language/array)
- [cppreference: Lifetime](https://en.cppreference.com/w/c/language/lifetime)
- [cppreference: NULL](https://en.cppreference.com/w/c/types/NULL)
- [cppreference: printf](https://en.cppreference.com/w/c/io/fprintf)
- [cppreference: malloc](https://en.cppreference.com/w/c/memory/malloc)
- [cppreference: free](https://en.cppreference.com/w/c/memory/free)
- [comp.lang.c FAQ: Does C even have "pass by reference"?](https://c-faq.com/ptrs/passbyref.html)
- [comp.lang.c FAQ: Equivalence of pointers and arrays](https://c-faq.com/aryptr/aryptrequiv.html)
- [GCC: Program Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
