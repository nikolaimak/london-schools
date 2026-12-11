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

The public [Times tables](https://www.thetimes.com/best-schools-league-table)
are embedded from `https://dlv.tnl-parent-power.gcpp.io/2027`. The snapshot
reads the full tables, not just the landing page's top ten:

- Greater London state secondary (`filterId=125`), independent (`135`) and
  state primary (`145`) tables.
- National specialist tables for state and independent IB, state schools with
  no/new sixth forms, independent schools without sixth forms, sixth-form
  colleges, and small primary schools, restricted to London.

The regional source tables contain 89, 63 and 369 rows respectively.
Merchant Taylors' School (Northwood), Holy Rood (Watford) and Queenborough
are excluded because their register locations are outside London. The London
Oratory School appears in both primary and secondary tables but has one marker
and both phase memberships. Including the specialist tables, the snapshot has
537 distinct London schools and 547 ranking memberships.

Each school retains its table memberships, ranks (including ties), and
table-specific exam results. A national rank is within its named table, not a
rank shared between sectors or the Oxbridge Top 80.

Times school profiles require sign-in. Alternative school details come from
DfE-derived school-register snapshots:

- [2026 performance/register extract](https://github.com/ivanlai/Plotly-App-UK-houseprices/blob/22c850afab4167afb953fd8742fc0fdc1c6695ee/appData/schools_top_500.csv).
- [9 November 2023 GIAS extract](https://github.com/synesthesia/ukeduabsence/blob/9713ef7cd5de43c89d9045581c9921beab55b341/misc/edubasealldata20231109.csv),
  originally from [Get Information about Schools](https://get-information-schools.service.gov.uk/Downloads)
  under the Open Government Licence.

Snapshot dates and detail-source links are recorded per school. Older
addresses and age ranges may have changed; missing fees and entry requirements
are not inferred. London means London boroughs, not simply the postal town or
postcode area. Existing schools outside London are retained, but do not gain
Times membership from this import.

To refresh, read every row of each source table and match it to the school
register by URN, reviewing name/location differences and renamed schools.
Deduplicate by URN while retaining all rankings and phase memberships. Set
`existingName` to the exact original map name for verified overlaps (including
abbreviations such as NLCS and UCS Hampstead). Do not merge unrelated schools
just because their names are similar, or replace the original Oxbridge fields
with Times ranks. Update the edition, retrieval date, source counts and detail
dates with the snapshot.

The page defaults to secondary schools. Phase, gender, type, Times, Oxbridge
and free-only filters intersect, and old saved filters default to secondary
when no phase was previously stored.
