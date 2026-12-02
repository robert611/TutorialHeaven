## DRY (Don't repeat yourself)

Ta zasada skupia się na unikaniu duplikowania kodu. Co niesie za sobą sporo korzyści:
- Nie powtarzanie kodu powoduje tworzenia re-używalnych komponentów, funkcji, modułów
- Zmniejsza to ryzyko błędów, gdy tę samą zmianę trzeba wykonać tylko w jednym miejscu, zamiast wielu

W praktyce zasada ta oznacza, że każda część informacji powinna mieć jedno, niepowtarzalne i autorytatywne źródło
w systemie.

Kluczową ideą tej zasady jest eliminacja powtarzających się fragmentów kodu poprzez wprowadzanie funkcji, klas lub
modułów, które mogą być wielokrotnie używane. Poprzez zmniejszenie redundancji, kod staje się bardziej zrozumiały,
a konieczność wprowadzania zmian jest zlokalizowana tylko w jednym miejscu. Wpływa to korzystnie na wydajność programowania,
ponieważ redukuje szanse na błędy i zwiększa prędkość implementacji nowych funkcji. Ogólnie rzecz biorąc,
zasada DRY przyczynia się do tworzenia skutecznego, łatwego w utrzymaniu i zrozumiałego kodu.

Warto jednak pamiętać, że nie kod każdy, który ma wspólne fragmenty to powtórzenie. Jeśli dwie funkcje
są identyczne, ale mają różne powody do zmian, żyją w różnych use case-ach, to nie warto z tego robić jednej funkcji,
ponieważ przyjdzie dzień, w którym zmiana w funkcji nie będzie pasowała do wszystkich fragmentów kodu, które ją wywołują.

## Czy zasada DRY dotyczy tylko kodu źródłowego?
Nie. DRY można stosować również w dokumentacji, bazach danych, konfiguracjach i procesach — wszędzie tam,
gdzie występuje powtarzalność, którą da się zminimalizować.
