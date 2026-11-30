### Czym jest outbox pattern?

Outbox Pattern to jeden z najważniejszych wzorców integracyjnych w mikroserwisach.

Ma on zastosowanie w mikroserwisach, które zapisują/modyfikują informacje w swoim systemie i następnie chcą powiadomić o tej zmianie
inne mikroserwisy. W takim przypadku istnieje możliwość, że dane zostaną zapisane wewnątrz systemu, ale nie uda się 
przekazać informacji o nich do innego mikroserwisu, co spowoduje desynchronizację danych pomiędzy nimi.

Wtedy stosuje się OutboxPattern, który ma na celu zapewnić spójność danych pomiędzy mikroserwisami.

Implementacja wygląda następująco, w mirkoserwisie, który zapisuje/modyfikuje dane tworzona jest tabela "outbox_table", podczas
zapisywania danych w wewnętrznej bazie danych jednocześnie tworzy się wpis w tabeli "outbox_table" o tych zmianach.
I tutaj operacja zapisu danych do pierwotnej tabeli oraz tabeli "outbox_table" musi być atomowa, to znaczy, jeśli
nie uda się zapisać zmian w jednej z tabel, nie powinny one być zapisane nigdzie.

Następnie tworzy się serwis, który będzie odczytywał wszystkie wpisy z tabeli "outbox_table" i wysyłał je do drugiego 
mikroserwisu, następnie oznaczał czy wpis został już wysłany dalej. 

Taki serwis często nazywa się "Outbox Dispatcher" lub "Poller".

Czyli Outbox Pattern gwarantuje spójność na poziomie zapisu danych do bazy danych, a następnie wysłania ich do mikroserwisu.
Sam z siebie nie gwarantuje czy te dane zostaną z sukcesem odebrane przez drugi mikroserwis, jeśli chcemy mieć taką pewność,
można rozbudować kod o system potwierdzania odebrania wiadomości. Wtedy z reguły mikroserwis odbierający dane musi być
idempotentny, czyli może odebrać wielokrotnie tę samą wiadomość i zawsze musi zadziałać tak samo.
