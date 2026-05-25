# Data

This folder holds the datasets used by the HDB Resale Price Predictor. The
data files themselves are **not** tracked in git (see [.gitignore](../.gitignore))
because they are too large and because the canonical source is the public
data.gov.sg portal — anyone reproducing the project should download a fresh
copy from there.

## Files (expected)

| File | Source | Description |
| --- | --- | --- |
| `hdb_resale.csv` | data.gov.sg — *Resale Flat Prices* | One row per HDB resale transaction. Used as the primary modelling dataset. |

### `hdb_resale.csv`

- **Source:** [data.gov.sg — Resale Flat Prices](https://data.gov.sg/datasets?query=resale+flat+prices)
  (search for the latest "Resale Flat Prices" dataset; download as CSV).
- **Granularity:** one row per transaction.
- **Expected columns** (current dataset version; may vary slightly between
  releases):
  - `month` — transaction year-month (e.g. `2024-03`)
  - `town` — HDB town (e.g. `ANG MO KIO`)
  - `flat_type` — e.g. `3 ROOM`, `4 ROOM`, `EXECUTIVE`
  - `block` — block number
  - `street_name` — street the block sits on
  - `storey_range` — band, e.g. `04 TO 06`
  - `floor_area_sqm` — floor area in square metres
  - `flat_model` — e.g. `Improved`, `Maisonette`
  - `lease_commence_date` — year the lease started
  - `remaining_lease` — remaining lease at time of sale
  - `resale_price` — sale price in SGD (the target variable)

## Future / planned data

These will be added as the project progresses:

- **MRT station locations** — derived from the OneMap API or LTA DataMall;
  used to compute distance-to-nearest-MRT features.
- **School locations** — primary and secondary school addresses geocoded via
  OneMap.
- **Amenity locations** — supermarkets, hawker centres, parks, etc., to compute
  amenity-density features.

## How to refresh

1. Visit data.gov.sg and download the latest CSV of resale flat prices.
2. Save it to this folder as `hdb_resale.csv` (overwriting any existing copy).
3. Re-run the exploration notebook to confirm the schema hasn't changed; if
   columns have been added or renamed, update `src/` accordingly.

## Why this folder is gitignored

CSV / Parquet / Excel files in this folder are ignored by git to keep the repo
lean and to avoid committing data that has its own canonical source. The one
exception is this `README.md`, which is force-included so anyone cloning the
repo knows what data to fetch.
