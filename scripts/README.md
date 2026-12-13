# Price Data Pipeline

Scripts to calculate median house prices per MSOA from Land Registry Price Paid data.

## Prerequisites
- Python 3.10+
- `requests` (for postcodes.io API)
- ~200MB disk for raw CSV data

## Pipeline

1. **01_download_data.sh** — Downloads Land Registry Price Paid CSVs (pp-2025.csv, pp-2026.csv)
2. **02_filter_london.py** — Filters to London postcodes only
3. **03_postcode_to_msoa.py** — Maps postcodes to MSOAs via postcodes.io bulk API
4. **04_aggregate_msoa.py** — Calculates median price + sales count per MSOA

## Output
- `london-msoa-prices.json` — 1181 MSOAs with median price and sales count

## Data Source
[Land Registry Price Paid Data](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads) — every residential property sale in England & Wales, updated monthly.

## To refresh
```bash
cd scripts
bash 01_download_data.sh
python3 02_filter_london.py
python3 03_postcode_to_msoa.py  # ~10 min (postcodes.io API)
python3 04_aggregate_msoa.py
```
Then copy the output JSON into index.html.

## School list data

`../times-schools.js` contains the Sunday Times Parent Power **2027** snapshot,
retrieved on **11 December 2026**. It is loaded as a local script, so the map
does not depend on scraping the Times at runtime.

The map adds only London schools in the national top 100 of the
[Times combined state and independent secondary table](https://www.thetimes.com/best-schools-league-table).
The `timesCombinedRanks` mapping in `../index.html` records their original
national ranks, including ties. It was checked against the full public table
embedded at `https://dlv.tnl-parent-power.gcpp.io/2027`. It contains 46 London
schools; the top 50 filter uses the same national ranks, not a London-only
re-ranking. Merchant Taylors' School, Northwood is outside London despite its
Times location label and is excluded.

The original Times data file also retains other regional and specialist rows
for reference, but they are not added to the map unless the school appears in
the combined national top 100. Qualifying schools retain their other table
memberships, ranks and exam results in their popups. A national sector rank is
within its named table and is distinct from the combined rank and Oxbridge Top
80 rank.

Times school profiles require sign-in. Alternative school details come from
DfE-derived school-register snapshots:

- [2026 performance/register extract](https://github.com/ivanlai/Plotly-App-UK-houseprices/blob/22c850afab4167afb953fd8742fc0fdc1c6695ee/appData/schools_top_500.csv).
- [9 November 2023 GIAS extract](https://github.com/synesthesia/ukeduabsence/blob/9713ef7cd5de43c89d9045581c9921beab55b341/misc/edubasealldata20231109.csv),
  originally from [Get Information about Schools](https://get-information-schools.service.gov.uk/Downloads)
  under the Open Government Licence.

Snapshot dates and detail-source links are recorded per school. Older
addresses and age ranges may have changed; missing fees and entry requirements
are not inferred. London means London boroughs, not simply the postal town or
postcode area. Schools from the existing lists remain on the map only if
located in London.

To refresh, read the complete combined table through the national top 100,
including ties, and match the London schools to the school register by URN,
reviewing name/location differences and renamed schools. Update
`timesCombinedRanks` to the new combined national ranks. Deduplicate by URN
while retaining the applicable detailed rankings. Set
`existingName` to the exact original map name for verified overlaps (including
abbreviations such as NLCS and UCS Hampstead). Do not merge unrelated schools
just because their names are similar, or replace the original Oxbridge fields
with Times ranks. Update the edition, retrieval date, source counts and detail
dates with the snapshot.

Gender, type, Times top 100, Times top 50, Oxbridge and free-only filters
intersect. Times top 50 works independently of the Times top 100 toggle. Older
saved filters remain usable.
