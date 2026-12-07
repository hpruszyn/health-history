# Droga do formy

Dwujęzyczna, statyczna opowieść Huberta o zmianie nawyków — zaprojektowana jako długowieczny raport, a nie blog fitnessowy.

## Lokalnie

```sh
pnpm install
pnpm dev
```

Walidacja produkcyjna:

```sh
pnpm check
pnpm build
```

## Dane raportu

Publiczny zestaw danych znajduje się w `public/data/journey-2025-2026.json`. To wersjonowany, statyczny snapshot zatwierdzonych pomiarów; strona nie łączy się z prywatną bazą danych.

Raport etapu 1 obejmuje pełny rok: **1 grudnia 2025 – 30 listopada 2026** (365 dni kalendarzowych, włącznie z obiema datami). Zawiera 321 rzeczywistych pomiarów z 321 różnych dni; 44 dni nie mają wpisu. Wykres łączy zapisane punkty na rzeczywistej osi czasu. Średnia krocząca uwzględnia dostępne pomiary z ostatnich 7 dni kalendarzowych, bez uzupełniania luk.

Wynik końcowy: **108 → 90 kg, −18 kg, BMI 29,3 → 24,4**. To pomiar z 30 listopada, nie minimum 89,5 kg z 24 listopada. Pierwsze prawidłowe BMI: 26 września. Wakacyjny wzrost 94,7 → 98,9 kg pozostaje częścią raportu.

Punkt odniesienia dla etapu 2 (1.12.2026–30.11.2027) to ostatnie pomiary sprzed startu: masa 90 kg i tłuszcz 24,6% z 30 listopada, pas 97 cm z 23 listopada oraz wyciskanie 61 kg × 8 z 26 października. Nie są to wyniki etapu drugiego. Reguły celów zachowują datę źródłowego profilu.

Snapshot etapu 1 pozostaje zamknięty. Kolejne dane etapu 2 należy publikować osobno, bez zmieniania wyniku pierwszego roku i bez wystawiania prywatnej bazy Supabase. Obie wersje językowe udostępniają kompletną tabelę pomiarów i pobieranie publicznego JSON. Strona celowo nie używa fotografii.

## Publikacja

Workflow `.github/workflows/deploy.yml` buduje stronę Astro i publikuje katalog `dist` w GitHub Pages po każdym pushu do `main`.
