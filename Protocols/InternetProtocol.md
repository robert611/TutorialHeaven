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
- [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812.txt)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131.txt)
- [RFC 3022: Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022.txt)
- [RFC 9542: IANA Considerations and IETF Protocol Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc9542.txt)
- [RFC 9724: Randomized and Changing MAC Addresses](https://www.rfc-editor.org/rfc/rfc9724.txt)
- [Android: MAC randomization behavior](https://source.android.com/docs/core/connect/wifi-mac-randomization-behavior)
- [Apple: Use private Wi-Fi addresses on Apple devices](https://support.apple.com/en-nz/102509)
- [Microsoft: DHCP Server in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)
- [Microsoft: Security guidelines for system services in Windows Server](https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server)
- [Microsoft: ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
