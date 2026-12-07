# Codebook: processed data

This folder holds the clean files of the project *Who Is Leaving the Periphery? Population change and age structure between the last two censuses in Hungary, Georgia, Nepal, Greece and Czechia*. All of them are produced by the notebook `preparation/prep_data.ipynb` from the raw downloads in `data/raw/`. Do not edit them by hand; re-run the notebook instead.

| File | What it is |
|---|---|
| `HU-GE-NE-GR-CZ_census.csv` | Census population by region, 5-year age group and sex, at the last two censuses of each country, with derived features |
| `HU-GE-NE-GR-CZ_map.geojson` | Simplified region borders of the five countries, to draw the census data on a map |
| `final/HU-GR-CZ_census.csv`, `final/HU-GR-CZ_map.geojson` | Subset of the two files above with only Hungary, Greece and Czechia, for the final project (section 4) |
| `midterm/HU-GE-NE_census.csv`, `midterm/HU-GE-NE_map.geojson` | Subset with only Hungary, Georgia and Nepal, for the midterm project (section 5) |
| `codebook.md` | This file |

---

## 1. `HU-GE-NE-GR-CZ_census.csv`

**Format:** comma-separated, UTF-8 (Hungarian, Greek and Czech accents are kept), header in the first row, empty cell = missing value (NA), decimals with a dot, numbers at full precision.

**Size:** 4 288 rows × 29 columns.

**One row = one country × region × age group × sex.** Every region has exactly 32 rows (16 age groups × 2 sexes).

| Country | Regions | Unit | Rows | Previous census | Latest census | Years between ($t$) |
|---|---|---|---|---|---|---|
| Hungary | 20 | 19 counties (*vármegye*) + Budapest | 640 | 2011 | 2022 | 11 |
| Georgia | 11 + Abkhazia | regions (*mkhare*), incl. Tbilisi and Adjara AR | 384 | 2014 | 2024 | 10 |
| Nepal | 75 | districts (*jilla*) | 2 400 | 2011 | 2021 | 10 |
| Greece | 13 | regions (*periferies*, NUTS 2), incl. Attica | 416 | 2011 | 2021 | 10 |
| Czechia | 14 | regions (*kraje*, NUTS 3), incl. Prague | 448 | 2011 | 2021 | 10 |

### Sources

| Country | Census | Source |
|---|---|---|
| Hungary | 2011, 2022 | KSH (Hungarian Central Statistical Office), table WBS002 |
| Georgia | 2014, 2024 | Geostat (National Statistics Office of Georgia), population by region, age and sex |
| Nepal | 2011 | NSO (National Statistics Office, formerly CBS), district profiles, Table 2.2 |
| Nepal | 2021 | NSO, *National Population and Housing Census 2021, National Report*, Vol. 01, Table 18 |
| Greece | 2011, 2021 | ELSTAT (Hellenic Statistical Authority), via the Eurostat Census Hub (2011: hypercube HC55; 2021: table HC02) |
| Czechia | 2011, 2021 | ČSÚ (Czech Statistical Office), via Eurostat (2011: dataset `cens_11ag_r3`; 2021: Census Hub table HC02) |

Population = usually resident population, as published by each statistics office.

### Columns

#### Identifiers and labels

| Column | Type | Description | Values / example |
|---|---|---|---|
| `Country` | text | Country | `Hungary`, `Georgia`, `Nepal`, `Greece`, `Czechia` |
| `Region` | text | Region name in the statistics office's spelling (Greece and Czechia: English name) | `Győr-Moson-Sopron`, `Adjara AR`, `Kathmandu`, `Central Macedonia`, `South Moravia` |
| `Map_key` | text | The region's name exactly as in the map file; join key to `HU-GE-NE-GR-CZ_map.geojson` together with `Country` | `Gyor Moson Sopron`, `Adjara`, `Kathmandu`, `Kentriki Makedonia`, `Jihomoravský kraj` |
| `Age_group` | text | 5-year age group; the oldest group is open | `0-4`, `5-9`, …, `70-74`, `75+` |
| `Sex` | text | Sex | `Male`, `Female` |
| `Age_order` | integer | Sort number of the age group (sort by this, not by `Age_group`) | `1` (0-4) … `16` (75+) |
| `Age_band` | text | Broad age band | `0-14`, `15-64`, `65+` |
| `Capital_city` | text | The region is the capital city | `Yes` for Budapest, Tbilisi, Kathmandu, Attica, Prague; else `No` |
| `Capital_area` | text | The region belongs to the wider capital area | `Yes` for Budapest, Pest, Tbilisi, Kathmandu, Lalitpur, Bhaktapur, Attica, Prague, Central Bohemia; else `No` |
| `Province` | text | Nepal only: province of the district; empty for the other countries | `Koshi`, `Madhesh`, `Bagmati`, `Gandaki`, `Lumbini`, `Karnali`, `Sudur Paschim` |

#### Population (persons)

| Column | Type | Description |
|---|---|---|
| `2011` | integer | Population at the 2011 census (Hungary, Nepal, Greece, Czechia) |
| `2014` | integer | Population at the 2014 census (Georgia) |
| `2021` | integer | Population at the 2021 census (Nepal, Greece, Czechia) |
| `2022` | integer | Population at the 2022 census (Hungary) |
| `2024` | integer | Population at the 2024 census (Georgia) |
| `Year_prev`, `Year_latest` | integer | The country's previous and latest census year |
| `t_years` | integer | Years between the two censuses (`Year_latest` − `Year_prev`) |
| `Previous` | integer | The row's population at the previous census (the same as the matching year column) |
| `Latest` | integer | The row's population at the latest census (the same as the matching year column) |

Each country fills only its own two year columns; the other three are empty. `Previous` and `Latest` hold the same values in the same columns for all countries, so they are the easiest to use.

#### Features

Every feature describes **one row**. $P^{prev}$ and $P^{latest}$ = the row's `Previous` and `Latest`; $P_R$ = the total of the row's region; $P_C$ = the total of the row's country; $t$ = `t_years`.

| Column | Unit | Formula | Meaning | Can be summed? |
|---|---|---|---|---|
| `Abs_change` | persons | $P^{latest} - P^{prev}$ | change in the number of people | Yes: sums to the region or country change |
| `Annual_change_pct` | % per year | $\left(\left(P^{latest} / P^{prev}\right)^{1/t} - 1\right) \times 100$ | average yearly growth of this age-sex group | No: **never sum or average** |
| `Share_of_region_prev_pct` | % | $P^{prev} / P_R^{prev} \times 100$ | share of the region's population in this age-sex group (age structure of the region) | Yes: a region's 32 rows sum to 100 |
| `Share_of_region_latest_pct` | % | $P^{latest} / P_R^{latest} \times 100$ | the same at the latest census | Yes: sums to 100 per region |
| `Share_of_region_change_pp` | percentage points | latest share − previous share | change of the region share | Yes: sums to 0 per region |
| `Share_of_country_prev_pct` | % | $P^{prev} / P_C^{prev} \times 100$ | share of the whole country's population living in this region and in this age-sex group | Yes: a country's rows sum to 100 |
| `Share_of_country_latest_pct` | % | $P^{latest} / P_C^{latest} \times 100$ | the same at the latest census | Yes: sums to 100 per country |
| `Share_of_country_change_pp` | percentage points | latest share − previous share | change of the country share | Yes: sums to 0 per country |
| `Contribution_pp` | percentage points | $(P^{latest} - P^{prev}) / P_R^{prev} \times 100$ | how much this age-sex group added to (or took from) its region's total % change | Yes: a region's 32 rows sum to the region's total % change |

Examples of summing correctly: a region's share of its country = the sum of its 32 `Share_of_country_…` rows; a region's share aged 65+ = the sum of `Share_of_region_…` over the rows with `Age_band` = `65+`.

### Missing values

| Where | Why |
|---|---|
| The three year columns that do not belong to the row's country | that country had no census in those years |
| All population and feature columns of **Abkhazia** (Georgia) | not covered by either Georgian census; the 32 rows exist so the region can be shown as "no data" |
| `Province` for Hungary, Georgia, Greece and Czechia | provinces exist only for Nepal |

### Things to know

- **Nepal's 75 districts:** two districts were split after 2011 (Nawalparasi into East and West, Rukum into East and West). Their 2021 halves were **added back together** so both censuses use the same 75 districts. Province of the merged districts = that of the larger half in 2021: Nawalparasi → Lumbini, Rukum → Karnali.
- **Greece's 13 regions:** the 2011 data use the NUTS 2010 codes and the 2021 data the NUTS 2016 codes; the regions' borders are the same, so the 2011 codes were renamed. **Mount Athos** (about 1 700 men) is counted in Central Macedonia in both censuses (in 2011 the source already did this; in 2021 it was published separately and was added). Attica is both the capital city and the capital area, because Athens has no unit of its own at this level.
- **Czechia's 14 regions:** the NUTS 3 codes and borders are the same in both censuses. In **2011**, 35 627 people (0.34 %; 0.23–0.50 % per region) did not state their age; they are in the published totals but in no age group. They were **distributed over the 21 published age groups of their region and sex in proportion to each group's size** (whole persons, largest-remainder rounding), before the groups were collapsed to 16. Every 2011 region and sex therefore adds up exactly to the published total; each age group is about 0.3 % larger than published. 2021 needed no such step.
- **Top age group 75+:** Nepal's 2011 tables stop at 75+, so all countries were collapsed to 75+ (the other sources go higher).
- **Different census years:** the countries' censuses are 10–11 years apart and not in the same years; `Annual_change_pct` makes the growth comparable per year.
- **Tskhinvali (South Ossetia)** was not covered by the Georgian censuses either; it has no region of its own on the map and no rows.
- **Totals check:** for each country and census, the sum of all rows equals the official national total: Hungary 9 937 628 (2011) and 9 603 634 (2022); Georgia 3 713 804 (2014) and 3 929 581 (2024); Nepal 26 494 504 (2011) and 29 164 578 (2021); Greece 10 816 286 (2011); Czechia 10 436 560 (2011) and 10 524 167 (2021). **Exception: Greece 2021** adds up to 10 482 500, 13 persons more than the official 10 482 487, because the published age × sex cells are not exactly additive (most likely confidentiality adjustment). Region totals may differ from ELSTAT's published region totals by up to about 20 persons.

---

## 2. `HU-GE-NE-GR-CZ_map.geojson`

**Format:** GeoJSON, coordinates in longitude/latitude (WGS 84, EPSG:4326) with 5 decimals.

**Size:** 134 shapes, about 710 KB.

| Column | Description |
|---|---|
| `Country` | `Hungary`, `Georgia`, `Nepal`, `Greece`, `Czechia` |
| `Map_key` | Region name; matches `Map_key` in the census file |
| `geometry` | Region border (polygon) |

| Country | Shapes | Source |
|---|---|---|
| Hungary | 20 | HDX, Hungary subnational administrative boundaries (COD-AB), level 1 |
| Georgia | 12 (incl. Abkhazia) | geoBoundaries, Georgia ADM1 |
| Nepal | 75 | HDX, Nepal subnational administrative boundaries (COD-AB, Survey Department of Nepal), level 2; the split halves of Nawalparasi and Rukum merged into one shape each |
| Greece | 13 | simplemaps.com, Greece administrative regions; Mount Athos merged into Central Macedonia |
| Czechia | 14 | ČSÚ, regions (*kraje*, NUTS 3) from the RÚIAN register, state of 1 July 2026; converted from the Czech national grid (EPSG:5514) to longitude/latitude |

**Simplified:** the borders were simplified to about 500 m precision, so the file is small enough for a dashboard. Neighbouring regions still share their borders exactly (no gaps or overlaps). Do not use the shapes for area measurements.

---

## 3. Using the two files together (e.g. in Tableau)

Connect to the map file as a spatial file and to the census file as a text file, and link them on **`Country` = `Country`** and **`Map_key` = `Map_key`**. Every one of the 134 regions appears in both files exactly once (the census file has 32 rows per region).

Credit the sources in any visualisation, e.g. *"Source: KSH census 2011, 2022; Geostat census 2014, 2024; NSO Nepal census 2011, 2021; ELSTAT census 2011, 2021 (Eurostat Census Hub); ČSÚ census 2011, 2021 (Eurostat). Boundaries: HDX COD-AB, geoBoundaries, simplemaps.com, ČSÚ."*

---

## 4. The final project: `final/HU-GR-CZ_census.csv` and `final/HU-GR-CZ_map.geojson`

The same two files with only **Hungary (20 regions), Greece (13 regions) and Czechia (14 regions)**: 1 504 rows (Hungary 640, Greece 416, Czechia 448) and 47 shapes. They are written by the notebook (Step 34) from the full files, and everything in sections 1–3 applies to them.

- **Values are unchanged.** Every feature is calculated within one region or one country (`Share_of_country_…` refers to the row's own country), so leaving out Georgia and Nepal changes no value. Each country's `Share_of_country_…` rows still add up to 100.
- **Same 29 columns** as the full table, so a workbook can switch between the files. The columns `2014` and `2024` (Georgia's census years) and `Province` (Nepal only) are therefore empty.
- **Join** on `Country` + `Map_key`, as for the full files; all 47 regions appear in both files exactly once.
- Credit: *"Source: KSH census 2011, 2022; ELSTAT census 2011, 2021 (Eurostat Census Hub); ČSÚ census 2011, 2021 (Eurostat). Boundaries: HDX COD-AB, simplemaps.com, ČSÚ."*

---

## 5. The midterm project: `midterm/HU-GE-NE_census.csv` and `midterm/HU-GE-NE_map.geojson`

The same two files with **Hungary, Georgia and Nepal** only: 3 424 rows (Hungary 640, Georgia 384 incl. Abkhazia, Nepal 2 400) and 107 shapes. These are the files the midterm Tableau workbooks were built on. The notebook writes them again in Step 34, and they are identical to the midterm versions, because adding Greece and Czechia changed no value for the other countries. Everything in sections 1–3 applies to them; `Map_key` and the join work the same way.
