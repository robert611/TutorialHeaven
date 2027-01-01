### Czym jest IP

IP to skrót od Internet Protocol (po polsku: Protokół Internetowy). To zbiór zasad, które określają, jak adresować
i przesyłać pakiety danych między sieciami.

Urządzenie łączące się z internetem otrzymuje adres IP, który określa jego miejsce w sieci. Adres IP może być tymczasowy
lub stały. Dzięki niemu dane przesyłane w internecie mają adres nadawcy i odbiorcy. Dokładniej mówiąc, adres IP jest
przypisany do interfejsu sieciowego, na przykład Wi-Fi, więc jedno urządzenie może mieć kilka adresów.

Adres IP, pod którym widzą nas strony w internecie, można sprawdzić na stronie: https://whatismyipaddress.com/. Może on
być inny niż adres, który nasze urządzenie ma w sieci lokalnej.

### Czym jest adres MAC?

MAC to skrót od Media Access Control. Adres MAC (ang.: MAC address) to identyfikator karty sieciowej w urządzeniu.

Adres nadany przez producenta jest z założenia unikalny na całym świecie. Jego początek wskazuje organizację, której
przydzielono daną pulę adresów, a pozostałą część producent nadaje tak, aby cały adres się nie powtórzył.

Karty Wi-Fi i Ethernet mają własne adresy MAC, więc laptop z obiema kartami ma zwykle dwa takie adresy.

Przykład adresu MAC:

```text
00:1A:2B:3C:4D:5E
```

#### Do czego służy adres MAC?

Adres MAC działa na niższym poziomie niż IP:
- IP działa w Internecie i sieciach (warstwa "logiczna")
- MAC działa w lokalnej sieci (warstwa "sprzętowa")

Jest używany do:
- Identyfikacji urządzenia w sieci lokalnej (LAN)
- komunikacji między urządzeniami w tej samej sieci
- przekazywania ramek danych w Wi-Fi i Ethernet

#### Czy adres MAC się zmienia?

Adres nadany przez producenta jest stały i zapisany w karcie sieciowej, ale system może używać zamiast niego innego
adresu. Programowa zmiana adresu MAC to tak zwany MAC spoofing.

Telefony często używają losowych adresów MAC w Wi-Fi dla prywatności. Nie oznacza to nowego adresu przy każdym
połączeniu. Android domyślnie używa stałego losowego adresu dla danej sieci, a w urządzeniach Apple taki adres może być
stały lub zmieniać się co około 2 tygodnie.

#### Czy MAC działa w Internecie?

Nie, adres MAC działa tylko w lokalnej sieci. Gdy pakiet danych wychodzi z sieci lokalnej, router usuwa nagłówek ramki
z dotychczasowymi adresami MAC i zastępuje go nowym, właściwym dla kolejnego odcinka sieci. Droga pakietu do celu jest
wybierana na podstawie adresu IP.


### Czym jest protokół DHCP?

DHCP to skrót od Dynamic Host Configuration Protocol. To protokół sieciowy, który automatycznie przydziela urządzeniom
w sieci lokalnej adresy IP oraz inne parametry niezbędne do poprawnego działania w sieci. Dzięki temu użytkownik
nie musi robić tego ręcznie. Poniższy opis dotyczy DHCP dla adresów IPv4.

#### Jakie dane konfiguruje DHCP?

- Adres IP: unikalny identyfikator urządzenia w sieci
- Maska podsieci: definiuje zakres adresów IP w danej sieci
- Brama domyślna: adres routera, który umożliwia dostęp do internetu
- Serwery DNS: adresy serwerów odpowiadających za tłumaczenie nazw domen na adresy IP.

#### Proces działania DHCP w sieci lokalnej

Proces działania DHCP składa się z czterech głównych etapów:

1. Discover (Odkrywanie)
Urządzenie, które chce uzyskać adres IP, wysyła do sieci zapytanie DHCP Discover w celu zlokalizowania serwera DHCP
2. Offer (Oferta)
Serwer DHCP odpowiada na zapytanie, oferując adres IP oraz inne parametry sieciowe.
3. Request (Żądanie)
Urządzenie akceptuje ofertę serwera, wysyłając zapytanie DHCP Request.
4. Acknowledge (Potwierdzenie)
Serwer DHCP potwierdza przydzielenie adresu IP, kończąc proces konfiguracji.

DHCP zwykle przyznaje adres IP, maskę sieci, bramę domyślną, DNS i czas dzierżawy. Przykładowe wartości:

| Parametr       | Wartość       |
|----------------|---------------|
| Adres IP       | 192.168.1.50  |
| Maska sieci    | 255.255.255.0 |
| Brama domyślna | 192.168.1.1   |
| DNS            | 8.8.8.8       |
| Czas dzierżawy | 24h           |

#### Czym jest maska sieci?

Maska sieci, nazywana też maską podsieci (ang.: subnet mask), mówi, która część adresu IP oznacza sieć, a która konkretne
urządzenie w tej sieci. Dzięki niej komputer wie, czy inny adres należy do tej samej sieci lokalnej.

Wyobraźmy sobie, że nasz komputer ma w sieci lokalnej adres `192.168.1.50` i maskę `255.255.255.0`. Adres i maska
składają się z czterech liczb, które porównujemy parami: pierwszą z pierwszą, drugą z drugą i tak dalej:

- 255 w masce oznacza, że w tym miejscu wszystkie adresy w naszej sieci muszą mieć tę samą liczbę co nasz komputer
- 0 w masce oznacza, że w tym miejscu liczby mogą się różnić, bo wskazują konkretne urządzenie

| Adres                         | 1. liczba | 2. liczba | 3. liczba | 4. liczba | Czy jest w naszej sieci?            |
|-------------------------------|-----------|-----------|-----------|-----------|-------------------------------------|
| Maska `255.255.255.0`         | 255       | 255       | 255       | 0         |                                     |
| Nasz komputer, `192.168.1.50` | 192       | 168       | 1         | 50        | Tak                                 |
| `192.168.1.70`                | 192       | 168       | 1         | 70        | Tak, różni się tylko czwarta liczba |
| `192.168.2.70`                | 192       | 168       | **2**     | 70        | Nie, trzecia liczba jest inna       |

Do naszej sieci lokalnej należą więc wszystkie adresy, które zaczynają się od `192.168.1`, a wszystkie inne są poza nią.

Można to porównać do adresu w bloku. Początek `192.168.1` to ulica i numer budynku, wspólne dla wszystkich sąsiadów,
a ostatnia liczba to numer mieszkania. Adres `192.168.2.70` to mieszkanie numer 70, ale w innym budynku.

O tym, co należy do sieci, decyduje maska. Gdyby nasz komputer miał maskę `255.255.0.0`, takie same musiałyby być tylko
dwie pierwsze liczby, więc `192.168.2.70` byłby już w naszej sieci. Maski mogą zawierać też inne liczby niż 255 i 0, na przykład 255.255.240.0. Wtedy trzecia liczba nie musi być taka sama, ale musi mieścić się w określonym zakresie, dla adresu 192.168.1.50 ten zakres to od 0 do 15. Jest on dość ciężki do wyliczania i na razie pomijam jego tłumaczenie.

#### Czym jest brama domyślna?

Brama domyślna (ang.: default gateway) to adres routera w naszej sieci lokalnej, do którego komputer wysyła pakiety, gdy
odbiorca jest poza tą siecią i nie ma dla niego ustawionej innej trasy. To trochę jak drzwi wyjściowe z bloku: do sąsiada
dojdziemy korytarzem, ale żeby dostać się do innego budynku, musimy przez nie wyjść.

Komputer o adresie `192.168.1.50` używa maski, żeby zdecydować, gdzie wysłać pakiet:

| Odbiorca       | Czy jest w naszej sieci? | Gdzie komputer wysyła pakiet?     |
|----------------|--------------------------|-----------------------------------|
| `192.168.1.70` | Tak                      | Bezpośrednio do odbiorcy          |
| `8.8.8.8`      | Nie                      | Do bramy domyślnej, `192.168.1.1` |

Router przekazuje potem pakiet dalej, w stronę odbiorcy. Jeśli brama domyślna jest ustawiona błędnie, zwykle nadal możemy
łączyć się z urządzeniami w sieci lokalnej, ale internet nie działa.

#### Czym jest DNS?

DNS to skrót od Domain Name System, czyli system nazw domen. Dzięki niemu możemy wpisać w przeglądarce `example.com`,
zamiast pamiętać adres IP serwera. Działa podobnie do kontaktów w telefonie: wybieramy imię, a telefon znajduje numer.

Gdy wpisujemy adres strony:

1. Komputer pyta serwer DNS o adres IP dla nazwy `example.com`
2. Serwer DNS odpowiada adresem IP. Jeśli go nie zna, najpierw pyta inne serwery DNS
3. Przeglądarka łączy się z serwerem strony, używając otrzymanego adresu IP

Komputer może na jakiś czas zapamiętać odpowiedź, więc nie musi pytać serwera DNS za każdym razem.

DHCP przekazuje komputerowi tylko adres serwera DNS, a samym tłumaczeniem nazw zajmuje się już DNS. W domu często jest to
adres routera, który przekazuje pytania dalej, na przykład do serwera DNS dostawcy internetu.

Adres IP dla wybranej nazwy możemy sprawdzić poleceniem:

```cmd
nslookup example.com
```

#### Jak serwer DHCP zapisuje, komu przydzielił adres IP?

Tutaj pojawia się adres MAC. Gdy urządzenie nie ma jeszcze adresu IP, ma już swój adres MAC.

Serwer DHCP, w domu zwykle wbudowany w router, może więc zapisać:

| MAC               | IP           |
|-------------------|--------------|
| AA:BB:CC:DD:EE:FF | 192.168.1.50 |

Urządzenie może też wysłać własny identyfikator klienta (ang.: client identifier). Wtedy serwer rozpoznaje je po tym
identyfikatorze, a nie po adresie MAC.

#### Gdzie znajduje się klient DHCP?

Sam protokół to zbiór zasad, a nie program, który można znaleźć na dysku. Na naszym komputerze działa za to program, który
z tych zasad korzysta, czyli klient DHCP (ang.: DHCP client). To on prosi serwer DHCP o adres IP i pozostałe ustawienia,
a potem odnawia dzierżawę, zanim się skończy.

W systemie Windows klient DHCP jest usługą, czyli programem działającym w tle. Jest wbudowany w system i domyślnie
włączony. Aby go zobaczyć, naciskamy `Win + R`, wpisujemy `services.msc` i szukamy na liście pozycji "Klient DHCP",
a w angielskiej wersji systemu "DHCP Client".

#### Gdzie znajduje się serwer DHCP?

Zwykle jest wbudowany w router lub w większych sieciach, np.: firmowych, zainstalowany na dedykowanym serwerze, 
np.: w systemie Windows Server.

Routerem tutaj jest każde urządzenie, które może przekazywać pakiety między co najmniej dwiema sieciami. Np.: routerem
może być telefon, który udostępnia internet przez Wi-Fi, USB lub Bluetooth do innych urządzeń, wtedy w telefonie
będzie znajdować się serwer DHCP, który przydziela IP łączącym się z telefonem urządzeniom.

W dużych firmach serwer DHCP często będzie na oddzielnym serwerze niż sam router. Ułatwia to zarządzanie adresami
w jednym miejscu, bo jeden serwer DHCP może obsługiwać wiele podsieci.

W systemie Windows, wpisując polecenie:

```cmd
ipconfig /all
```

możemy odszukać nasze połączenie internetowe, tam będzie wpis "DHCP Server" z adresem IP urządzenia, na którym znajduje
się serwer DHCP.

DHCP Server . . . . . . . . . . . : 10.131.177.184

### Źródła

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.txt)
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.txt)
- [RFC 1122: Requirements for Internet Hosts - Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.txt)
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812.txt)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131.txt)
- [RFC 3022: Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022.txt)
- [RFC 9499: DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499.txt)
- [RFC 9542: IANA Considerations and IETF Protocol Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc9542.txt)
- [RFC 9724: Randomized and Changing MAC Addresses](https://www.rfc-editor.org/rfc/rfc9724.txt)
- [Android: MAC randomization behavior](https://source.android.com/docs/core/connect/wifi-mac-randomization-behavior)
- [Apple: Use private Wi-Fi addresses on Apple devices](https://support.apple.com/en-nz/102509)
- [Microsoft: DHCP Server in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)
- [Microsoft: Security guidelines for system services in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server)
- [Microsoft: ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
