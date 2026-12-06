# Annual river flood exposure

Calculate person-days of flood exposure for one year (1980-2025) across seven settlement classes.

## Run

`PROJECT` is the root of the prepared project data. `CACHE` contains the tile directories.

```sh
python -m zipfile -e Annual_flood_exposure_code.zip .
python -m pip install numpy numba
python annual_flood_exposure.py --project PROJECT --cache CACHE --tile ID192_N30_E80 --year 2020 --output exposure.csv
```

Omit `--tile` to include all tiles with a `complete.json` file. The CSV reports person-days by settlement class (0-6) and return period (10 to <50, 50 to <100 and 100 or more years).

## Prepared inputs

| File under `PROJECT` | Arrays |
| --- | --- |
| `manuscript/historical_daily_exposure_20261018/cache/high_flow.npz` | `pointers` delimit reaches. Within each reach, `return_period` (years) is sorted in ascending order and `dates` gives the corresponding days since 1980-01-01. |
| `history1980_2025/flow_grid.npz` | Grid coordinates `lat`, `lon` and flattened cell indices `ids`. |
| `history1980_2025/policy_economic_extension_20261023/source_data/spatial/TILE.npz` | Grid `shape`, flattened cell indices `ids` and settlement `ranks` by five-year epoch and cell. |
| `national2025/tiles/TILE/inputs_v2/sparse/BLOCK.npz` | `maps` gives depth (m) at return periods of 10, 20, 50, 75, 100, 200 and 500 years. |
| `national2025/tiles/TILE/inputs_v2/overlap/BLOCK.npz` | `ids` and `fractions` identify overlapping settlement cells and their share of each depth pixel. |
| `national2025_channel/mapping/TILE__BLOCK.npz` | `lat` and `lon` of the channel matched to each depth pixel. |

Each `CACHE/TILE/native/BLOCK_CHUNK.npz` contains depth-pixel indices `ix` and `population` (people per pixel) for ten five-year epochs from 1980 to 2025.
