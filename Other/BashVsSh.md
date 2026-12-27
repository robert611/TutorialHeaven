### Czym są sh i bash?

Zacznijmy od powłoki `sh` (ang.: shell). Jest to program, który odczytuje polecenia i je wykonuje. Gdy wpisujemy w terminalu
`ls`, to właśnie powłoka uruchamia ten program. Polecenia możemy też zapisać w pliku i wykonać je wszystkie naraz, taki
plik nazywamy skryptem powłoki (ang.: shell script).

**sh** był pierwotnie konkretnym programem, powłoką Bourne'a (ang.: Bourne shell) z 1979 roku. Dzisiaj zachowanie `sh`
opisuje POSIX, czyli zbiór standardów dla systemów uniksowych. Określa on, jakie polecenia i jaką składnię powinno
rozumieć `sh`, ale nie narzuca, który program ma się pod tą nazwą kryć.

**Bash** (ang.: Bourne Again Shell) to konkretny program, wydany w 1989 roku jako część projektu GNU. Rozumie składnię
opisaną w standardzie POSIX, a oprócz niej ma wiele własnych rozszerzeń, na przykład tablice.

W skrócie: `sh` to wspólna podstawa, a Bash to ta podstawa i dodatki. Można to porównać do języka ogólnopolskiego i gwary.
Osoba, która zna gwarę, zrozumie też język ogólnopolski. Jeśli jednak użyjemy słowa z gwary, nie każdy nas zrozumie.

### Co kryje się pod /bin/sh?

W wielu systemach `/bin/sh` jest tylko dowiązaniem symbolicznym (ang.: symbolic link), czyli plikiem wskazującym na inny
program. Możemy to sprawdzić:

```bash
ls -l /bin/sh
```

W Ubuntu 24.04 zobaczymy między innymi:

```text
/bin/sh -> dash
```

Wynik zależy od systemu:

| System       | `/bin/sh` wskazuje na | Czy Bash jest od razu dostępny?       |
|--------------|-----------------------|---------------------------------------|
| Ubuntu 24.04 | Dash                  | Tak                                   |
| Debian 13    | Dash                  | Tak                                   |
| Alpine 3     | BusyBox               | Nie w oficjalnym obrazie Dockera      |

Dash to mała i szybka powłoka, która trzyma się standardu POSIX i ma tylko kilka dodatków. BusyBox to jeden niewielki
program, który zastępuje wiele narzędzi systemowych, w tym powłokę.

### Jaki problem z tego wynika?

Wyobraźmy sobie skrypt `list.sh`, który wypisuje owoce z tablicy:

```bash
#!/bin/bash

fruits=("jabłko" "banan" "gruszka")

for fruit in "${fruits[@]}"; do
    echo "Owoc: $fruit"
done
```

Uruchamiamy go poleceniem `bash list.sh` i wszystko działa:

```text
Owoc: jabłko
Owoc: banan
Owoc: gruszka
```

Ktoś inny uruchamia ten sam plik w Ubuntu poleceniem `sh list.sh` i widzi błąd:

```text
list.sh: 3: Syntax error: "(" unexpected
```

Skrypt się nie zmienił, zmienił się program, który go czyta. Tablice są dodatkiem Basha, a Dash ich nie zna. Takie
elementy, które działają w Bashu, ale nie należą do standardu, nazywa się bashyzmami (ang.: bashisms).

### Rozwiązanie

Musimy zdecydować, dla której powłoki piszemy, i zapisać to w pierwszej linii skryptu. Linia ta nazywa się shebang
i wskazuje program, który ma wykonać skrypt.

Jeśli korzystamy z dodatków Basha, piszemy:

```bash
#!/bin/bash
```

Jeśli skrypt ma działać w każdej powłoce zgodnej z POSIX, piszemy `#!/bin/sh` i używamy tylko standardowej składni. Nasz
przykład może wtedy wyglądać tak:

```sh
#!/bin/sh

for fruit in "jabłko" "banan" "gruszka"; do
    echo "Owoc: $fruit"
done
```

Ta wersja działa zarówno w Dashu, jak i w Bashu.

Shebang działa wtedy, gdy uruchamiamy plik bezpośrednio. Najpierw nadajemy mu prawo do wykonywania:

```bash
chmod +x list.sh
./list.sh
```

### Najczęstsze różnice w składni

| Co chcemy zrobić?                 | Bash                       | Standardowe `sh`                      |
|-----------------------------------|----------------------------|---------------------------------------|
| Porównać teksty                   | `[[ $name == "Ania" ]]`    | `[ "$name" = "Ania" ]`                |
| Sprawdzić, czy tekst pasuje do wzorca | `[[ $name == A* ]]`    | `case "$name" in A*) ... ;; esac`     |
| Przechować listę wartości         | `fruits=("jabłko" "banan")` | Brak tablic                          |
| Wczytać inny plik                 | `source config.sh`         | `. ./config.sh`                       |
| Zdefiniować funkcję               | `function hello { ...; }`  | `hello() { ...; }`                    |
| Pobrać 3 pierwsze znaki tekstu    | `${name:0:3}`              | Brak takiego zapisu                   |
| Wypisać liczby od 1 do 3          | `echo {1..3}`              | `echo 1 2 3`                          |

Zapisy z prawej kolumny działają także w Bashu.

### sh i bash w PHP oraz w Dockerze

O różnicy łatwo zapomnieć, gdy powłokę uruchamia za nas inne narzędzie. W systemie Linux funkcje PHP takie jak `exec()`
i `shell_exec()` używają `/bin/sh`, nawet jeśli sami w terminalu pracujemy w Bashu:

```php
// W Ubuntu wypisze błąd "sh: 1: [[: not found"
exec('[[ a == a ]] && echo tak');
```

Jeśli potrzebujemy Basha, najprościej umieścić polecenia w osobnym skrypcie i uruchomić go wprost:

```php
exec('bash ./list.sh', $output, $exitCode);
```

Podobnie jest w pliku `Dockerfile`. Polecenie `RUN` zapisane jako zwykły tekst domyślnie wykonuje `/bin/sh -c`. Możemy to
zmienić instrukcją `SHELL`, o ile Bash jest zainstalowany w obrazie:

```dockerfile
SHELL ["/bin/bash", "-c"]
```

### O czym trzeba pamiętać?

**1. Polecenie `sh skrypt.sh` pomija shebang**

Sami wskazujemy wtedy powłokę, a linia `#!/bin/bash` jest dla niej zwykłym komentarzem. Dlatego `list.sh` nie zadziałał,
mimo że miał poprawny shebang. Końcówka `.sh` w nazwie pliku również nie decyduje o tym, która powłoka go wykona.

**2. Skrypt nie zawsze zatrzyma się na błędzie**

To najgroźniejsza pułapka. Spójrzmy na skrypt `cond.sh`:

```bash
name="Ania"

if [[ $name == A* ]]; then
    echo "Imię zaczyna się na A"
else
    echo "Imię nie zaczyna się na A"
fi
```

Po uruchomieniu go w Ubuntu przez `sh cond.sh` zobaczymy:

```text
cond.sh: 3: [[: not found
Imię nie zaczyna się na A
```

Dash potraktował `[[` jak nazwę nieistniejącego polecenia. Warunek się nie powiódł, więc skrypt poszedł dalej i podał
złą odpowiedź.

**3. "U mnie działa" to za mało**

Jeśli `/bin/sh` wskazuje w jakimś systemie na Basha, to Bash uruchomiony pod nazwą `sh` włącza tryb zgodności z POSIX.
Nie wyłącza to jednak wszystkich dodatków, na przykład `[[ ]]` i tablice nadal działają. Taki skrypt może zepsuć się
dopiero na innym systemie, dlatego skrypty z `#!/bin/sh` warto sprawdzać na przykład w Dashu.

**4. Polecenie `echo` może działać różnie**

`echo "a\nb"` w Dashu wypisze dwie linie, a w Bashu przy domyślnych ustawieniach dosłownie `a\nb`. Gdy potrzebujemy znaków
specjalnych, lepiej użyć `printf "a\nb\n"`, które w obu powłokach da ten sam wynik.

**5. Shebang też może się zepsuć**

Jeśli plik ma końce linii CRLF, system może nie znaleźć powłoki, nawet gdy jej ścieżka wygląda poprawnie. Więcej na ten
temat w poradniku [LineEndings](LineEndings.md).

### Kiedy sh, a kiedy bash?

| Sytuacja                                                   | Wybór  |
|------------------------------------------------------------|--------|
| Skrypt ma działać na wielu różnych systemach               | `sh`   |
| Skrypt działa w małym obrazie Dockera bez Basha            | `sh`   |
| Skrypt jest krótki i nie potrzebuje dodatków               | `sh`   |
| Potrzebujemy tablic, `[[ ]]` lub innych dodatków           | `bash` |
| Wiemy, że na docelowym systemie Bash jest zainstalowany    | `bash` |

Żaden wybór nie jest zły, ważne, żeby shebang zgadzał się ze składnią. Jeśli nie mamy pewności, czy w skrypcie nie ma
bashyzmów, bezpieczniej wpisać `#!/bin/bash`.

### Źródła

- [POSIX.1-2024: sh](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sh.html)
- [POSIX.1-2024: Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
- [Linux man-pages: bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html)
- [Linux man-pages: dash(1)](https://man7.org/linux/man-pages/man1/dash.1.html)
- [Linux man-pages: execve(2), Interpreter scripts](https://man7.org/linux/man-pages/man2/execve.2.html)
- [Debian Policy: Scripts](https://www.debian.org/doc/debian-policy/ch-files.html#scripts)
- [Docker: Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [PHP: exec](https://www.php.net/manual/en/function.exec.php)
- [LWN: A tale of two shells: bash or dash](https://lwn.net/Articles/343924/)
- [Wikipedia: Bourne shell](https://en.wikipedia.org/wiki/Bourne_shell)
- [Wikipedia: Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))
