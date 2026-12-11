# Mediator

### Cel

Zgodnie z definicją ze strony refactoring.guru

Mediator to behawioralny wzorzec projektowy pozwalający zredukować chaos zależności pomiędzy obiektami. Wzorzec ten ogranicza bezpośrednią komunikację pomiędzy obiektami i zmusza je do współpracy wyłącznie za pośrednictwem obiektu mediatora

Można też powiedzieć, że głównym zadaniem Mediatora jest pośredniczenie w komunikacji pomiędzy obiektami.

Podsumowując, celem wzorca projektowego `Mediator` jest przerwanie bezpośredniej komunikacji dwóch lub więcej serwisów między sobą, tak, żeby wszystkie komunikowały się przez jeden obiekt, mediator. Co zmniejszy ich zależności i usunie z klas logikę, która nie jest niezbędna do prawidłowego działania klasy.

### Problem

Wyobraźmy sobie sytuację, w której budujemy obsługę formularza. Formularz może składać się z wielu elementów, pola tekstowego, pola numerycznego, pola z wieloma opcjami do wyboru, pola wielokrotnego wyboru, przycisku wysyłającego formularz, pola na pliki.

Podczas wysyłki formularza, w reakcji na wywołanie pola z przyciskiem musimy dokonać walidacji wszystkich pól formularza. Tę akcję będzie musiała wykonać klasa przycisku, która przed przejściem dalej musi wywołać walidację innych pól, tym samym komunikować się z nimi bezpośrednio. Jest to problem, ponieważ klasa przycisku zostanie znacznie utrudniona.

Inną możliwością, która niepotrzebnie powiąże ze sobą pola formularza, może być pole z opcjami do wyboru, które zawiera opcję typu "inna wartość", wtedy często po zaznaczeniu takiej opcji chcemy, żeby użytkownik podał wartość w osobnym polu tekstowym.

Więc pole z opcjami do wyboru trzeba uzależnić od pola tekstowego. Co może dobrze zadziałać w jednym z formularzy, ale niekoniecznie być potrzebne w innych formularzach.

### Rozwiązanie

Rozwiązaniem jest utworzenie obiektu typu `Mediator`, który skupi w sobie komunikację pomiędzy polami formularza.

Nazwijmy klasę typu mediator `FormMediator`.

```php
class FormMediator
{
    private array $formFields = [];

    public function bondChoiceFieldToCustomAnswer(ChoiceField $choiceField, FormField $customAnswerField);
    public function submit()
    {
        $isValid = true;
        
        foreach ($this->formFields as $formField) {
            if (false === $formField->isValid()) {
                $isValid = false;
            }
        }

        // Rest of the method
    }
}
```

```php
interface FormField
{
    
}
```

```php
class ChoiceField implements FormField
{
    public function __construct(
        private readonly FormMediator $formMediator,
    )
}
```

```php
class TextField implements FormField
{
    public function __construct(
        private readonly FormMediator $formMediator,
    )
}
```

```php
class ButtonField implements FormField
{
    public function __construct(
        private readonly FormMediator $formMediator,
    )

    public function onSubmit()
    {
        $this->formMediator->submit();
    }
}
```

Teraz każdy z elementów formularza będzie komunikował się tylko z klasą `FormMediator`, w jej środku będzie odbywało się zarządzanie wszystkimi polami jako całością i ich dynamiką pomiędzy sobą.

##### Analogia do prawdziwego życia

Mediatorem w prawdziwym życiu jest stacja kontroli lotów, pilot samolotu przed lądowaniem pyta kontrolera lotów czy może
podejść do lądowania, a kontroler lotów uwzględnia warunki panujące na lotnisku, zajęcie pasów startowych przez inne 
samoloty oraz położenie innych samolotów, ostatecznie przekazuję decyzję pilotowi samolotu. Dzięki temu piloci samolotów
nie muszą sami śledzić miejsca znajdowania się innych statków powietrznych.

### Konsekwencje użycia wzorca Mediator

Klasa typu Mediator, ze względu na przejęcie komunikacji pomiędzy wieloma elementami kodu, może się przesadnie 
rozrastać, tworząc bardzo długi obiekt z wieloma obowiązkami.

### Różnice pomiędzy wzorcem Mediator a Observer

Wzorce `Mediator` oraz `Observer` są do siebie bardzo podobne, ponieważ oba wzorce pomagają ograniczyć bezpośrednie
zależności pomiędzy obiektami. Jednak różnią się sposobem organizowania komunikacji.

W przypadku wzorca `Mediator` obiekty komunikują się za pośrednictwem jednego pośrednika, który koordynuje komunikację.

W przypadku wzorca `Observer` jeden obiekt informuje wiele innych obiektów o wystąpieniu określonego zdarzenia.

Ujmując to samo inaczej, we wzorcu `Mediator` istnieje jeden zbiorczy serwis, który skupia w sobie obsługę komunikacji
jakiegoś procesu, wszystkie klasy zaangażowane w ten proces przechodzą przez ten zbiorczy serwis, wymieniają z nim
informacje i przy jego pomocy wywołują działania w innych powiązanych obiektach.

Z kolei wzorzec `Observer` jest zdecentralizowany, w jednym z obiektów dochodzi do zdarzenia, obiekt ten informuje o 
zaistnieniu zdarzenia a wszyscy, którzy są nim zainteresowani nasłuchują. Następnie każdy nasłuchujący obiekt oddzielnie 
przetwarza zdarzenie na swoje potrzeby. Obiekt w którym wystąpiło zdarzenie nawet nie musi wiedzieć, czy ktoś go w ogóle
nasłuchuje.

### Przykład użycia wzorca Mediator w Symfony

Komponent `EventDispatcher` w Symfony łączy w sobie zarówno wzorzec `Mediator` jak i wzorzec `Observer`.

Sam komponent `EventDispatcher` służy do rozgłoszenia zdarzenia w aplikacji. Jest pośrednikiem, który przyjmuje
informacje o zdarzeniu, przechowuje tablicę wszystkich słuchających na zdarzenia i informuje odpowiednie klasy.
Ale po za samym umożliwieniem subskrypcji zdarzeń i powiadomieniem obserwatorów, pozwala producentom i konsumentom
zdarzeń nic o sobie nie wiedzieć. Jedni i drudzy wiedzą jedynie o `EventDispatcherze` stąd bierze się wzorzec `Mediator`.

W czystym zastosowaniu wzorca `Observer` producent zdarzeń może przechowywać logikę informowania subskrybentów nawet
bezpośrednio w swojej klasie, nie musi, choć oczywiście może mieć do tego osobny serwis w postaci pośrednika.

Tutaj rozdział producentów i subskrybentów jest jasno określony przez postawienie pomiędzy nimi `EventDispatchera`.
