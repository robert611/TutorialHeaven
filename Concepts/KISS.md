## KISS w programowaniu, czyli Keep It Simple, Stupid.

Zacznę od przykładu praktycznego:

Pierwsza, dłuższa, jednak trywialna w czytaniu funkcja dla przeciętnego programisty.

```php
function getEligibleUsers(array $users, array $blockedUserIds): array
{
    $eligibleUsers = [];

    foreach ($users as $user) {
        if ($user['status'] !== 'active') {
            continue;
        }

        if ($user['age'] < 18) {
            continue;
        }

        if (in_array($user['id'], $blockedUserIds, true)) {
            continue;
        }

        $eligibleUsers[] = $user;
    }

    return $eligibleUsers;
}
```

Druga, bardziej zwięzła funkcja, lecz wymagająca większego wysiłku i skupienia w połączeniu ze sobą wszystkich operatorów i zapamiętania przebiegu funkcji w głowie, oraz wymagająca znajomości metod `array_values` oraz `array_filter`.

```php
function getEligibleUsers(array $users, array $blockedUserIds): array
{
    return array_values(array_filter(
        $users,
        fn (array $user) => $user['status'] === 'active'
            && $user['age'] >= 18
            && !in_array($user['id'], $blockedUserIds, true)
    ));
}
```

Najważniejsze jest trzymanie się filozofii, która mówi, że kod należy pisać możliwie w jak najprostszy i najłatwiejszy do
zrozumienia sposób. Bo w końcu kod się przede wszystkim czyta, najwięcej błędów w programowaniu powstaje w wyniku jego złego zrozumienia.

Zasada KISS może się także odnosić do interfejsu użytkownika, który powinien być jak najbardziej intuicyjny i prosty w obsłudze.
Wtedy jest większa szansa, że użytkownikowi spodoba się program i będzie chciał z niego korzystać.

Prostsze rozwiązania są:
- łatwiejsze do zrozumienia,
- tańsze w utrzymaniu,
- mniej podatne na błędy,
- szybsze do modyfikacji i testowania.
