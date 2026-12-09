# Who Is Leaving the Periphery?

**Population change and age structure between the last two censuses in Hungary, Georgia, Nepal, Greece and Czechia**

*UGST4096 Data Visualization · Fall 2026 · Central European University, Vienna, Austria*

For each country we look at where the population grew or shrank between the last two censuses, how much of the growth went to the capital region, and how the age structure differs. The repository holds the raw downloads, the notebook that cleans them, the documentation of the clean files, and the visualisations of the midterm and final projects.

## Team

| Part | Countries | Team |
|---|---|---|
| **Midterm** | Hungary, Georgia, Nepal | Shiwam KC (Nepal), Sandro Siebenkees (Georgia), Zeteny Cseresznyes (Hungary) |
| **Final** | Hungary, Greece, Czechia | Afroditi Moirasgenti (Greece), Adam Penkava (Czechia), Zeteny Cseresznyes (Hungary) |

## Countries and regions

Regional units were chosen to have roughly the same *population size*, so the maps are comparable across countries.

| Country | Censuses | Unit | Units |
|---|---|---|---|
| Hungary | 2011, 2022 | counties (*vármegye*) + Budapest | 20 |
| Georgia | 2014, 2024 | regions (*mkhare*), incl. Tbilisi and Adjara AR | 11 (+ Abkhazia, no data) |
| Nepal | 2011, 2021 | districts (*jilla*) | 75 |
| Greece | 2011, 2021 | regions (NUTS 2), incl. Attica | 13 |
| Czechia | 2011, 2021 | regions (*kraje*, NUTS 3), incl. Prague | 14 |

## Repository contents

```
├── README.md                 this file
├── appendix.md               detailed reference: file inventory, checks, age-group and name mappings
├── preparation/
│   └── prep_data.ipynb       data preparation (raw -> processed)
├── data/
│   ├── raw/                  original downloads, one folder per country; sources and links in raw/README.md
│   └── processed/            clean files written by the notebook; columns in processed/codebook.md
│       ├── HU-GE-NE-GR-CZ_census.csv, HU-GE-NE-GR-CZ_map.geojson    all five countries
│       ├── final/            HU-GR-CZ_census.csv, HU-GR-CZ_map.geojson
│       └── midterm/          HU-GE-NE_census.csv, HU-GE-NE_map.geojson
└── visualizations/           files named datavisu_<project>_visu_… (visualisation) or …_code_… (code)
    ├── midterm/              one folder per country
    │   ├── hungary/          datavisu_mt_visu_Cseresznyes.twbx
    │   ├── georgia/          datavisu_mt_visu_Siebenkees.twbx, datavisu_mt_code_Siebenkees.ipynb, GE-NE_cohorts.csv
    │   └── nepal/            datavisu_mt_visu_KC.twbx
    └── final/                one folder per tool
        ├── tableau/          datavisu_final_visu_story.twbx (story, dashboards, handout pages), …_story_simple.twbx
        ├── vega/             datavisu_final_visu_age_change.html (+ _colorblind), Vega specs as …_spec.txt
        ├── python/           datavisu_final_code_cartograms.ipynb; output/: cartogram PNGs and an HTML viewer
        └── handouts/         datavisu_final_visu_handout_1.pdf, _2.pdf, and the print version …_handout.pdf
```

## Data sources

| Country | Census | Boundaries |
|---|---|---|
| Hungary | KSH, table WBS002 | HDX COD-AB, level 1 |
| Georgia | Geostat, population by region, age and sex | geoBoundaries ADM1 |
| Nepal | NSO: 2011 district profiles; 2021 National Report, Table 18 | HDX COD-AB, level 2 |
| Greece | ELSTAT via Eurostat Census Hub (HC55, HC02) | simplemaps.com |
| Czechia | ČSÚ via Eurostat (`cens_11ag_r3`, HC02) | ČSÚ (RÚIAN) |

Population is the usually resident population. All rates and shares are calculated from the census counts. File-by-file details and download links: `data/raw/README.md`.

## The preparation notebook

`preparation/prep_data.ipynb` reads only `data/raw/` and, in 34 explained steps, brings every source to 16 five-year age groups (oldest 75+) by sex and region, harmonises units that changed between censuses, adds capital flags and features (absolute and annualised change, shares, contributions), checks every total against the official national figures, and writes the census tables and simplified maps to `data/processed/`. Each census file joins its map file on `Country` + `Map_key`.

**To run it:** create a Python 3.12 environment with Jupyter (e.g. `conda create -n UGST4096 python=3.12 ipykernel`), open the notebook and run all cells; the first cell installs the libraries it needs.

## Opening the visualisations

- **Midterm workbooks** read `data/processed/midterm/`. The Georgia and Nepal workbooks open as they are. If the Hungary workbook asks for the map, point it to `data/processed/midterm/HU-GE-NE_map.geojson`. To re-run `datavisu_mt_code_Siebenkees.ipynb`, copy `data/processed/midterm/HU-GE-NE_census.csv` next to it.
- **Final Tableau workbooks** contain their data. If Tableau asks for a file, it is in `data/processed/final/`.
- **Vega chart:** open the `.html` in a browser (loads Vega from the internet). Pick an age group with the buttons or by dragging on the left chart; hover or click a region on the right. Each `…_spec.txt` is self-contained and can be pasted into the [Vega editor](https://vega.github.io/editor/).
- **Cartograms:** run `datavisu_final_code_cartograms.ipynb` from its own folder (needs `numpy`, `pandas`, `scipy`, `shapely`, `matplotlib`; about 3 minutes).
- **Handout print version:** print double-sided, flip on long edge, and cut in half.

## Things to keep in mind

- Census years differ (Hungary 2011/2022, Georgia 2014/2024, others 2011/2021); annualised change makes countries comparable.
- Georgia: Abkhazia and Tskhinvali were not covered by the censuses. Nepal: the 2021 census missed an estimated 772 000 people, mostly in cities.
- Greece: Attica is both capital city and capital area (Athens has no unit of its own at this level). Czechia: in 2011, 0.34 % did not state their age and were distributed in proportion; the 2021 census predates the 2022 arrival of refugees from Ukraine.
- Detail above age 75 is lost, and the simplified maps should not be used to measure areas.
- More: `data/processed/codebook.md` (columns, formulas, missing values) and `appendix.md` (checks and name mappings).
