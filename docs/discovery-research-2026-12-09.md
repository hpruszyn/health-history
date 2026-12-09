# Research wzorców: „Droga do formy”

Data: 2026-12-09. Zakres: publiczna, dwujęzyczna strona osobista. Materiał pomocniczy do [product discovery](product-discovery-2026-12-09.md).

## Pytania

- Jak ułatwić odczytanie nieliniowej zmiany?
- Jak publikować kolejny roczny rozdział przy małym nakładzie autora?
- Jak pomóc czytelnikowi sprawdzić dane i ich kontekst?

## Źródła pierwotne

### Our World in Data — dane razem z objaśnieniem

[Grapher Chart API](https://docs.owid.io/projects/etl/api/chart-api/) udostępnia dane CSV, metadane JSON i README opisujące m.in. jednostki, źródła i cytowanie. Wniosek projektowy: odbiorca powinien móc przejść od wizualizacji do danych i ich definicji. To wzorzec publikacji, nie dowód, że dodatkowy panel poprawi użyteczność tej strony.

**Stan aplikacji:** tabela, JSON, okres pomiarów oraz opis średniej i braków już istnieją. Najpierw należy sprawdzić ich znajdowalność; nie ma podstaw do rekomendowania budowy tych funkcji od początku.

### W3C — dostępność informacji na wykresie

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) opisuje alternatywy tekstowe (1.1.1), przekazywanie znaczenia poza samym kolorem (1.4.1), reflow z wyjątkami dla treści wymagających układu dwuwymiarowego (1.4.10) i kontrast istotnych elementów graficznych (1.4.11). Praktyczny wniosek: skrót historii i tabela powinny pozostać dostępne przy zmianach wykresu. Samo ich istnienie nie stanowi audytu zgodności.

[Oregon — Accessible Data Visualizations Toolkit](https://www.oregon.gov/oha/Digital-Accessibility/Pages/Accessible-Data-Visualizations-Toolkit.aspx) dostarcza praktycznych materiałów do oceny wizualizacji. W kolejnej iteracji warto sprawdzić nowy sposób nawigacji po wykresie klawiaturą, w powiększeniu i z czytnikiem ekranu.

**Stan aplikacji:** są już tabela, tekstowe opisy, oznaczenie regresu i sterowanie wykresem klawiaturą. Pełna zgodność z WCAG nie była oceniana w tym discovery.

### Strava — roczne podsumowanie i udostępnianie fragmentu

[How Do I View My Year in Sport?](https://support.strava.com/en-us/articles/15401959-how-do-i-view-my-year-in-sport) opisuje roczne podsumowanie i udostępnianie jego kart. To analogia dla krótkiej ścieżki przez historię oraz linkowania do jej fragmentów.

**Stan aplikacji:** wynik roczny jest już mocno wyeksponowany. Hipoteza dotyczy skrótu wniosków i przejść do pełnej opowieści, a nie dodania kolejnego zestawu liczb. Wzorzec Stravy nie dowodzi potrzeby rankingów ani gamifikacji u odbiorców tej strony.

## Wnioski do sprawdzenia

1. Czytelny status publikacji drugiego etapu może ułatwić odróżnienie trwającego okresu od ostatnio opublikowanych danych. Daty pomiarów i opis punktu wyjścia już są widoczne.
2. Krótka ścieżka przez wynik, regres i wnioski może pomóc osobie, która pierwszy raz otwiera długą historię.
3. Lepsze wskazanie istniejącego objaśnienia wykresu może wystarczyć do poprawy zaufania i interpretacji danych.
4. Link do fragmentu lub karta udostępnienia powinny zachowywać okres i kontekst danych. Potrzeba udostępniania wymaga osobnego sprawdzenia.

## Ograniczenia

To research wzorców, nie badanie użytkowników ani ocena skuteczności zmiany stylu życia. Źródła nie dowodzą, że proponowane rozwiązania zwiększą liczbę powrotów na tę stronę. Brakuje wywiadów, analityki i informacji o celu publikacji autora. Szczegółowy plan walidacji znajduje się w głównym raporcie.
