# Drogi Życia w Polsce 1950–2024 (Life Path numbers in Poland)

Open dataset: numerology Life Path numbers for every calendar date from 1 January 1950 to 31 December 2024, weighted by annual live births in Poland (Statistics Poland, GUS). 1,350 rows, CSV, CC BY 4.0.

**Zbiór danych:** numerologiczne Drogi Życia dla każdej daty od 1.01.1950 do 31.12.2024, ważone roczną liczbą urodzeń żywych w Polsce według GUS. 1350 wierszy, CSV, licencja CC BY 4.0.

- Dataset page and method (PL): https://drogowskazduszy.pl/dane/drogi-zycia-w-polsce
- DOI (Zenodo): https://doi.org/10.5281/zenodo.24553228
- The 1950–2024 file is also on Kaggle and Hugging Face (identical copies).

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

## 2027 day by day / Rok 2027 dzień po dniu

`rok-2027-dzien-po-dniu.csv`: Life Path and karmic debt for each of the 365 dates of 2027 (365 rows; columns `data`, `suma_cyfr`, `droga_zycia`, `dlug_karmiczny`). These are shares of dates, not births. Life Path 4 occurs on only 5 dates (1 Jan, 10 Jan, 29 Sep, 1 Oct, 10 Oct); 5 and 7 are the most frequent (42 dates each). Karmic debt: 67 dates (13, 14, 16, 19), 82 with 26. Page with calendar (PL): https://drogowskazduszy.pl/dane/rok-2027

**Plik 2027:** Droga Życia i dług karmiczny każdej z 365 dat 2027 roku. To udziały dni, nie urodzeń. Czwórka wypada tylko 5 razy, 5 i 7 po 42 razy; dług karmiczny 67 dni (z sumą 26: 82).

## Method / Metoda

Life Path = sum of all digits of the date (day + month + year), reduced to 1–9; master numbers 11, 22, 33 and 44 are kept. Weights: live births by year (GUS Demographic Yearbook 2025 and Local Data Bank). Seasonality of births within a year is not modelled. Numbers are births, not people alive today. No personal data is used: only calendar dates.

Numerology is not a science; the dataset shows date arithmetic.

## Citation / Cytowanie

Drogowskaz Duszy (2026). *Drogi Życia w Polsce* [dataset]. Zenodo. https://doi.org/10.5281/zenodo.24553228

## License

CC BY 4.0. See `LICENSE`.
