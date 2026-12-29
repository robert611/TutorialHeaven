### Czym jest Sass?

Sass to język, w którym piszemy style, a który następnie zamieniamy na zwykły CSS. Daje nam rzeczy, których w samym CSS
nie ma albo przez długi czas nie było, na przykład zmienne, zagnieżdżanie i fragmenty stylów wielokrotnego użytku.

Przeglądarka nie rozumie plików Sass. Dlatego potrzebujemy narzędzia, które przetworzy je na CSS. Taką zamianę nazywamy
kompilacją (ang.: compilation), a samo narzędzie preprocesorem (ang.: preprocessor), bo wykonuje swoją pracę, zanim
style trafią do przeglądarki.

Można to porównać do notatek z wykładu. Dla siebie piszemy skrótami, bo tak jest szybciej, ale zanim oddamy je komuś
innemu, przepisujemy je na czysto pełnymi zdaniami. Plik Sass to nasze notatki, a CSS to wersja na czysto.

Nazwa Sass oznacza zarówno język, jak i narzędzie, które go kompiluje. Aktualną wersją tego narzędzia jest Dart Sass.
Starsze, LibSass i Ruby Sass, nie są już rozwijane.

### Jaki problem rozwiązuje Sass?

Wyobraźmy sobie sklep internetowy, w którym przyciski i linki mają ten sam niebieski kolor:

```css
.button {
  background: #0b5ed7;
}

.link {
  color: #0b5ed7;
}
```

Po roku ten kolor występuje już w pięćdziesięciu miejscach, a właściciel sklepu prosi o zmianę na zielony. Musimy
znaleźć każde z tych miejsc i żadnego nie pominąć. Podobnie jest z całymi grupami właściwości, które kopiujemy
z przycisku do przycisku.

### Rozwiązanie

W Sass zapisujemy kolor raz, w zmiennej (ang.: variable), której nazwa zaczyna się od znaku `$`:

```scss
$primary-color: #0b5ed7;

.button {
  background: $primary-color;
}

.link {
  color: $primary-color;
}
```

Po kompilacji otrzymamy dokładnie taki CSS, jak na początku. Teraz do zmiany koloru wystarczy poprawić jedną linijkę
i ponownie skompilować plik.

### Dwie składnie: SCSS i Sass

Sass można zapisać na dwa sposoby. Oba mają te same możliwości, a różnią się wyglądem:

|                       | SCSS                         | Składnia z wcięciami (ang.: indented syntax) |
|-----------------------|------------------------------|----------------------------------------------|
| Rozszerzenie pliku    | `.scss`                      | `.sass`                                      |
| Oddzielanie bloków    | Klamry `{ }`                 | Wcięcia                                      |
| Koniec właściwości    | Średnik                      | Nowa linia                                   |
| Popularność           | Używana najczęściej          | Spotykana rzadziej                           |

SCSS wygląda jak CSS i prawie każdy poprawny kod CSS jest też poprawnym kodem SCSS. Dzięki temu możemy zmienić
rozszerzenie istniejącego pliku na `.scss` i stopniowo dodawać do niego nowe elementy. W tym poradniku używamy SCSS.

### Jak uruchomić Sass?

Jeśli mamy Node.js, możemy zainstalować Sass przez npm:

```bash
npm install -g sass
```

Następnie podajemy plik źródłowy i plik, do którego ma trafić wynik:

```bash
sass app.scss app.css
```

Podczas pracy wygodniej jest dodać opcję `--watch`. Sass będzie wtedy obserwował pliki i kompilował je po każdym zapisie:

```bash
sass --watch app.scss app.css
```

Do strony HTML podłączamy zawsze plik wynikowy, czyli `app.css`.

### Najważniejsze możliwości

**1. Zagnieżdżanie (ang.: nesting)**

Selektory możemy umieszczać jeden w drugim, dzięki czemu style jednego elementu strony trzymamy razem:

```scss
.card {
  padding: 16px;

  a {
    color: #0b5ed7;
  }

  &:hover {
    background: #f5f5f5;
  }

  &__title {
    font-size: 20px;
  }
}
```

Znak `&` oznacza selektor nadrzędny, tutaj `.card`. Wynik wygląda tak:

```css
.card {
  padding: 16px;
}
.card a {
  color: #0b5ed7;
}
.card:hover {
  background: #f5f5f5;
}
.card__title {
  font-size: 20px;
}
```

**2. Mixiny (ang.: mixins)**

Mixin to nazwana grupa stylów, którą możemy wstawić w wielu miejscach. Może przyjmować argumenty, podobnie jak funkcja
w PHP. Tworzymy go przez `@mixin`, a wstawiamy przez `@include`:

```scss
@mixin button($background, $color: white) {
  padding: 8px 16px;
  border-radius: 4px;
  background: $background;
  color: $color;
}

.button-save {
  @include button(#0b5ed7);
}

.button-warning {
  @include button(#ffc107, black);
}
```

Wynik:

```css
.button-save {
  padding: 8px 16px;
  border-radius: 4px;
  background: #0b5ed7;
  color: white;
}

.button-warning {
  padding: 8px 16px;
  border-radius: 4px;
  background: #ffc107;
  color: black;
}
```

**3. Podział na pliki**

Style możemy podzielić na mniejsze pliki i połączyć je przez `@use`. Plik, który ma być tylko częścią innego, nazywamy
z podkreśleniem na początku, na przykład `_variables.scss`. To tak zwany partial. Gdy kompilujemy cały folder, Sass nie
utworzy z niego osobnego pliku CSS.

```scss
// _variables.scss
$primary-color: #0b5ed7;
```

```scss
// app.scss
@use 'variables';

.link {
  color: variables.$primary-color;
}
```

W `@use` pomijamy podkreślenie i rozszerzenie. Przed nazwą zmiennej piszemy nazwę pliku, z którego pochodzi, więc od razu
widać, gdzie jej szukać.

**4. Pętle**

Gdy potrzebujemy kilku podobnych klas, możemy je wygenerować:

```scss
$sizes: (small: 8px, medium: 16px, large: 32px);

@each $name, $size in $sizes {
  .margin-#{$name} {
    margin: $size;
  }
}
```

Powstaną klasy `.margin-small`, `.margin-medium` i `.margin-large`. Zapis `#{...}` to interpolacja (ang.: interpolation),
czyli wstawienie wartości zmiennej w miejsce, w którym Sass normalnie by jej nie szukał, tutaj w nazwę klasy.

### Sass w Symfony

Jeśli używamy komponentu AssetMapper, możemy zainstalować gotową paczkę. Node.js nie jest wtedy potrzebny:

```bash
composer require symfonycasts/sass-bundle
```

Style piszemy w pliku `assets/styles/app.scss`, a w szablonie wskazujemy bezpośrednio na niego:

```twig
{# templates/base.html.twig #}
{% block stylesheets %}
    <link rel="stylesheet" href="{{ asset('styles/app.scss') }}">
{% endblock %}
```

Mimo że podajemy plik `.scss`, przeglądarka dostanie skompilowany CSS. Musimy go tylko wcześniej zbudować:

```bash
php bin/console sass:build --watch
```

Jeśli w systemie nie ma Sass, paczka pobierze go przy pierwszym uruchomieniu. Na serwerze produkcyjnym kompilujemy style
przed zbudowaniem pozostałych plików:

```bash
php bin/console sass:build
php bin/console asset-map:compile
```

### O czym trzeba pamiętać?

**1. Zmienna Sass to nie to samo co zmienna CSS**

CSS ma własne zmienne, na przykład `--primary-color`, które odczytujemy przez `var(--primary-color)`. Różnią się od
zmiennych Sass momentem działania:

|                                          | Zmienna Sass `$color`       | Zmienna CSS `--color`   |
|------------------------------------------|-----------------------------|-------------------------|
| Czy trafia do wynikowego CSS?            | Nie, zostaje sama wartość   | Tak                     |
| Czy można ją zmienić w przeglądarce?     | Nie                         | Tak                     |
| Czy może zależeć od elementu na stronie? | Nie                         | Tak                     |

Jeśli użytkownik ma przełączać motyw jasny i ciemny bez przeładowania stylów, potrzebujemy zmiennych CSS.

Gdy chcemy przypisać wartość zmiennej Sass do zmiennej CSS, musimy użyć interpolacji:

```scss
$primary-color: #0b5ed7;

:root {
  --primary-color: #{$primary-color};
}
```

Bez `#{...}` w wynikowym pliku znalazłby się dosłowny tekst `$primary-color`.

**2. Nie zagnieżdżajmy zbyt głęboko**

Pięć poziomów zagnieżdżenia da selektor w rodzaju `.page .content .card .title a`. Taki styl działa tylko przy dokładnie
takim układzie HTML i trudno go później nadpisać.

**3. Używajmy `@use` zamiast `@import`**

W starszych poradnikach pliki łączy się przez `@import`. Od Dart Sass 1.80.0 ten sposób jest oznaczony jako przestarzały
(ang.: deprecated), a w wersji 3.0.0 ma zostać usunięty.

**4. Znak `/` nie służy do dzielenia**

Od Dart Sass 2.0.0 zapis `600px / 3` nie zostanie obliczony, bo w CSS ukośnik jest separatorem. Do dzielenia używamy
funkcji `math.div`:

```scss
@use 'sass:math';

.column {
  width: math.div(600px, 3); // 200px
}
```

**5. Nie edytujmy wynikowego pliku CSS**

Przy następnej kompilacji zostanie nadpisany i nasze zmiany znikną. Poprawki wprowadzamy zawsze w pliku `.scss`.

### Kiedy używać Sass, a kiedy nie?

Dziś sam CSS ma już zmienne, a także zagnieżdżanie, które działa we wszystkich najważniejszych przeglądarkach. Nie jest
ono jednak identyczne, na przykład zapis `&__title` z naszej karty w zwykłym CSS nie utworzy klasy `.card__title`.

Sass warto wybrać, gdy:

- style są duże i chcemy korzystać z mixinów lub pętli
- projekt już go używa
- używamy biblioteki, której style są napisane w Sass i chcemy je dostosować, na przykład Bootstrapa

Zwykły CSS wystarczy, gdy:

- strona jest mała, a potrzebujemy tylko zmiennych i prostego zagnieżdżania
- nie chcemy dodawać do projektu kroku kompilacji

### Źródła

- [Sass: Sass Basics](https://sass-lang.com/guide/)
- [Sass: Syntax](https://sass-lang.com/documentation/syntax/)
- [Sass: Install Sass](https://sass-lang.com/install/)
- [Sass: Variables](https://sass-lang.com/documentation/variables/)
- [Sass: Parent Selector](https://sass-lang.com/documentation/style-rules/parent-selector/)
- [Sass: Breaking Change: @import and global built-in functions](https://sass-lang.com/documentation/breaking-changes/import/)
- [Sass: Breaking Change: Slash as Division](https://sass-lang.com/documentation/breaking-changes/slash-div/)
- [Sass: Breaking Change: CSS Variable Syntax](https://sass-lang.com/documentation/breaking-changes/css-vars/)
- [Sass: LibSass Has Reached End-Of-Life](https://sass-lang.com/blog/libsass-is-end-of-life/)
- [SymfonyCasts: Sass For Symfony](https://symfony.com/bundles/SassBundle/current/index.html)
- [MDN: Using CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using)
- [MDN: Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [Web Features Explorer: Nesting](https://web-platform-dx.github.io/web-features-explorer/features/nesting/)
