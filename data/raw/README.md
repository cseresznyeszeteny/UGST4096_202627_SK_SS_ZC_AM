# Raw data

The original downloads, **one folder per country**. Their contents are unchanged; only the file names were made consistent:

- `census_<census years>_<content>.<ext>`: population counts from the statistics office
- `boundaries_<provider>_<level>.<ext>`: region borders for the map

Only `preparation/prep_data.ipynb` reads these files (Step 3 lists every path). Do not edit them; to update a source, replace the file and re-run the notebook. Links to the providers are below, and the content of each file is described in `appendix.md` (A1).

```
raw/
├── hungary/
│   ├── census_2001-2011-2022_pop_age_sex_varmegye.xlsx
│   └── boundaries_hdx_cod-ab.geojson.zip
├── georgia/
│   ├── census_2014_pop_age_sex_mkhare.csv
│   ├── census_2024_pop_age_sex_mkhare.csv
│   └── boundaries_geoboundaries_adm1.zip
├── nepal/
│   ├── census_2011_district_profiles/        75 workbooks, one per district
│   ├── census_2021_national_report.pdf
│   └── boundaries_hdx_cod-ab.geojson.zip
├── greece/
│   ├── census_2011_pop_age_sex_nuts.csv
│   ├── census_2021_pop_age_sex_nuts.csv
│   ├── boundaries_simplemaps_regions.geojson
│   └── not_used/
│       └── boundaries_carto_regions.geojson
└── czechia/
    ├── census_2011_pop_age_sex_nuts.csv
    ├── census_2021_pop_age_sex_nuts.csv
    └── boundaries_csu_kraje_nuts3.geojson.zip
```

## Files

| File | What it is | Provider | Read in notebook step | Earlier name |
|---|---|---|---|---|
| `hungary/census_2001-2011-2022_pop_age_sex_varmegye.xlsx` | Population by county (*vármegye*), age and sex, censuses 2001, 2011, 2022 (table WBS002) | KSH | 13–14 | `hungary_2001-2011-2022_pop_age_sex_varmegye.xlsx` |
| `hungary/boundaries_hdx_cod-ab.geojson.zip` | Admin boundaries, levels 0–2; level 1 (`hun_admin1.geojson`, 20 counties) is used | HDX COD-AB | 26 | `hun_admin_boundaries.geojson.zip` |
| `georgia/census_2014_pop_age_sex_mkhare.csv` | Population by region (*mkhare*), 5-year age group and sex, 2014 census | Geostat | 11–12 | `georgia_2014_pop_age_sex_mkhare.csv` |
| `georgia/census_2024_pop_age_sex_mkhare.csv` | The same for the 2024 census, also by municipality | Geostat | 11–12 | `georgia_2024_pop_age_sex_mkhare.csv` |
| `georgia/boundaries_geoboundaries_adm1.zip` | Region boundaries (ADM1, 12 regions incl. Abkhazia) | geoBoundaries | 26 | `geoBoundaries-GEO-ADM1-all.zip` |
| `nepal/census_2011_district_profiles/` | 75 district profile workbooks of the 2011 census (Table 2.2, sheet `Ind02L`); offline copy | NSO Nepal | 9–10 | `district-profile-census-2011/` |
| `nepal/census_2021_national_report.pdf` | 2021 census National Report, Vol. 01; Table 18 (population by 5-year age group and sex) on PDF pages 99–150 | NSO Nepal | 5–8 | `Population Census_National Report_English.pdf` |
| `nepal/boundaries_hdx_cod-ab.geojson.zip` | Admin boundaries, levels 0–3; level 2 (`npl_admin2.geojson`, 77 districts) is used | HDX COD-AB, Survey Department of Nepal | 26 | `npl_admin_boundaries.geojson.zip` |
| `greece/census_2011_pop_age_sex_nuts.csv` | Population by NUTS area, age and sex, 2011 census (hypercube HC55; NUTS 2010 codes) | ELSTAT via Eurostat Census Hub | 15–16 | `csvoutput_HC55_2026_11_27_22_18.csv` |
| `greece/census_2021_pop_age_sex_nuts.csv` | The same for the 2021 census (table HC02; NUTS 2016 codes) | ELSTAT via Eurostat Census Hub | 15–16 | `csvoutput_DF_HC02_2021_2026_11_27_22_22.csv` |
| `greece/boundaries_simplemaps_regions.geojson` | 13 regions plus Mount Athos as a separate shape | simplemaps | 26 | `gr.json` |
| `greece/not_used/boundaries_carto_regions.geojson` | 13 regions with English and Greek names. **Not used**, because neighbouring regions overlap slightly (`appendix.md`, A11); kept for reference | CARTO export | — | `greece-regions.geojson` |
| `czechia/census_2011_pop_age_sex_nuts.csv` | Population by NUTS area (Czechia, NUTS 0–3), age and sex, 2011 census (dataset `cens_11ag_r3`, SDMX-CSV), queried through the Eurostat API on 7 Dec 2026 | ČSÚ via Eurostat | 17–18 | — (API download) |
| `czechia/census_2021_pop_age_sex_nuts.csv` | Population by NUTS area (Czechia), age and sex, 2021 census (table HC02), the same layout as the Greek files | ČSÚ via Eurostat Census Hub | 17–18 | `csvoutput_DF_HC02_2021_2026_12_07_21_13.csv` |
| `czechia/boundaries_csu_kraje_nuts3.geojson.zip` | The 14 regions (*kraje*, NUTS 3) with NUTS codes and Czech names, from the RÚIAN register, state of 1 July 2026; layer `Kraje_NUTS_3_20260701.geojson`, Czech national grid (EPSG:5514) | ČSÚ | 26 | `geojson.zip` |

The Nepal boundary zip (58 MB) and the 2011 district workbooks (40 MB) are by far the largest files.

## Where to get the data

| File(s) | Provider | Link | Notes |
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
| `czechia/boundaries_csu_kraje_nuts3.geojson.zip` | ČSÚ | [data.gov.cz](https://data.gov.cz/dataset?iri=https%3A%2F%2Fdata.gov.cz%2Fzdroj%2Fdatov%C3%A9-sady%2F00025593%2F79712d54345171b27f7184225fa4ff36) | Layer `Kraje_NUTS_3_20260701.geojson` (state of 1 July 2026), Czech national grid S-JTSK (EPSG:5514) |
