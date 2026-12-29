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
- **Retrieved:** 28 December 2026. Raw file in `raw/nbaallelo.csv` (not committed in this repository).
- **Method:** season Elo = the franchise's rating after its last game of that season; win % = wins /
  games in that season; champion = the higher score in the season's last playoff game; titles count
  those champions. Games before 1947 and non-NBA rows are excluded.

## Build

`index.html` is the published output: a single file with the data embedded, no network at view time.
The generator and the verification script that produced it are not in this repository, so the page
cannot be rebuilt and the assertion count recorded when it was built cannot be reproduced here.
