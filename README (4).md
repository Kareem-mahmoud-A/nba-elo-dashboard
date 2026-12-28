# NBA Elo board

A black-canvas, terminal-style board on the FiveThirtyEight NBA Elo data. Header strip with the
source trail, the season range and the lime/pink legend, then eight outlined tiles (franchises,
games, seasons, titles, average Elo, top Elo, best win %, average points). Below: titles by
franchise (vertical bars with value labels), every franchise's career win % sorted high to low
with bars above .500 in lime and below in pink, Elo versus the league average as diverging bars,
a franchise ledger table, and peak Elo as ranked bars with the values inside. Era switch top
right (ALL / 1946-79 / 1980-99 / 2000-16) recomputes every panel; deep link `?era=`.

## Data

- **Source:** FiveThirtyEight, `nba-elo/nbaallelo.csv` — <https://github.com/fivethirtyeight/data/tree/master/nba-elo>
- **Licence:** CC BY 4.0. FiveThirtyEight built the ratings from Basketball-Reference game logs.
- **Retrieved:** 28 December 2026. Raw file in `raw/nbaallelo.csv`.
- **Method:** season Elo = the franchise's rating after its last game of that season; win % = wins /
  games in that season; champion = the higher score in the season's last playoff game; titles count
  those champions. Games before 1947 and non-NBA rows are excluded.

## Build

`python3 build.py` -> `index.html` (single file, data embedded, no network at view time).

## Checks run

`python3 test.py` recomputes from raw/nbaallelo.csv and compares with the rendered DOM for all
four eras: 8 tiles, the wall bar count, 20 diverging bars, 11 ledger rows (with Lakers wins and
titles checked against the raw playoff results), 10 peak-Elo bars, plus horizontal-overflow checks
at 1440x900 and 390x844. 55 assertions, 0 failures.
