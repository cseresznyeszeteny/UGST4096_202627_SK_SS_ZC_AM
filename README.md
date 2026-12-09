# Who Is Leaving the Periphery?

**Population change and age structure between the last two censuses in Hungary, Georgia, Nepal, Greece and Czechia**

*UGST4096 Data Visualization · Fall 2026 · Central European University, Vienna, Austria*

This project compares five countries that are at different stages of the demographic transition. Hungary is shrinking and ageing, Georgia is shaped by emigration and the pull of Tbilisi, Nepal is still young and growing while people move from the hills to the plains and the Kathmandu Valley, and Greece lost population in every mainland region between 2011 and 2021, while Attica held almost steady and the South Aegean islands grew. Czechia grew slightly over the same decade, almost entirely around its capital: the Central Bohemian Region surrounding Prague grew by about 10 %, while eight of the fourteen regions shrank. For each country it looks at where the population grew or shrank between the last two censuses, how much of the growth went to the capital region, and how the age structure differs.

The repository contains the raw census and boundary downloads, one Python notebook that turns them into clean files for visualisation, the documentation of those files, and the visualisations of the midterm and final projects (Tableau, Python and Vega).

## Team

| Part | Countries | Team |
|---|---|---|
| **Midterm** | Hungary, Georgia, Nepal | Shiwam KC (Nepal), Sandro Siebenkees (Georgia), Zeteny Cseresznyes (Hungary) |
| **Final** | Hungary, Greece, Czechia | Afroditi Moirasgenti (Greece), Adam Penkava (Czechia), Zeteny Cseresznyes (Hungary) |

## Countries and regions

The regional units were chosen so that they have roughly the same *population size*, not the same administrative level. This keeps the maps comparable across countries.

| Country | Censuses | Years between | Unit | Units |
|---|---|---|---|---|
| Hungary | 2011, 2022 | 11 | 19 counties (*vármegye*) + Budapest | 20 |
| Georgia | 2014, 2024 | 10 | regions (*mkhare*), incl. Tbilisi and Adjara AR | 11 (+ Abkhazia, no data) |
| Nepal | 2011, 2021 | 10 | districts (*jilla*) | 75 |
| Greece | 2011, 2021 | 10 | regions (*periferies*, NUTS 2), incl. Attica; Mount Athos counted in Central Macedonia | 13 |
| Czechia | 2011, 2021 | 10 | regions (*kraje*, NUTS 3), incl. the capital Prague | 14 |

## Repository contents

```
├── README.md                this file
├── appendix.md              detailed reference: file inventory, checks, age-group and name mappings, unit lists
├── preparation/
│   └── prep_data.ipynb      data preparation notebook (raw -> processed)
├── data/
│   ├── raw/                 original downloads (contents unchanged, files renamed), one folder per country
│   │   ├── README.md        what each file is, where it came from and which notebook step reads it
│   │   ├── hungary/         census_… (KSH), boundaries_… (HDX COD-AB)
│   │   ├── georgia/         census_… (Geostat, 2014 and 2024), boundaries_… (geoBoundaries)
│   │   ├── nepal/           census_… (NSO: 75 district workbooks for 2011, PDF report for 2021), boundaries_… (HDX COD-AB)
│   │   ├── greece/          census_… (Eurostat Census Hub, 2011 and 2021), boundaries_… (simplemaps); not_used/ holds a rejected boundary file
│   │   └── czechia/         census_… (Eurostat, 2011 and 2021), boundaries_… (ČSÚ)
│   └── processed/           written by the notebook
│       ├── codebook.md                      column-by-column description of the files
│       ├── HU-GE-NE-GR-CZ_census.csv        all five countries
│       ├── HU-GE-NE-GR-CZ_map.geojson
│       ├── final/                           final project: Hungary, Greece, Czechia
│       │   ├── HU-GR-CZ_census.csv
│       │   └── HU-GR-CZ_map.geojson
│       └── midterm/                         midterm project: Hungary, Georgia, Nepal
│           ├── HU-GE-NE_census.csv
│           └── HU-GE-NE_map.geojson
└── visualizations/          the visualisations; files named datavisu_<project>_visu_… (visualisation) or …_code_… (code)
    ├── midterm/             midterm project (Hungary, Georgia, Nepal), one folder per team member's country
    │   ├── hungary/         datavisu_mt_visu_Cseresznyes.twbx (Tableau)
    │   ├── georgia/         datavisu_mt_visu_Siebenkees.twbx (Tableau), datavisu_mt_code_Siebenkees.ipynb and its output GE-NE_cohorts.csv
    │   └── nepal/           datavisu_mt_visu_KC.twbx (Tableau)
    └── final/               final project (Hungary, Greece, Czechia), one folder per tool
        ├── handouts/
        │   ├── datavisu_final_visu_handout_1.pdf           Tableau bar chart, with QR codes (A4)
        │   ├── datavisu_final_visu_handout_2.pdf           the three cartograms (A4)
        │   └── datavisu_final_visu_handout.pdf             both on A4 landscape for printing: [1 | 2], then [2 | 1];
        │                                                   print double-sided, flip on long edge, cut in half
        ├── python/
        │   ├── datavisu_final_code_cartograms.ipynb        area cartograms of the three countries
        │   └── output/
        │       ├── datavisu_final_visu_cartogram_hungary.png   (also _greece, _czechia; 16:9, 300 dpi)
        │       └── datavisu_final_visu_cartograms.html         click through the three cartograms
        ├── vega/
        │   ├── datavisu_final_visu_age_change.html             interactive chart: change by age group and region
        │   ├── datavisu_final_visu_age_change_colorblind.html  the same with colour-blind-friendly colours
        │   └── datavisu_final_code_age_change_spec.txt         its Vega spec (also _colorblind_spec.txt)
        └── tableau/
            ├── datavisu_final_visu_story.twbx                  Tableau workbook: data story, country dashboards, handout pages
            └── datavisu_final_visu_story_simple.twbx           the same without the handout pages and images
```

## Data sources

| Country | Census data | Boundaries |
|---|---|---|
| Hungary | KSH (Hungarian Central Statistical Office), table WBS002 *A népesség neme, életkora vármegyénként* | HDX, Hungary COD-AB, level 1 |
| Georgia | Geostat (National Statistics Office of Georgia), population by region, age and sex, 2014 and 2024 | geoBoundaries, Georgia ADM1 |
| Nepal | NSO: 2011 district profiles (Table 2.2); *National Population and Housing Census 2021, National Report*, Vol. 01, Table 18 | HDX, Nepal COD-AB (Survey Department of Nepal), level 2 |
| Greece | ELSTAT (Hellenic Statistical Authority) via the Eurostat Census Hub: 2011 hypercube HC55 and 2021 table HC02, population by NUTS region, age and sex | simplemaps.com, Greece administrative regions |
| Czechia | ČSÚ (Czech Statistical Office) via Eurostat: 2011 dataset `cens_11ag_r3` and 2021 Census Hub table HC02, population by NUTS 3 region, age and sex | ČSÚ, regions (*kraje*, NUTS 3) from the RÚIAN register |

Population is the usually resident population as published by each statistics office. Growth rates and shares are calculated from the census counts; no published rates are used. The Nepal files are offline copies, because the NSO servers were down at download time.

### Where to get the data

| File(s) in `data/raw/` | Provider | Link | Notes |
|---|---|---|---|
| `hungary/census_2001-2011-2022_pop_age_sex_varmegye.xlsx` | KSH, Hungarian census database | [Table WBS002](https://nepszamlalas2022.ksh.hu/adatbazis/#/table/WBS002/N4IgFgpghgJiBcBtEAVAkgWQKIH0AKWASmgPIAiIAugDQgDOAljBAsikQKoAyOA4liQDMIWgGksANRwBBfiJAA5LNhwBlLAA0qtOhADGAFwYB7AHasaIAGYMANgYgAnOglABrBqbjwQGKAAd5CFMDRwYIFyRKAF9ooA=) | Link copied from the file's `Adatlap` sheet |
| `georgia/census_2014_…csv`, `georgia/census_2024_…csv` | Geostat, National Statistics Office of Georgia | [geostat.ge](https://www.geostat.ge) | Census tables *Population by regions, age and sex* (2014) and *… by regions, self-governed units, 5-year age groups, urban-rural settlements and sex* (2024) |
| `nepal/census_2011_district_profiles/` | NSO Nepal (formerly CBS) | [cbs.gov.np](https://www.cbs.gov.np) | 2011 district profiles, Table 2.2; offline copy |
| `nepal/census_2021_national_report.pdf` | NSO Nepal | [censusnepal.cbs.gov.np](https://censusnepal.cbs.gov.np/) | *National Population and Housing Census 2021, National Report*, Vol. 01; also in the [NSO microdata catalog](https://microdata.nsonepal.gov.np/index.php/catalog/124) |
| `greece/census_2011_…csv`, `greece/census_2021_…csv` | ELSTAT, via the Eurostat Census Hub | [Eurostat census data](https://ec.europa.eu/eurostat/web/population-demography/population-housing-censuses/information-data) | 2011: hypercube HC55; 2021: table HC02 |
| `czechia/census_2011_…csv` | ČSÚ, via Eurostat | [Eurostat API query](https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/cens_11ag_r3/A....CZ+CZ0+CZ01+CZ02+CZ03+CZ04+CZ05+CZ06+CZ07+CZ08+CZ010+CZ020+CZ031+CZ032+CZ041+CZ042+CZ051+CZ052+CZ053+CZ063+CZ064+CZ071+CZ072+CZ080?format=SDMX-CSV&compressed=false) | Dataset `cens_11ag_r3` (*Population by sex, age group and NUTS 3 region*, 2011 census), Czech NUTS codes only |
| `czechia/census_2021_…csv` | ČSÚ, via the Eurostat Census Hub | [Eurostat census data](https://ec.europa.eu/eurostat/web/population-demography/population-housing-censuses/information-data) | 2021: table HC02, Czechia; the same figures as ČSÚ's own [census 2021 open data](https://csu.gov.cz/produkty/vysledky-scitani-2021-otevrena-data) |
| `hungary/boundaries_hdx_cod-ab.geojson.zip` | HDX (OCHA), COD-AB | [cod-ab-hun](https://data.humdata.org/dataset/cod-ab-hun) | Licence CC BY-IGO |
| `georgia/boundaries_geoboundaries_adm1.zip` | geoBoundaries | [geoboundaries.org](https://www.geoboundaries.org) | Licence CC BY 3.0 (source: Wikimedia). Cite Runfola et al. (2020), *PLOS ONE*, [doi:10.1371/journal.pone.0231866](https://doi.org/10.1371/journal.pone.0231866) |
| `nepal/boundaries_hdx_cod-ab.geojson.zip` | HDX (OCHA), COD-AB; Survey Department of Nepal | [cod-ab-npl](https://data.humdata.org/dataset/cod-ab-npl) | Version v02, valid on 2024-03-14 |
| `greece/boundaries_simplemaps_regions.geojson` | simplemaps | [Greece GIS files](https://simplemaps.com/gis/country/gr) | Licence CC BY 4.0, credit "simplemaps.com" |
| `czechia/boundaries_csu_kraje_nuts3.geojson.zip` | ČSÚ | *link to be added* | Layer `Kraje_NUTS_3_20260701.geojson` (state of 1 July 2026), Czech national grid S-JTSK (EPSG:5514) |

## What the notebook does

`preparation/prep_data.ipynb` reads only `data/raw/` and works in 34 explained steps:

1. **Census data.** Nepal 2021 is extracted directly from the PDF report and checked against its printed percentages. Nepal 2011 is read from the 75 district workbooks. Georgia, Hungary, Greece and Czechia are read from the statistics-office (Greece and Czechia: Eurostat) exports. All sources are brought to the same format: 16 five-year age groups (the oldest is 75+, because Nepal 2011 stops there) by sex, per region and census.
2. **Harmonising units.** Two Nepali districts (Nawalparasi and Rukum) were split in two after 2011; their 2021 halves are added back together so both censuses use the same 75 districts. Greece's 2011 region codes (NUTS 2010) are renamed to the 2021 codes (NUTS 2016; same borders), and Mount Athos, published separately only in 2021, is added to Central Macedonia. In Czechia 2011, the 0.34 % of people whose age was not stated are distributed over the age groups in proportion, so the totals stay exact. Region names are cleaned, and each region gets a `Map_key` that matches the name in the boundary file.
3. **Labels and features.** Capital flags (the city alone and the wider capital area), Nepali province, broad age band, and per-row features: absolute change, annualised change, shares of region and country, and contribution to the region's change.
4. **Checks.** Every country and census total is checked against the official national total, and the notebook stops if any check fails. Greece 2021 is allowed a difference of a few persons, because its published cells are not exactly additive.
5. **Maps.** The five boundary layers are read, one invalid shape (Pest) is repaired, the Czech layer is converted to longitude/latitude, the split Nepali districts are merged, Mount Athos is merged into Central Macedonia, and the borders are simplified to about 500 m without gaps between neighbours.
6. **Final check.** The census table and the map contain exactly the same 134 regions.
7. **Subsets.** The rows and shapes are also written for the final project (Hungary, Greece, Czechia) and the midterm project (Hungary, Georgia, Nepal).

## Outputs

| File | Content |
|---|---|
| `data/processed/HU-GE-NE-GR-CZ_census.csv` | 4 288 rows × 29 columns. One row = country × region × 5-year age group × sex, with population at both censuses, labels and row-level features |
| `data/processed/HU-GE-NE-GR-CZ_map.geojson` | 134 simplified region shapes (Hungary 20, Georgia 12 incl. Abkhazia, Nepal 75, Greece 13, Czechia 14) with `Country` and `Map_key` |
| `data/processed/final/HU-GR-CZ_census.csv`, `…/final/HU-GR-CZ_map.geojson` | The same two files with only Hungary, Greece and Czechia: 1 504 rows (Hungary 640, Greece 416, Czechia 448) and 47 shapes. Copied unchanged from the full files (no value changes, because every feature is calculated within one region or one country), with the same 29 columns, so `2014`, `2024` and `Province` are empty |
| `data/processed/midterm/HU-GE-NE_census.csv`, `…/midterm/HU-GE-NE_map.geojson` | The same two files with only Hungary, Georgia and Nepal: 3 424 rows (Hungary 640, Georgia 384, Nepal 2 400) and 107 shapes. Identical to the files the midterm was built on, and kept under their names so the midterm workbooks still run |

Each census file is joined to its map file on `Country` + `Map_key`. Every column, formula and missing value is described in `data/processed/codebook.md`.

## Reproducing

1. Create a Python 3.12 environment with a Jupyter kernel, e.g.
   ```
   conda create -n UGST4096 python=3.12 ipykernel -y
   conda activate UGST4096
   python -m ipykernel install --user --name UGST4096 --display-name "Python (UGST4096)"
   ```
2. Open `preparation/prep_data.ipynb` with that kernel and run all cells. The first cell installs the libraries it needs (`pandas`, `openpyxl`, `pdfplumber`, `geopandas`, `shapely`, `pyogrio`, `matplotlib`).

## Opening the midterm work

The midterm workbooks were made before Greece and Czechia were added, and read the files `HU-GE-NE_census.csv` and `HU-GE-NE_map.geojson`. These are now in `data/processed/midterm/`, with unchanged content.

- `visualizations/midterm/georgia/datavisu_mt_visu_Siebenkees.twbx` and `visualizations/midterm/nepal/datavisu_mt_visu_KC.twbx` are packaged workbooks with their own copy of the data, and open as they are.
- `visualizations/midterm/hungary/datavisu_mt_visu_Cseresznyes.twbx` holds the census data as an extract, but links the map to a folder on the author's computer. If Tableau asks for `HU-GE-NE_map.geojson`, point it to `data/processed/midterm/HU-GE-NE_map.geojson`.
- `visualizations/midterm/georgia/datavisu_mt_code_Siebenkees.ipynb` makes `GE-NE_cohorts.csv` (cohort change, Georgia and Nepal) from `HU-GE-NE_census.csv`, which it reads from its own folder. To run it again, copy `data/processed/midterm/HU-GE-NE_census.csv` next to it, or change the path in its first code cell. Use the midterm file, not the full one: the notebook keeps every country with 10 years between censuses, which would now include Greece and Czechia.

## Opening the final work

Both final-project visualisations use `data/processed/final/HU-GR-CZ_census.csv` (the cartograms also its map file).

- `visualizations/final/python/datavisu_final_code_cartograms.ipynb` draws, for each country, the real map next to a cartogram in which every region's area is proportional to its population at the latest census, coloured by the annual population change. It reads the processed files by a relative path, so run it from its own folder; it needs `numpy`, `pandas`, `scipy`, `shapely` and `matplotlib`, and takes about three minutes. It writes the three PNGs and the HTML page to `output/`.
- `visualizations/final/vega/datavisu_final_visu_age_change.html` opens in a browser (it loads Vega from the internet). Choose an age group with the buttons or by dragging on the left chart; hover or click a region on the right. The data are embedded in the page. `…_colorblind.html` is the same chart with colour-blind-friendly country colours. The `…_spec.txt` files hold the Vega specs, which can be pasted into the [Vega editor](https://vega.github.io/editor/).

## Things to keep in mind

- **Different census years** (2011/2022, 2014/2024, 2011/2021 for Nepal, Greece and Czechia): the annualised growth rate makes the countries comparable per year.
- **Georgia:** Abkhazia and Tskhinvali (South Ossetia) were not covered by either census. Abkhazia is in the data as an empty region so it can be shown as "no data"; Tskhinvali has no shape of its own. Foreign citizens (6.6% of the 2024 population) are included in the 2024 figures.
- **Nepal:** the 2021 census is estimated to have missed about 772 000 people, mostly in cities, and labour migrants living abroad are not part of the resident population.
- **Greece:** Attica (the Athens metropolitan region) is both `Capital_city` and `Capital_area`, because Athens has no unit of its own at this level. The 2021 figures from the Census Hub add up to 13 persons more than the official national total (10 482 487), most likely because of confidentiality adjustment of the cells.
- **Czechia:** in 2011, 35 627 people (0.34 %) did not state their age. Eurostat counts them in the totals but in no age group; the notebook distributes them over the age groups of their region and sex in proportion, so all totals match the official ones (10 436 560 in 2011, 10 524 167 in 2021). Prague is `Capital_city`; Prague and Central Bohemia are `Capital_area`. The 2021 census was held in March 2021, before the arrival of refugees from Ukraine in 2022.
- **Top age group 75+** for all countries, so detail above 75 is lost.
- **Maps** are simplified for display and should not be used to measure areas.
