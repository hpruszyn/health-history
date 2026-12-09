# Product discovery: „Droga do formy”

Data: 2026-12-09. Rekomendacja: skupić najbliższą iterację na zrozumieniu historii i statusie drugiego etapu. Najpierw sprawdzić krótkimi testami, gdzie czytelnik traci kontekst. Budować na istniejącej narracji, danych i wizualizacji.

Aktualizacja wdrożeniowa (2026-12-09): na polecenie autora zrealizowano propozycje 2, 3 i 4 w PL i EN — skrót historii, widoczne objaśnienia wykresu oraz przejścia między pomiarami a narracją. Ujednolicono również aktualne liczby w PRODUCT i DESIGN. Poniższe obserwacje opisują stan przed wdrożeniem; weryfikację techniczną i wizualną zapisano w [DESIGN](../DESIGN.md#finish-review--december-9-2026). Wpływ na zrozumienie historii pozostaje hipotezą do zbadania z odbiorcami.

## Zakres i siła dowodów

Discovery dotyczy publicznej, statycznej aplikacji w tym repozytorium: polskiej i angielskiej historii oraz dwóch rocznych etapów. Prywatna „Bitwa o wagę” jest wspomniana w opowieści, ale jej funkcje i użytkownicy nie były analizowane. Jej rozwój wymaga osobnego discovery.

Przejrzano README, PRODUCT, DESIGN, komponenty, routing, metadane i publiczny plik danych. Sprawdzono lokalny render polskiej strony pierwszego i drugiego etapu na desktopie. Źródła angielskiej wersji zostały przejrzane, ale nie przeprowadzono osobnego badania jej użyteczności ani nowego audytu mobilnego czy dostępności.

Nie przeprowadzono wywiadów ani testów z odbiorcami. Nie analizowano danych o ruchu. Obserwacje o działającej aplikacji są ustaleniami z przeglądu; potrzeby odbiorców, wpływ zmian i priorytety są hipotezami. Zewnętrzne źródła dają wzorce do porównania, nie dowód skuteczności propozycji.

## Co już działa i warto zachować

| Obszar | Stan obecny | Znaczenie dla discovery |
| --- | --- | --- |
| Wyrazista historia | Osobisty kontekst, konkretne decyzje, wakacyjny regres i korzyści w codziennym życiu | Treść ma własny punkt widzenia; nie wymaga ogólnego poradnika fitness |
| Zamknięty pierwszy rok | 1.12.2025–30.11.2026, 108 → 90 kg, −18 kg; minimum 89,5 kg jest odróżnione od wyniku końcowego | Zachować rozróżnienie wyniku, minimum i okresu |
| Uczciwa prezentacja danych | 321 pomiarów w 365 dniach, 44 dni bez wpisu; rzeczywista oś czasu i średnia z dostępnych pomiarów z 7 dni kalendarzowych | Nie trzeba dodawać tabeli, eksportu ani metody od zera |
| Dostęp do szczegółów | Tabela i pobranie JSON w rozwijanej sekcji; opis luk i średniej; wykres obsługiwany klawiaturą | Do sprawdzenia jest znajdowalność i zrozumienie tych elementów |
| Drugi etap | Osobna strona, cele, daty pomiarów i wyraźne oznaczenie punktu wyjścia z końca pierwszego etapu | Hipoteza dotyczy odczytania statusu publikacji, nie braku etykiet |
| Spójność produktu | PL/EN, przełączanie języka z zachowaniem etapu, statyczne publikacje, charakterystyczny wygląd | Utrzymać prostą obsługę i mały koszt utrzymania |

Źródła lokalne: [README](../README.md), [JourneyPage](../src/components/JourneyPage.astro), [WeightChart](../src/components/WeightChart.astro), [StageTwoPage](../src/components/StageTwoPage.astro), [JourneyHeader](../src/components/JourneyHeader.astro), [BaseLayout](../src/layouts/BaseLayout.astro).

## Dla kogo i po co

Poniższe zadania wynikają z założeń [PRODUCT](../PRODUCT.md) i treści strony. Wymagają potwierdzenia z odbiorcami.

| Odbiorca | Zadanie | Oczekiwany rezultat |
| --- | --- | --- |
| Osoba pierwszy raz na stronie | Zrozumieć, co się zmieniło, w jakim czasie i jak wyglądała droga | Potrafi własnymi słowami opisać wynik i nieliniowość procesu |
| Osoba wracająca | Sprawdzić, czy pojawił się nowy materiał | Rozpoznaje ostatnią publikację i zakres danych drugiego etapu |
| Czytelnik zainteresowany danymi | Sprawdzić znaczenie linii, średniej i braków | Znajduje objaśnienie i źródłowe wartości |
| Autor i jego przyszłe „ja” | Zachować wiarygodny zapis kolejnych etapów | Publikacja nie wymaga rozbudowanej obsługi, a korekty nie zacierają historii |

Nie wiadomo jeszcze, która z tych grup jest najważniejsza. Wstępnie wybieram pierwszego czytelnika jako odbiorcę głównego, ponieważ strona przedstawia publiczną historię; potrzeba regularnych powrotów pozostaje do sprawdzenia.

## Mapa możliwości i priorytety

Priorytety są oceną jakościową. P0 oznacza pierwszy eksperyment, P1 kolejne możliwości, P2 pomysły zależne od potwierdzonej potrzeby. Nakład oznacza względny koszt implementacji; nie jest estymacją w dniach.

| Priorytet | Możliwość | Hipoteza i konkretna zmiana | Nakład / pewność potrzeby |
| --- | --- | --- | --- |
| P0 | Czytelny status drugiego etapu | Przy nagłówku zebrać: okres etapu, zakres opublikowanego materiału, datę publikacji i zasadę kolejnej aktualizacji. Czytelnik szybciej odróżni trwający etap od nowych wyników | Mały / średnia |
| P1 | „Historia w 60 sekund” | Krótka ścieżka: wynik → regres → najważniejsze osobiste wnioski, z linkami do pełnych sekcji. Ułatwi pierwszy kontakt z długą opowieścią | Mały–średni / średnia |
| P1 | Łatwiejsze znalezienie metody | Przy wykresie krótka wskazówka „Jak czytać wykres” prowadząca do istniejącego opisu, tabeli i JSON. Pomoże zweryfikować interpretację bez szukania po stronie | Mały / niska–średnia |
| P1 | Powiązanie opowieści z wykresem | Przejścia do początku, wakacyjnego regresu i końca roku, połączone z istniejącymi fragmentami narracji. Ułatwią zrozumienie przebiegu zmiany | Średni / niska–średnia |
| P2 | Krótkie aktualizacje drugiego etapu | Datowane wpisy z nowym publicznym zestawem danych oraz jednym wnioskiem. Mogą dać powód do powrotu, jeśli autor chce publikować częściej | Średni + stały czas autora / niska |
| P2 | Udostępnianie fragmentów | Link do sekcji oraz obraz podglądu z okresem i kontekstem. Ułatwią polecenie konkretnej części historii | Mały–średni / niska |

### 1. Status drugiego etapu: pierwszy eksperyment

**Obserwacja:** drugi etap zaczął się 1 grudnia 2026. Strona uczciwie pokazuje pomiary sprzed jego rozpoczęcia i nazywa je punktem wyjścia. Końcowy tekst przewiduje podsumowanie po roku i możliwość wcześniejszej aktualizacji. Daty poszczególnych pomiarów już są podane.

**Niewiadoma:** czy osoba przeglądająca stronę pobieżnie rozumie, że nie opublikowano jeszcze wyników z nowego etapu? Czy potrafi stwierdzić, co zmieniło się od jej poprzedniej wizyty?

**Prototyp:** kompaktowy blok przy początku strony: „Etap trwa · opublikowano punkt wyjścia”, zakres danych oraz faktyczna data publikacji. Nie należy utożsamiać daty ostatniego pomiaru z datą publikacji. Jeśli autor utrzymuje publikacje nieregularne, wystarczy jasna informacja o tym; nie trzeba obiecywać miesięcznego harmonogramu.

**Warunek wdrożenia:** test obecnej strony wykazuje pomyłki lub długie szukanie statusu, a prototyp pozwala prawidłowo odpowiedzieć bez objaśnień moderatora.

### 2. Krótka ścieżka przez historię

**Obserwacja:** wynik i okres są mocno pokazane już w otwarciu. Dalsza historia zawiera osobisty kontekst, zasady, dane i refleksję.

**Niewiadoma:** czy nowy odbiorca widzi, dlaczego warto czytać dalej, i potrafi znaleźć interesującą część?

**Prototyp:** trzy krótkie zdania z przejściami do istniejących sekcji: co się zmieniło, gdzie pojawił się regres, co autor uważa za najważniejsze. Bez kolejnego zestawu powtarzających się kart z wynikiem. Nazwa „w 60 sekund” jest robocza i wymaga sprawdzenia.

**Warunek wdrożenia:** skrót pomaga opowiedzieć przebieg roku i wybrać dalszą lekturę. Sam wzrost liczby kliknięć nie wystarcza do uznania zmiany za sukces.

### 3. Objaśnienie danych bliżej pytania czytelnika

**Obserwacja:** metoda i informacja o 44 brakujących dniach są wewnątrz sekcji „Dzień po dniu · wszystkie 321 pomiarów”. Etykieta zapowiada przede wszystkim tabelę.

**Niewiadoma:** czy czytelnik szukający wyjaśnienia średniej lub przerw domyśli się, że znajdzie je właśnie tam?

**Prototyp:** zmiana etykiety rozwijanej sekcji lub krótki link „Metoda, braki i wszystkie pomiary” obok wykresu. W pierwszej kolejności wykorzystać istniejącą treść. Dodatkowe informacje o warunkach pomiarów można opublikować dopiero, gdy autor ma wiarygodny zapis.

**Warunek wdrożenia:** odbiorca znajduje opis i poprawnie wyjaśnia, że brak wpisu nie oznacza braku zmiany, a średnia korzysta z dostępnych pomiarów w oknie kalendarzowym.

### Pozostałe możliwości

Powiązanie wykresu z opowieścią ma sens, jeśli test pokaże trudność w połączeniu istniejących adnotacji z fragmentami historii. Nie należy dopisywać przyczyn zmian wagi na podstawie samego kształtu linii. Dodatkowa nawigacja musi zachować obsługę klawiaturą, czytelność na telefonie i pełną tabelę.

Regularne aktualizacje mają sens dopiero po ustaleniu celu autora i jego możliwości publikacyjnych. Najmniejszy wariant to ręcznie publikowana, datowana notatka przy nowym zestawie danych. RSS można rozważyć po potwierdzeniu potrzeby śledzenia zmian. Newsletter wprowadza dodatkową obsługę, więc nie jest pierwszym eksperymentem.

Udostępnianie można zacząć od trwałych linków do sekcji i podglądu Open Graph. Metadane tytułu i opisu już istnieją; w przejrzanym layoucie nie ma obrazu podglądu. Kontekst okresu powinien towarzyszyć wynikowi także poza stroną. Zewnętrzny wzorzec rocznych podsumowań opisano w [researchu](discovery-research-2026-12-09.md).

## Drobne usprawnienia oparte na konkretnych obserwacjach

- **Nawigacja:** „O mnie” prowadzi do refleksji o małych zmianach i procencie składanym. Sprawdzić nazwę „Wnioski”, lepiej odpowiadającą treści. Nie dodawać biografii tylko po to, aby uzasadnić etykietę.
- **Dokumentacja produktu:** PRODUCT i DESIGN nadal opisują 318 pomiarów; PRODUCT podaje snapshot 26 listopada i wynik −18,5 kg w 360 dni. README i aplikacja mają już zamknięty rok: 321 pomiarów, −18 kg, 365 dni. Ujednolicenie dokumentacji ograniczy ryzyko odtworzenia starych liczb przy kolejnej zmianie. To problem utrzymania, nie błąd aktualnego wyniku na stronie.

Te punkty nie wymagają budowy nowych funkcji. W tym discovery dokumenty źródłowe i kod aplikacji pozostały bez zmian.

## Plan walidacji przed implementacją

### Badanie bazowe

Zaproponować pięć sesji po 15–20 minut z osobami spoza projektu. Zaprosić zarówno odbiorców osobistej historii, jak i osoby zainteresowane danymi; zapytać o ich faktyczne potrzeby, zamiast zakładać persony. Roboczo trzy sesje na telefonie, dwie na desktopie. Jeśli wersja angielska jest ważnym kanałem, potrzebuje osobnej walidacji językowej.

Zadania, bez podpowiadania rozwiązania:

1. „Po obejrzeniu strony opowiedz, co wydarzyło się w pierwszym roku i w jakim okresie”.
2. „Powiedz, co wiadomo z tej strony o drugim roku i jaki materiał został już opublikowany”.
3. „Wyjaśnij wskazany fragment wykresu. Znajdź informacje, które pomogą Ci sprawdzić swoją interpretację”.
4. „Pokaż, gdzie sprawdzisz konkretne pomiary”.

Obserwować poprawność odpowiedzi, drogę szukania, czas do samodzielnej odpowiedzi i miejsca wymagające pomocy. Na końcu zapytać, dla kogo ta strona jest przydatna, co osoba chciałaby doczytać i co skłoniłoby ją do powrotu. Deklarowana chęć powrotu jest słabszym sygnałem niż rzeczywiste zachowanie.

### Prototypy i decyzja

Przygotować maksymalnie dwa warianty dla najczęściej zaobserwowanego problemu. Sprawdzić je z kolejnymi osobami; ponowne użycie tych samych uczestników wymaga uwzględnienia efektu uczenia się strony.

Roboczy próg kierunkowy: co najmniej 4 z 5 osób poprawnie rozpoznają okres i wynik pierwszego roku, odróżniają punkt wyjścia od wyników drugiego etapu oraz znajdują objaśnienie danych bez pomocy. To kryterium decyzji w małej próbie, nie statystyczny dowód ani osiągnięty wynik. Jeśli obecna strona już spełnia dany cel, obniżyć priorytet odpowiadającej mu zmiany.

Osobno z autorem przejść próbę publikacji krótkiej aktualizacji: jakie dane i tekst trzeba przygotować, ile zajmuje to czasu i czy taki nakład jest akceptowalny. Dopiero wtedy ustalać rytm publikacji.

### Kolejność pracy

1. Ustalić główny cel autora: trwałe archiwum, dotarcie do nowych czytelników czy rozwijana opowieść dla wracających osób.
2. Przeprowadzić badanie obecnej strony i wybrać jeden problem na podstawie obserwacji.
3. Sprawdzić mały prototyp statusu, skrótu lub objaśnienia danych — zależnie od wyniku badania.
4. Wdrożyć potwierdzoną zmianę w PL i EN; sprawdzić widok mobilny, klawiaturę, metadane i zgodność liczb.
5. Po kolejnej publikacji sprawdzić, czy odbiorcy rozpoznają nowy materiał. Dopiero wtedy wrócić do aktualizacji, RSS i udostępniania.

## Jak oceniać sukces

Głównym wynikiem discovery jest poprawne zrozumienie historii i danych. Mierzyć odsetek poprawnych odpowiedzi, znalezienie objaśnień bez pomocy i rozpoznanie zakresu publikacji. Dla autora mierzyć akceptowalny koszt przygotowania aktualizacji. Nie traktować dłuższego czasu na stronie jako samodzielnego sukcesu — może oznaczać także trudność w znalezieniu informacji.

Powroty po nowej publikacji mogą być późniejszą miarą, jeśli autor wybierze taki cel i będzie miał sposób ich oceny. Ten raport nie dodaje śledzenia odwiedzających. Zmiana wagi autora nie jest miarą skuteczności interfejsu tej publicznej strony.

## Czego teraz nie rozwijać

Konta, połączenie z prywatną bazą na żywo, uniwersalny planer diety, coach AI i rankingi nie mają potwierdzonej potrzeby w tym produkcie. Wprowadziłyby nowy zakres oraz koszt utrzymania, podczas gdy aktualne pytania dotyczą odbioru opublikowanej historii. Wrócić do nich wyłącznie po świadomej zmianie celu produktu i osobnym discovery.

## Otwarte decyzje

- Jaki konkretny rezultat publikacja ma dać autorowi i kto jest najważniejszym odbiorcą?
- Czy drugi etap ma otrzymywać aktualizacje przed rocznym podsumowaniem, a jeśli tak — jaki nakład jest realny?
- Czy są już wiadomości od czytelników lub dane o ruchu, które można wykorzystać do doboru uczestników i hipotez?
- Czy zakres dalszych prac obejmuje również prywatną „Bitwę o wagę”? Wymagałoby to osobnego przeglądu produktu.

## Podstawa rekomendacji

Ustalenia o stanie produktu pochodzą z lokalnych plików i renderu opisanych wyżej. Wzorce metadanych i publikacji danych: [Our World in Data](https://docs.owid.io/projects/etl/api/chart-api/). Zasady dostępności: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) i [Oregon Accessible Data Visualizations Toolkit](https://www.oregon.gov/oha/Digital-Accessibility/Pages/Accessible-Data-Visualizations-Toolkit.aspx). Analogia rocznego podsumowania: [Strava Year in Sport](https://support.strava.com/en-us/articles/15401959-how-do-i-view-my-year-in-sport). Interpretacja źródeł i ograniczenia: [research wzorców](discovery-research-2026-12-09.md).
