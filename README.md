# Buildings and people in Natrona County's flood zones

Counts the buildings and estimates the residents in FEMA's 1% annual chance floodplain (100-year) and 0.2% zone (500-year) in Natrona County, Wyoming, which includes Casper, Mills, Evansville and Bar Nunn. A Leaflet web map shows the flood zones, every building inside them, and block groups shaded by residents at risk.

## Main results

| Result | Value |
|---|---|
| Buildings in the county (USA Structures) | 45,151 |
| Buildings in the 1% floodplain | 980 (852 homes, 50 commercial, 31 industrial) |
| Buildings in the 0.2% zone | 3,379 (2,854 homes) |
| Estimated residents in the 1% floodplain | about 1,530 (2% of 78,358 household residents) |
| Estimated residents in the 0.2% zone | about 5,950 |
| Floodplain buildings by town | Casper 585, outside any town 268, Meadow Acres 47, Brookhurst 32, Evansville 28, Mills 18 |
| Block group with the most floodplain residents | Tract 8, block group 3: about 570 (29% of its residents) |
| Schools or government buildings in the 1% floodplain | none (9 school and 5 government buildings in the 0.2% zone) |

## Data

| Data | Source | Access |
|---|---|---|
| Flood zones | FEMA National Flood Hazard Layer, via Esri Living Atlas "USA Flood Hazard Areas" | Public feature service |
| Buildings | USA Structures (FEMA, Oak Ridge National Laboratory) | Public feature service; addresses are not downloaded |
| Population, income, renting, age | Census ACS 2019 to 2023 5-year, block groups | Census API key, read from a private file outside the repo |
| Boundaries | Census TIGER/Line and cartographic boundary files 2023 | Public download |

## Run it

1. `pip install -r requirements.txt`
2. Put a Census API key in `../../../.secrets/census_key.txt` (three folders up from the notebook), or edit the `KEY` line.
3. Run `flood_exposure.ipynb`. Downloads are cached in `data/raw/`.
4. Open `index.html`; its data is in `data/data.js`.

## Method notes

- 1% floodplain: FEMA flag SFHA_TF = T (zones A, AE, AO, including floodway). 0.2% zone: zone X with the 0.2 percent annual chance subtype. Overlaps are merged so nothing counts twice.
- A building is in a zone when its center point is inside it.
- Residents: each block group's household population is spread over its residential buildings in proportion to floor area, then summed inside each zone. Group quarters are left out. This is an estimate.
- Neighborhood comparison weights block group rates by estimated floodplain residents; it describes neighborhoods, not individual households.
- FEMA maps are for insurance and planning. They do not show every place that can flood.
