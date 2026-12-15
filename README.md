# Drogi Życia w Polsce 1950–2024 (Life Path numbers in Poland)

Open dataset: numerology Life Path numbers for every calendar date from 1 January 1950 to 31 December 2024, weighted by annual live births in Poland (Statistics Poland, GUS). 1,350 rows, CSV, CC BY 4.0.

**Zbiór danych:** numerologiczne Drogi Życia dla każdej daty od 1.01.1950 do 31.12.2024, ważone roczną liczbą urodzeń żywych w Polsce według GUS. 1350 wierszy, CSV, licencja CC BY 4.0.

- Dataset page and method (PL): https://drogowskazduszy.pl/dane/drogi-zycia-w-polsce
- DOI (Zenodo): https://doi.org/10.5281/zenodo.24553228
- Also on Kaggle and Hugging Face (identical files).

## Columns / Kolumny

| column | meaning |
|---|---|
| `rok` | birth year / rok urodzenia |
| `urodzenia_zywe_gus` | live births in Poland that year (GUS) / urodzenia żywe |
| `typ` | `droga_zycia` (Life Path) or `dlug_karmiczny` (karmic debt 13, 14, 16, 19, 26) |
| `wartosc` | Life Path 1–9, 11, 22, 33, 44 or karmic debt number |
| `liczba_dat` | number of calendar dates that year with this value |
| `odsetek_dat_proc` | share of dates, % (unweighted) |
| `szacowana_liczba_urodzen` | estimated births with this value (each date of a year has equal weight) |

## Method / Metoda

Life Path = sum of all digits of the date (day + month + year), reduced to 1–9; master numbers 11, 22, 33 and 44 are kept. Weights: live births by year (GUS Demographic Yearbook 2025 and Local Data Bank). Seasonality of births within a year is not modelled. Numbers are births, not people alive today. No personal data is used: only calendar dates.

Numerology is not a science; the dataset shows date arithmetic.

## Citation / Cytowanie

Drogowskaz Duszy (2026). *Drogi Życia w Polsce* [dataset]. Zenodo. https://doi.org/10.5281/zenodo.24553228

## License

CC BY 4.0. See `LICENSE`.
