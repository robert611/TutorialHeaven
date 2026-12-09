## The Bundle System in Symfony 8.1

W Symfony 8 `Bundle` to samodzielny pakiet rozszerzający funkcjonalność frameworka. Można go porównać do modułu lub komponentu bądź pluginu, który dostarcza określone funkcje i może integrować się z pozostałymi elementami Symfony.

W `Bundle` zamykamy jakąś funkcjonalność, którą następnie można opublikować i pozwolić na jej re-używanie w aplikacjach Symfony.

Warto jednak rozróżnić trzy pojęcia:
- Composer package – Pakiet instalowany przez Composer.
- Symfony Component – Niezależna biblioteka PHP dostarczająca określoną funkcjonalność, np. symfony/validator.
- Symfony Bundle – 	Pakiet integrujący określoną funkcjonalność z Symfony.

## Component a bundle, który go integruje

A aplikacji Symfony możemy zainstalować przez `composer` komponent `twig/twig` a także bundle o nazwie `symfony/twig-bundle`. Jaka jest różnica pomiędzy jednym i drugim?

`twig/twig` to właściwy silnik szablonów Twig, `symfony/twig` to integracja tego silnika z Symfony.

Dzięki `TwigBundle` korzystanie z Twiga w Symfony jest znacznie prostsze. `TwigBundle` automatycznie integruje szablony Twig z innymi komponentami jak routing bądź formularze, dodając do Twiga specyficzne funkcje jak `form_start(form)`, `form_end(form)`, `path('account_index')`.

Dalej integruje Twig z kontrolerami, więc w środku kontrolera możemy wywołać bezpośrednio metodę `return $this->render('twig.html.twig)'`.

Dodaje komendy konsolowe jak `lint:twig`.

Integruje obsługę cache, pozwala na ustawianie zmiennych globalnych dostępnych w szablonach Twig itp.

## Jak działa bundle?

Bundle może dostarczać między innymi:
- własne serwisy i klasy
- kontrolery
- konfigurację
- własne routingi
- komendy konsolowe
- rozszerzenia kontenera Dependency Injection
- integracje z innymi pakietami

`Bundle` rejestrujemy w pliku `config/bundle.php`

```php
<?php

return [
    Symfony\Bundle\MakerBundle\MakerBundle::class => ['dev' => true],
    Doctrine\Bundle\DoctrineBundle\DoctrineBundle::class => ['all' => true],
    Doctrine\Bundle\MigrationsBundle\DoctrineMigrationsBundle::class => ['all' => true],
];
```

Przykładowo `MakerBundle` udostępnia następujące komendy:
- `make:command` (Generuje komendę konsolową Symfony)
- `make:controller` (Generuje nowy kontroler)
- `make:entity` (Generuje nową klasę Encji)
- `make:validator` (Generuje klasę walidatora i constraint)
- `make:voter` (Generuje nowy Voter)
- `make:crud` (Generuje podstawowy zestaw operacji CRUD dla encji Doctrine)

## Istniejące, popularne `bundle`

**FrameworkBundle**

Najważniejszy Bundle integrujący podstawowe mechanizmy Symfony z aplikacją.
Dostarcza między innymi:
- obsługę kontrolerów i odpowiedzi HTTP
- integrację routingu
- konfigurację sesji
- obsługę formularzy
- integrację walidacji
- integracje kontenera Dependency Injection
- mechanizmy obsługi błędów i wyjątków
- integrację z konsolą
  
**SecurityBundle**

Odpowiada za bezpieczeństwo aplikacji.
Dostarcza między innymi:
- system uwierzytelniania (Authentication)
- autoryzację (Authorization)
- konfigurację firewalli
- obsługę użytkowników
- mechanizmy logowania i wylogowywania
- integrację z hasłami i ich hashowaniem
- `Voters`, czyli mechanizm podejmowania decyzji o dostępie do zasobów

**TwigBundle**

Integruje silnik szablonów Twig z Symfony.
Dostarcza między innymi:
- obsługę plików `.html.twig`
- serwis Twig\Environment
- możliwość renderowania szablonów z kontrolerów
- integrację rozszerzeń Twig
- obsługę przestrzeni nazw szablonów

Oraz wiele więcej:
- DoctrineBundle
- DoctrineMigrationsBundle
- NelmioCorsBundle
- SymfonyMakerBundle
- WebpackEncoreBundle
- US Icons
- UX CSS

itp.

## Bundle w wersjach Symfony wcześniejszych niż 4.0

Początkowo Symfony oficjalnie zachęcało do podziału własnych aplikacji na Bundle. Np.:
```php
src/
├── AccountBundle/
├── DriverBundle/
├── SeasonBundle/
└── ApiBundle/
```

To podejście od wersji 4.0 nie jest już rekomendowane, obecnie Bundle powinny być tworzone jedynie w celu udostępniania kodu oraz funkcjonalności pomiędzy wieloma aplikacjami.

