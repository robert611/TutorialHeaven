# TutorialHeaven

Zbiór poradników programistycznych po polsku, pisanych w Markdown. Najważniejsze są dwie rzeczy: informacje muszą być
potwierdzone, a tekst łatwy do zrozumienia dla kogoś nowego w temacie.

Wzorem stylu i budowy jest `MySQL/optimistic_locking/optimistic_locking.md`. Przeczytaj go, zanim zaczniesz pisać nowy
poradnik.

## Sprawdzanie informacji

- Każdą informację potwierdź w aktualnych źródłach w internecie, nie pisz z pamięci. Zaczynaj od oficjalnej dokumentacji
  (MySQL, PHP, Symfony, Doctrine), w wersji, której dotyczy poradnik.
- Przykłady kodu i SQL uruchom, jeśli to możliwe, w tymczasowym środowisku poza repozytorium.
- Na końcu poradnika dodaj sekcję "Źródła" z linkami do użytych stron.
- Jeśli czegoś nie udało się potwierdzić lub uruchomić, napisz o tym w odpowiedzi, a do poradnika tego nie dodawaj.
- Jeśli zauważysz błąd w starszej części poradnika, zgłoś go, ale nie poprawiaj bez pytania.

## Styl

- Pisz prostym językiem i krótkimi akapitami, w formie "my" ("Wyobraźmy sobie", "dodajemy kolumnę").
- Najpierw pokaż problem na konkretnym przykładzie, dopiero potem rozwiązanie.
- Jeśli jest na to miejsce, dodaj porównanie do prostej sytuacji z życia codziennego, na przykład przymierzalni w sklepie
  albo listy zakupów na lodówce. Nie dodawaj go na siłę.
- Przy pierwszym użyciu pojęcia wyjaśnij je i podaj angielską nazwę, na przykład: zakleszczenie (ang.: deadlock).
- Odróżniaj pojęcie od narzędzia. Na przykład pessimistic locking to strategia, a `FOR UPDATE` to polecenie, którym ją
  wprowadzamy.
- Wybieraj precyzyjne słowa. Uproszczenie nie może wprowadzać w błąd.
- Przykłady mają być jak najprostsze. Tam, gdzie to pasuje do tematu, pokaż też użycie w PHP lub Symfony.
- Gdy ważna jest kolejność zdarzeń lub porównanie dwóch rozwiązań, użyj tabeli.

## Budowa poradnika

Zwykle sprawdza się taka kolejność, ale pomijaj części, które nie pasują do tematu:

1. Czym jest dana rzecz
2. Jaki problem rozwiązuje
3. Rozwiązanie z przykładem
4. Użycie w Symfony lub PHP
5. O czym trzeba pamiętać, czyli typowe pułapki
6. Kiedy tego używać, a kiedy nie
7. Źródła

## Pliki

- Jeden temat to jeden plik. W `MySQL` i `DesignPatterns` każdy temat ma własny folder, na przykład
  `MySQL/having/having.md`. W pozostałych folderach pliki leżą bezpośrednio w środku.
- Powiązane poradniki linkuj względnie, na przykład `../pessimistic_locking/pessimistic_locking.md`.
- Gdy wydzielasz temat do osobnego pliku, usuń go ze starego i nie zostawiaj tam pustego nagłówka z odnośnikiem.
- Łam wiersze przy około 120 znakach. Linki i tabele mogą być dłuższe.
- Bloki kodu oznaczaj językiem, na przykład `sql` lub `php`.
- Zachowuj znaki końca linii edytowanego pliku. Stosuj LF.

## Praca z repozytorium

- Zmieniaj tylko to, o co prosi użytkownik.
- Nie twórz commitów bez wyraźnej prośby.
