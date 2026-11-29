# Who Is Leaving the Periphery?

**Population change and age structure between the last two censuses in Hungary, Georgia, Nepal and Greece**

*UGST4096 Data Visualization · Fall 2026 · Central European University, Vienna, Austria*

This project compares four countries that are at different stages of the demographic transition. Hungary is shrinking and ageing, Georgia is shaped by emigration and the pull of Tbilisi, Nepal is still young and growing while people move from the hills to the plains and the Kathmandu Valley, and Greece lost population in every mainland region between 2011 and 2021, while Attica held almost steady and the South Aegean islands grew. For each country it looks at where the population grew or shrank between the last two censuses, how much of the growth went to the capital region, and how the age structure differs.

The repository contains the raw census and boundary downloads, one Python notebook that turns them into clean files for visualisation in Tableau, the documentation of those files, and the Tableau work of the midterm and final projects.

## Team

| Part | Countries | Team |
|---|---|---|
| **Midterm** | Hungary, Georgia, Nepal | Shiwam KC (Nepal), Sandro Siebenkees (Georgia), Zeteny Cseresznyes (Hungary) |
| **Final** | Hungary, Greece | Afroditi Moirasgenti (Greece), Zeteny Cseresznyes (Hungary)|

## Countries and regions

The regional units were chosen so that they have roughly the same *population size*, not the same administrative level. This keeps the maps comparable across countries.

| Country | Censuses | Years between | Unit | Units |
|---|---|---|---|---|
| Hungary | 2011, 2022 | 11 | 19 counties (*vármegye*) + Budapest | 20 |
| Georgia | 2014, 2024 | 10 | regions (*mkhare*), incl. Tbilisi and Adjara AR | 11 (+ Abkhazia, no data) |
| Nepal | 2011, 2021 | 10 | districts (*jilla*) | 75 |
| Greece | 2011, 2021 | 10 | regions (*periferies*, NUTS 2), incl. Attica; Mount Athos counted in Central Macedonia | 13 |

## Repository contents

```
├── README.md                this file
├── appendix.md              detailed reference: file inventory, checks, age-group and name mappings, unit lists
├── preperation/
│   └── prep_data.ipynb      data preparation notebook (raw -> processed)
├── visualizations/          the Tableau work, one folder per team member's country
│   ├── midterm/             midterm project (Hungary, Georgia, Nepal)
│   │   ├── hungary/         datavisu_mt_visu_Cseresznyes.twbx (Tableau)
│   │   ├── georgia/         datavisu_mt_visu_Siebenkees.twbx (Tableau), datavisu_mt_code_Siebenkees.ipynb and its output GE-NE_cohorts.csv
│   │   └── nepal/           datavisu_mt_visu_KC.twbx (Tableau)
│   └── final/               final project (Hungary, Greece)
│       ├── hungary/
│       └── greece/
└── data/
    ├── raw/                 original downloads (contents unchanged, files renamed), one folder per country
    │   ├── README.md        what each file is, where it came from and which notebook step reads it
    │   ├── hungary/         census_… (KSH), boundaries_… (HDX COD-AB)
    │   ├── georgia/         census_… (Geostat, 2014 and 2024), boundaries_… (geoBoundaries)
    │   ├── nepal/           census_… (NSO: 75 district workbooks for 2011, PDF report for 2021), boundaries_… (HDX COD-AB)
    │   └── greece/          census_… (Eurostat Census Hub, 2011 and 2021), boundaries_… (simplemaps); not_used/ holds a rejected boundary file
    └── processed/           written by the notebook
        ├── HU-GE-NE-GR_census.csv
        ├── HU-GE-NE-GR_map.geojson
        ├── HU-GR_census.csv          Hungary and Greece only (final)
        ├── HU-GR_map.geojson         Hungary and Greece only (final)
        ├── HU-GE-NE_census.csv       without Greece (midterm)
        ├── HU-GE-NE_map.geojson      without Greece (midterm)
        └── codebook.md      column-by-column description of the files
```

## Data sources

| Country | Census data | Boundaries |
|---|---|---|
| Hungary | KSH (Hungarian Central Statistical Office), table WBS002 *A népesség neme, életkora vármegyénként* | HDX, Hungary COD-AB, level 1 |
| Georgia | Geostat (National Statistics Office of Georgia), population by region, age and sex, 2014 and 2024 | geoBoundaries, Georgia ADM1 |
| Nepal | NSO: 2011 district profiles (Table 2.2); *National Population and Housing Census 2021, National Report*, Vol. 01, Table 18 | HDX, Nepal COD-AB (Survey Department of Nepal), level 2 |
| Greece | ELSTAT (Hellenic Statistical Authority) via the Eurostat Census Hub: 2011 hypercube HC55 and 2021 table HC02, population by NUTS region, age and sex | simplemaps.com, Greece administrative regions |

Population is the usually resident population as published by each statistics office. Growth rates and shares are calculated from the census counts; no published rates are used. The Nepal files are offline copies, because the NSO servers were down at download time.

### Where to get the data

| File(s) in `data/raw/` | Provider | Link | Notes |
|---|---|---|---|
| `hungary/census_2001-2011-2022_pop_age_sex_varmegye.xlsx` | KSH, Hungarian census database | [Table WBS002](https://nepszamlalas2022.ksh.hu/adatbazis/#/table/WBS002/N4IgFgpghgJiBcBtEAVAkgWQKIH0AKWASmgPIAiIAugDQgDOAljBAsikQKoAyOA4liQDMIWgGksANRwBBfiJAA5LNhwBlLAA0qtOhADGAFwYB7AHasaIAGYMANgYgAnOglABrBqbjwQGKAAd5CFMDRwYIFyRKAF9ooA=) | Link copied from the file's `Adatlap` sheet |
| `georgia/census_2014_…csv`, `georgia/census_2024_…csv` | Geostat, National Statistics Office of Georgia | [geostat.ge](https://www.geostat.ge) | Census tables *Population by regions, age and sex* (2014) and *… by regions, self-governed units, 5-year age groups, urban-rural settlements and sex* (2024) |
| `nepal/census_2011_district_profiles/` | NSO Nepal (formerly CBS) | [cbs.gov.np](https://www.cbs.gov.np) | 2011 district profiles, Table 2.2; offline copy |
| `nepal/census_2021_national_report.pdf` | NSO Nepal | [censusnepal.cbs.gov.np](https://censusnepal.cbs.gov.np/) | *National Population and Housing Census 2021, National Report*, Vol. 01; also in the [NSO microdata catalog](https://microdata.nsonepal.gov.np/index.php/catalog/124) |
| `greece/census_2011_…csv`, `greece/census_2021_…csv` | ELSTAT, via the Eurostat Census Hub | [Eurostat census data](https://ec.europa.eu/eurostat/web/population-demography/population-housing-censuses/information-data) | 2011: hypercube HC55; 2021: table HC02 |
| `hungary/boundaries_hdx_cod-ab.geojson.zip` | HDX (OCHA), COD-AB | [cod-ab-hun](https://data.humdata.org/dataset/cod-ab-hun) | Licence CC BY-IGO |
| `georgia/boundaries_geoboundaries_adm1.zip` | geoBoundaries | [geoboundaries.org](https://www.geoboundaries.org) | Licence CC BY 3.0 (source: Wikimedia). Cite Runfola et al. (2020), *PLOS ONE*, [doi:10.1371/journal.pone.0231866](https://doi.org/10.1371/journal.pone.0231866) |
| `nepal/boundaries_hdx_cod-ab.geojson.zip` | HDX (OCHA), COD-AB; Survey Department of Nepal | [cod-ab-npl](https://data.humdata.org/dataset/cod-ab-npl) | Version v02, valid on 2024-03-14 |
| `greece/boundaries_simplemaps_regions.geojson` | simplemaps | [Greece GIS files](https://simplemaps.com/gis/country/gr) | Licence CC BY 4.0, credit "simplemaps.com" |

## What the notebook does

`preperation/prep_data.ipynb` reads only `data/raw/` and works in 32 explained steps:

1. **Census data.** Nepal 2021 is extracted directly from the PDF report and checked against its printed percentages. Nepal 2011 is read from the 75 district workbooks. Georgia, Hungary and Greece are read from the statistics-office (Greece: Eurostat Census Hub) exports. All sources are brought to the same format: 16 five-year age groups (the oldest is 75+, because Nepal 2011 stops there) by sex, per region and census.
2. **Harmonising units.** Two Nepali districts (Nawalparasi and Rukum) were split in two after 2011; their 2021 halves are added back together so both censuses use the same 75 districts. Greece's 2011 region codes (NUTS 2010) are renamed to the 2021 codes (NUTS 2016; same borders), and Mount Athos, published separately only in 2021, is added to Central Macedonia. Region names are cleaned, and each region gets a `Map_key` that matches the name in the boundary file.
3. **Labels and features.** Capital flags (the city alone and the wider capital area), Nepali province, broad age band, and per-row features: absolute change, annualised change, shares of region and country, and contribution to the region's change.
4. **Checks.** Every country and census total is checked against the official national total, and the notebook stops if any check fails. Greece 2021 is allowed a difference of a few persons, because its published cells are not exactly additive.
5. **Maps.** The four boundary layers are read, one invalid shape (Pest) is repaired, the split Nepali districts are merged, Mount Athos is merged into Central Macedonia, and the borders are simplified to about 500 m without gaps between neighbours.
6. **Final check.** The census table and the map contain exactly the same 120 regions.
7. **Subsets.** The rows and shapes are also written for Hungary and Greece only (final project) and without Greece (midterm project).

## Outputs

| File | Content |
|---|---|
| `data/processed/HU-GE-NE-GR_census.csv` | 3 840 rows × 29 columns. One row = country × region × 5-year age group × sex, with population at both censuses, labels and row-level features |
| `data/processed/HU-GE-NE-GR_map.geojson` | 120 simplified region shapes (Hungary 20, Georgia 12 incl. Abkhazia, Nepal 75, Greece 13) with `Country` and `Map_key` |
| `data/processed/HU-GR_census.csv`, `data/processed/HU-GR_map.geojson` | The same two files with only Hungary and Greece: 1 056 rows (Hungary 640, Greece 416) and 33 shapes. Copied unchanged from the full files (no value changes, because every feature is calculated within one region or one country), with the same 29 columns, so `2014`, `2024` and `Province` are empty |
| `data/processed/HU-GE-NE_census.csv`, `data/processed/HU-GE-NE_map.geojson` | The same two files without Greece: 3 424 rows (Hungary 640, Georgia 384, Nepal 2 400) and 107 shapes. Identical to the files the midterm was built on, and kept under their names so the midterm workbooks still run |

Each census file is joined to its map file on `Country` + `Map_key`. Every column, formula and missing value is described in `data/processed/codebook.md`.

## Reproducing

1. Create a Python 3.12 environment with a Jupyter kernel, e.g.
   ```
   conda create -n UGST4096 python=3.12 ipykernel -y
   conda activate UGST4096
   python -m ipykernel install --user --name UGST4096 --display-name "Python (UGST4096)"
   ```
2. Open `preperation/prep_data.ipynb` with that kernel and run all cells. The first cell installs the libraries it needs (`pandas`, `openpyxl`, `pdfplumber`, `geopandas`, `shapely`, `pyogrio`, `matplotlib`).

## Opening the midterm work

The midterm workbooks were made before Greece was added, and read the files `HU-GE-NE_census.csv` and `HU-GE-NE_map.geojson`. These are still in `data/processed/`, unchanged.

- `visualizations/midterm/georgia/datavisu_mt_visu_Siebenkees.twbx` and `visualizations/midterm/nepal/datavisu_mt_visu_KC.twbx` are packaged workbooks with their own copy of the data, and open as they are.
- `visualizations/midterm/hungary/datavisu_mt_visu_Cseresznyes.twbx` holds the census data as an extract, but links the map to a folder on the author's computer. If Tableau asks for `HU-GE-NE_map.geojson`, point it to `data/processed/HU-GE-NE_map.geojson`.
- `visualizations/midterm/georgia/datavisu_mt_code_Siebenkees.ipynb` makes `GE-NE_cohorts.csv` (cohort change, Georgia and Nepal) from `HU-GE-NE_census.csv`, which it reads from its own folder. To run it again, copy `data/processed/HU-GE-NE_census.csv` next to it, or change the path in its first code cell. Use the file without Greece: the notebook keeps every country with 10 years between censuses, which would now include Greece.

## Things to keep in mind

- **Different census years** (2011/2022, 2014/2024, 2011/2021 for Nepal and Greece): the annualised growth rate makes the countries comparable per year.
- **Georgia:** Abkhazia and Tskhinvali (South Ossetia) were not covered by either census. Abkhazia is in the data as an empty region so it can be shown as "no data"; Tskhinvali has no shape of its own. Foreign citizens (6.6% of the 2024 population) are included in the 2024 figures.
- **Nepal:** the 2021 census is estimated to have missed about 772 000 people, mostly in cities, and labour migrants living abroad are not part of the resident population.
- **Greece:** Attica (the Athens metropolitan region) is both `Capital_city` and `Capital_area`, because Athens has no unit of its own at this level. The 2021 figures from the Census Hub add up to 13 persons more than the official national total (10 482 487), most likely because of confidentiality adjustment of the cells.
- **Top age group 75+** for all countries, so detail above 75 is lost.
- **Maps** are simplified for display and should not be used to measure areas.
