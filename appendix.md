# Appendix: Data sources, unit lists and name mappings

*Companion to `README.md`. Last updated: 7 Dec 2026.*

This appendix collects every fact the data builder needs to build the master file (`data/processed/HU-GE-NE-GR-CZ_census.csv`): which file holds what, how each unit is named in each source, how units are merged, and which checks have already passed. All population figures below were read directly from the raw files.

---

## A1. File inventory

The raw files are kept in one folder per country. They were renamed on 28 Nov 2026 to a common pattern (`census_<years>_…` and `boundaries_<provider>_…`); their contents are unchanged, and `data/raw/README.md` lists each file's original download name.

### Census data (`data/raw/<country>/census_…`)

| File | Country, census | Content | Status |
|---|---|---|---|
| `hungary/census_2001-2011-2022_pop_age_sex_varmegye.xlsx` | Hungary 2001, 2011, 2022 | KSH table WBS002 *A népesség neme, életkora vármegyénként*, Excel export (sheet *Adattábla*; sheet *Adatlap* holds the source link). County names; single years, 5-year groups, `85–`, by sex | **Source file for Hungary.** Downloaded 25 Oct 2026 |
| `georgia/census_2014_pop_age_sex_mkhare.csv` | Georgia 2014 | Geostat: population by region, 5-year age group (to 85+), sex, urban/rural | Source file |
| `georgia/census_2024_pop_age_sex_mkhare.csv` | Georgia 2024 | Geostat: population by region **and municipality**, 5-year age group (to 85+), sex, urban/rural (as of 14 Nov 2024) | Source file |
| `nepal/census_2011_district_profiles/` | Nepal 2011 | NSO district profiles, one Excel file per district (75), unpacked from the downloaded zip. Table 2.2 on sheet `Ind02L`, district totals in rows 8–10 (both sexes, male, female), 5-year groups to **75+** | Source file (offline copy; NSO servers down) |
| `nepal/census_2021_national_report.pdf` | Nepal 2021 | NPHC 2021 National Report, Vol. 01 (reprint May 2023). Table 18, report pp. 84–135 = PDF pp. 99–150; the notebook extracts it directly (Steps 5–7) | Source file for 2021 |
| `greece/census_2011_pop_age_sex_nuts.csv` | Greece 2011 | Eurostat Census Hub, hypercube HC55 (figures from ELSTAT): population by NUTS 0–3 area, age (single years, 5-year groups to `Y_GE100`, wider bands) and sex (`M`, `F`, `T`), long format (`GEO`, `AGE`, `SEX`, `TIME`, `PROVIDER`, `VALUE`, `FLAGS`, `FOOTNOTES`); NUTS 2010 codes. The footnote column contains unquoted commas | Source file. Downloaded 27 Nov 2026 (originally `csvoutput_HC55_…csv`) |
| `greece/census_2021_pop_age_sex_nuts.csv` | Greece 2021 | Eurostat Census Hub, table HC02 (figures from ELSTAT): same layout, 5-year groups and wider bands only; NUTS 2016 codes | Source file. Downloaded 27 Nov 2026 (originally `csvoutput_DF_HC02_2021_…csv`) |
| `czechia/census_2011_pop_age_sex_nuts.csv` | Czechia 2011 | Eurostat dataset `cens_11ag_r3` (figures from ČSÚ): population by NUTS 0–3 area, age (single years, 5-year groups to `Y_GE100`, wider bands) and sex (`M`, `F`, `T`), SDMX-CSV (`DATAFLOW`, `LAST UPDATE`, `freq`, `age`, `sex`, `unit`, `geo`, `TIME_PERIOD`, `OBS_VALUE`, `OBS_FLAG`, `CONF_STATUS`); Czech codes only. Age cells add up to 35 627 less than the totals (age not stated, A12) | Source file. Downloaded through the Eurostat API on 7 Dec 2026 |
| `czechia/census_2021_pop_age_sex_nuts.csv` | Czechia 2021 | Eurostat Census Hub, table HC02 (figures from ČSÚ): the same layout as the Greek files; NUTS 0–3 and `CZZZZ` (extra-regio, all zeros) | Source file. Downloaded 7 Dec 2026 (originally `csvoutput_DF_HC02_2021_…csv`) |

Files removed because the notebook does not use them: the KSH CSV export (`…varmegye.csv`, same figures as the Excel file with NUTS codes), the Georgian national single-year table, the original zip of the Nepal 2011 profiles (its unpacked folder is kept) and a first extraction of Table 18 to CSV (the notebook now extracts the table itself).

### Boundary files (`data/raw/<country>/boundaries_…`)

| File | Country | Layer to use | Units | Status |
|---|---|---|---|---|
| `hungary/boundaries_hdx_cod-ab.geojson.zip` | Hungary | `hun_admin1.geojson` (plain layer, A10) | 20 (19 counties + Budapest) | OK. HDX COD-AB |
| `georgia/boundaries_geoboundaries_adm1.zip` | Georgia | `geoBoundaries-GEO-ADM1.geojson` (or `_simplified`) | 12 (11 + Abkhazia); no separate Tskhinvali unit | OK. geoBoundaries |
| `nepal/boundaries_hdx_cod-ab.geojson.zip` | Nepal | `npl_admin2.geojson` (plain layer, 16 MB, A10) | 77 districts, all `Polygon` | OK. HDX COD-AB, source: Survey Department of Nepal, `valid_on` 2024-03-14, version v02. https://data.humdata.org/dataset/cod-ab-npl |
| `greece/boundaries_simplemaps_regions.geojson` | Greece | single layer, name column `name` | 14 (13 regions + Mount Athos `Ayion Oros`) | OK. simplemaps.com (originally `gr.json`); valid shapes and a clean coverage |
| `greece/not_used/boundaries_carto_regions.geojson` | Greece | — | 13 regions | **Not used:** neighbouring regions overlap slightly (A11) |
| `czechia/boundaries_csu_kraje_nuts3.geojson.zip` | Czechia | `Kraje_NUTS_3_20260701.geojson`, name column `naz_kraj`, NUTS code `nuts3_kraj` | 14 regions | OK. ČSÚ, from the RÚIAN register, state of 1 July 2026 (originally `geojson.zip`); Czech national grid S-JTSK / Krovak East North (EPSG:5514), converted to EPSG:4326 in the notebook; valid shapes and a clean coverage |

Notes:
- The earlier geoBoundaries Nepal file (`geoBoundaries-NPL-ADM2-all.zip`) was **removed**. It was traced from Wikimedia Commons (boundaries "representative of 2006"), had 75 polygons with two "Bara" and two "Saptari", and was missing Parsa, Siraha and Rupandehi.
- The HDX `_em` layers (edge-matched to neighbouring countries' borders) are not used.
- **Pest is invalid in the HDX Hungary file:** its outer border touches itself in one point (18.9353 E, 47.5226 N). The notebook repairs it with `make_valid` (area unchanged) before simplifying.

### Outputs (`data/processed/`), written by `preparation/prep_data.ipynb`

| File | Content |
|---|---|
| `HU-GE-NE-GR-CZ_census.csv` | 4 288 rows (Hungary 640, Georgia 384 incl. Abkhazia's 32 empty rows, Nepal 2 400, Greece 416, Czechia 448) × 29 columns: identifiers, labels and population columns, then the features (see `data/processed/codebook.md`); 1 081 KB |
| `HU-GE-NE-GR-CZ_map.geojson` | 134 shapes (Hungary 20, Georgia 12, Nepal 75, Greece 13 after merging, Czechia 14), columns `Country`, `Map_key`, `geometry`; borders simplified with `simplify_coverage` at 0.005° (about 500 m), keeping shared borders gap-free; coordinates at 5 decimals; 710 KB |
| `final/HU-GR-CZ_census.csv`, `final/HU-GR-CZ_map.geojson` | Hungary–Greece–Czechia subset of the two files above (Step 34, final project): 1 504 rows × 29 columns and 47 shapes, values unchanged; 386 KB and 376 KB |
| `midterm/HU-GE-NE_census.csv`, `midterm/HU-GE-NE_map.geojson` | Hungary–Georgia–Nepal subset (Step 34, midterm project): 3 424 rows × 29 columns and 107 shapes; identical to the files the midterm workbooks were built on; 858 KB and 453 KB |

---

## A2. Census years and $t$

| Country | Previous census | Latest census | $t$ (years) | Master-file columns |
|---|---|---|---|---|
| Hungary | 2011 | 2022 | 11 | `2011`, `2022` |
| Georgia | 2014 | 2024 | 10 | `2014`, `2024` |
| Nepal | 2011 | 2021 | 10 | `2011`, `2021` |
| Greece | 2011 | 2021 | 10 | `2011`, `2021` |
| Czechia | 2011 | 2021 | 10 | `2011`, `2021` |

$t$ = latest census year − previous census year.

---

## A3. Validation already done

| Source | Checks | Result |
|---|---|---|
| Hungary (KSH WBS002) | The 20 counties add up to the national total | Passed: 9 937 628 (2011), 9 603 634 (2022) |
| | Missing cells | Two blank cells in 2022: males aged 99 in Vas and Tolna (suppressed for privacy). Not needed, because `85–` is published as a whole |
| Georgia 2014 | The 11 regions add up to the national total | Passed: 3 713 804 (1 772 864 male, 1 940 940 female) |
| Georgia 2024 | The 11 regions add up to the national total | Passed: 3 929 581 (1 881 004 male, 2 048 577 female) |
| Nepal 2011 (75 workbooks) | Male + female = total, and the age groups add up to the total, in every district | Passed: all 75 |
| | The 75 districts add up to the official national total | Passed: 26 494 504 (12 849 041 male, 13 645 463 female) |
| Nepal 2021 (Table 18) | Male + female = total in every row; the age groups add up to "All Ages" in all 90 areas | Passed (repeated in the notebook, Step 7) |
| | First extraction (xpdf) and a second, independent one compared row by row | Passed: all 1 890 rows identical; the notebook's pdfplumber extraction gives the same totals |
| | All printed percentages recalculated from the counts | Passed: all match to the PDF's 2 decimals (5 670 percentages in the notebook, Step 7) |
| | Visual spot checks against page images (Kathmandu, Bhaktapur, Humla, Jumla, Baglung, Rolpa, Syangja, Kanchanpur) | Passed |
| | The 77 districts add up to the official national total | Passed: 29 164 578 (14 253 551 male, 14 911 027 female) |
| Nepal map (HDX) | All 77 map names match the 2021 data names (after "(East)" → "East") | Passed |
| Greece 2011 (Census Hub) | In every region the 5-year cells (male + female) add up to the published total; the 13 regions add up to the national total | Passed: 10 816 286 (exact) |
| Greece 2021 (Census Hub) | The same | **Within 50 persons, not exact:** largest region difference 17; national 10 482 500 against the published 10 482 487 (+13) |
| | Each 2011 → 2021 code pair is plausible (change below ±15 %) | Passed: changes from −10.3 % (West Macedonia) to +6.1 % (South Aegean) |
| Greece map (simplemaps) | Valid shapes, clean coverage, unchanged area after dissolving Athos | Passed |
| Czechia 2011 (`cens_11ag_r3`) | Male + female = total in every area; the 14 regions add up to the national total | Passed: 10 436 560 (5 109 766 male, 5 326 794 female) |
| | The 5-year cells add up to the published totals | **No:** 35 627 persons (0.34 %) less, between 0.23 % (Zlín) and 0.50 % (Ústí nad Labem) per region: age not stated. Allocated in proportion (A12); afterwards every region and sex matches exactly |
| Czechia 2021 (Census Hub) | In every region the 5-year cells (male + female) add up to the published totals by sex; the 14 regions add up to the national total | Passed: 10 524 167 (5 186 548 male, 5 337 619 female), exact; the same figures as ČSÚ's own census 2021 open data |
| | Each region's change 2011 → 2021 is plausible (below ±15 %) | Passed: from −5.6 % (Karlovy Vary) to +9.8 % (Central Bohemia) |
| Czechia map (ČSÚ) | Valid shapes, clean coverage after converting to EPSG:4326; all 14 map names match `Map_key` | Passed |

---

## A4. Age groups: from each source to the 16 master-file groups

Master-file groups (the same for all countries, with 75+ as the top group because Nepal 2011 stops there): `0-4`, `5-9`, `10-14`, `15-19`, `20-24`, `25-29`, `30-34`, `35-39`, `40-44`, `45-49`, `50-54`, `55-59`, `60-64`, `65-69`, `70-74`, `75+` (with `Age_order` 1–16).

| Source | Labels in the source | To build `75+` | Rows to drop |
|---|---|---|---|
| Hungary (Excel) | `0 éves`…, `5–9 éves`, …, `70–74 éves`, `75–79 éves`, `80–84 éves`, `85– éves`; the first group is `5 évesnél fiatalabb` (= 0–4) | `75–79` + `80–84` + `85–` | `Összesen` (total), single years, wider bands (`15–29`, `65–84`, …), `15 évesnél fiatalabb` |
| Georgia 2014, 2024 | `0-4` … `80-84`, `85+` | `75-79` + `80-84` + `85+` | Region total rows |
| Nepal 2011 (`Ind02L`) | `00 - 04` … `70 - 74`, `75 +` | already `75 +` | Column D (total) |
| Nepal 2021 (PDF Table 18) | `00-04 Yrs.` … `90-94 Yrs.`, `95+ Yrs.`, `All Ages` | `75-79` + `80-84` + `85-89` + `90-94` + `95+` | `All Ages` |
| Greece 2011, 2021 (Census Hub) | `Y_LT5` (= 0–4), `Y5-9` … `Y95-99`, `Y_GE100` | `Y75-79` + … + `Y95-99` + `Y_GE100` | `TOTAL`, single years (2011), wider bands (`Y_LT15`, `Y15-29`, `Y65-84`, `Y_GE85`, …) |
| Czechia 2011 (`cens_11ag_r3`), 2021 (Census Hub) | the same labels as Greece | the same as Greece | the same as Greece; 2011: the unknown ages are allocated to the 21 groups first (A12) |

Sex labels: Hungary `Férfi` / `Nő` (`Összesen` = both, drop); Georgia "Males"/"Females" (2014 file: "Male"/"Female"); Nepal `Male` / `Female`; Greece and Czechia `M` / `F` (`T` = both, drop). All become `Male` / `Female`.

---

## A5. Nepal: merged districts

Two 2011 districts were split before 2021. So that both censuses use the same 75 districts, the 2021 halves are added back together, both in the data and on the map.

| Master-file unit (`Region`) | 2011 | 2021 parts | 2021 total | Map polygons to dissolve | Province of the parts | `Province` in the master file |
|---|---|---|---|---|---|---|
| **Nawalparasi** | 643 508 (one district) | Nawalparasi (East) 378 079 + Nawalparasi (West) 386 868 | 764 947 | `Nawalparasi East` (NP0447) + `Nawalparasi West` (NP0547) | East: Gandaki, West: Lumbini | **Lumbini** (the larger half in 2021; confirmed) |
| **Rukum** | 208 567 (one district) | Rukum (East) 56 786 + Rukum (West) 166 740 | 223 526 | `Rukum East` (NP0552) + `Rukum West` (NP0652) | East: Lumbini, West: Karnali | **Karnali** (the larger half in 2021; confirmed) |

- Add the halves **row by row** (each age group × sex), not only the totals.
- The merged 2021 unit should cover the same area as the 2011 district. Check this on the map after dissolving: the outline should show no gaps or extra pieces against the neighbouring districts.
- The P-codes of each pair share their last two digits (…47, …52), the old district number.
- Mention the province assignment in the method notes.

---

## A6. Region names: Nepal

**`Region` uses the 2021 NSO spelling (decided).** The district names *inside* the 2011 workbooks (cell `T1` of sheet `Ind02L`) are **already identical** to the 2021 names for all 75 districts. Only the 2011 *file names* are misspelled, so never take names from the file names:

| 2011 file name says | Correct name (inside the file, 2021, map) |
|---|---|
| `Illam` | Ilam |
| `Tehrathum` | Terhathum |
| `Dhanusha` | Dhanusa |
| `Sindhupalchowk` | Sindhupalchok |
| `Kavre` | Kavrepalanchok |
| `Makawanpur` | Makwanpur |
| `Chitwan` | Chitawan |
| `Tahanun` (and "Distirct") | Tanahu |

The HDX map uses the same names, except that the split halves have no brackets ("Nawalparasi East" instead of "Nawalparasi (East)").

### Full list (75 master-file units)

Populations are totals (both sexes). Provinces are taken from the HDX map (`adm1_name`); NSO and the map both spell the last one **"Sudur Paschim"**.

| `Region` | 2011 file no. | 2011 population | 2021 name(s) | 2021 population | HDX map name(s) | HDX P-code(s) | `Province` |
|---|---|---|---|---|---|---|---|
| Taplejung | 01 | 127461 | Taplejung | 120590 | Taplejung | NP0101 | Koshi |
| Panchthar | 02 | 191817 | Panchthar | 172400 | Panchthar | NP0102 | Koshi |
| Ilam | 03 | 290254 | Ilam | 279534 | Ilam | NP0103 | Koshi |
| Jhapa | 04 | 812650 | Jhapa | 998054 | Jhapa | NP0104 | Koshi |
| Morang | 05 | 965370 | Morang | 1148156 | Morang | NP0105 | Koshi |
| Sunsari | 06 | 763487 | Sunsari | 926962 | Sunsari | NP0106 | Koshi |
| Dhankuta | 07 | 163412 | Dhankuta | 150599 | Dhankuta | NP0107 | Koshi |
| Terhathum | 08 | 101577 | Terhathum | 88731 | Terhathum | NP0108 | Koshi |
| Sankhuwasabha | 09 | 158742 | Sankhuwasabha | 158041 | Sankhuwasabha | NP0109 | Koshi |
| Bhojpur | 10 | 182459 | Bhojpur | 157923 | Bhojpur | NP0110 | Koshi |
| Solukhumbu | 11 | 105886 | Solukhumbu | 104851 | Solukhumbu | NP0111 | Koshi |
| Okhaldhunga | 12 | 147984 | Okhaldhunga | 139552 | Okhaldhunga | NP0113 | Koshi |
| Khotang | 13 | 206312 | Khotang | 175298 | Khotang | NP0112 | Koshi |
| Udayapur | 14 | 317532 | Udayapur | 340721 | Udayapur | NP0114 | Koshi |
| Saptari | 15 | 639284 | Saptari | 706255 | Saptari | NP0215 | Madhesh |
| Siraha | 16 | 637328 | Siraha | 739953 | Siraha | NP0216 | Madhesh |
| Dhanusa | 17 | 754777 | Dhanusa | 867747 | Dhanusa | NP0217 | Madhesh |
| Mahottari | 18 | 627580 | Mahottari | 706994 | Mahottari | NP0218 | Madhesh |
| Sarlahi | 19 | 769729 | Sarlahi | 862470 | Sarlahi | NP0219 | Madhesh |
| Sindhuli | 20 | 296192 | Sindhuli | 300026 | Sindhuli | NP0320 | Bagmati |
| Ramechhap | 21 | 202646 | Ramechhap | 170302 | Ramechhap | NP0321 | Bagmati |
| Dolakha | 22 | 186557 | Dolakha | 172767 | Dolakha | NP0322 | Bagmati |
| Sindhupalchok | 23 | 287798 | Sindhupalchok | 262624 | Sindhupalchok | NP0323 | Bagmati |
| Kavrepalanchok | 24 | 381937 | Kavrepalanchok | 364039 | Kavrepalanchok | NP0324 | Bagmati |
| Lalitpur | 25 | 468132 | Lalitpur | 551667 | Lalitpur | NP0325 | Bagmati |
| Bhaktapur | 26 | 304651 | Bhaktapur | 432132 | Bhaktapur | NP0326 | Bagmati |
| Kathmandu | 27 | 1744240 | Kathmandu | 2041587 | Kathmandu | NP0327 | Bagmati |
| Nuwakot | 28 | 277471 | Nuwakot | 263391 | Nuwakot | NP0328 | Bagmati |
| Rasuwa | 29 | 43300 | Rasuwa | 46689 | Rasuwa | NP0329 | Bagmati |
| Dhading | 30 | 336067 | Dhading | 325710 | Dhading | NP0330 | Bagmati |
| Makwanpur | 31 | 420477 | Makwanpur | 466073 | Makwanpur | NP0331 | Bagmati |
| Rautahat | 32 | 686722 | Rautahat | 813573 | Rautahat | NP0232 | Madhesh |
| Bara | 33 | 687708 | Bara | 763137 | Bara | NP0233 | Madhesh |
| Parsa | 34 | 601017 | Parsa | 654471 | Parsa | NP0234 | Madhesh |
| Chitawan | 35 | 579984 | Chitawan | 719859 | Chitawan | NP0335 | Bagmati |
| Gorkha | 36 | 271061 | Gorkha | 251027 | Gorkha | NP0436 | Gandaki |
| Lamjung | 37 | 167724 | Lamjung | 155852 | Lamjung | NP0437 | Gandaki |
| Tanahu | 38 | 323288 | Tanahu | 321153 | Tanahu | NP0440 | Gandaki |
| Syangja | 39 | 289148 | Syangja | 253024 | Syangja | NP0441 | Gandaki |
| Kaski | 40 | 492098 | Kaski | 600051 | Kaski | NP0439 | Gandaki |
| Manang | 41 | 6538 | Manang | 5658 | Manang | NP0438 | Gandaki |
| Mustang | 42 | 13452 | Mustang | 14452 | Mustang | NP0445 | Gandaki |
| Myagdi | 43 | 113641 | Myagdi | 107033 | Myagdi | NP0444 | Gandaki |
| Parbat | 44 | 146590 | Parbat | 130887 | Parbat | NP0442 | Gandaki |
| Baglung | 45 | 268613 | Baglung | 249211 | Baglung | NP0443 | Gandaki |
| Gulmi | 46 | 280160 | Gulmi | 246494 | Gulmi | NP0551 | Lumbini |
| Palpa | 47 | 261180 | Palpa | 245027 | Palpa | NP0546 | Lumbini |
| Nawalparasi | 48 | 643508 | Nawalparasi (East) + Nawalparasi (West) | 764947 (378079 + 386868) | Nawalparasi East + Nawalparasi West | NP0447 + NP0547 | **Lumbini** (East: Gandaki, West: Lumbini) |
| Rupandehi | 49 | 880196 | Rupandehi | 1121957 | Rupandehi | NP0548 | Lumbini |
| Kapilbastu | 50 | 571936 | Kapilbastu | 682961 | Kapilbastu | NP0549 | Lumbini |
| Arghakhanchi | 51 | 197632 | Arghakhanchi | 177086 | Arghakhanchi | NP0550 | Lumbini |
| Pyuthan | 52 | 228102 | Pyuthan | 232019 | Pyuthan | NP0555 | Lumbini |
| Rolpa | 53 | 224506 | Rolpa | 234793 | Rolpa | NP0554 | Lumbini |
| Rukum | 54 | 208567 | Rukum (East) + Rukum (West) | 223526 (56786 + 166740) | Rukum East + Rukum West | NP0552 + NP0652 | **Karnali** (East: Lumbini, West: Karnali) |
| Salyan | 55 | 242444 | Salyan | 238515 | Salyan | NP0653 | Karnali |
| Dang | 56 | 552583 | Dang | 674993 | Dang | NP0556 | Lumbini |
| Banke | 57 | 491313 | Banke | 603194 | Banke | NP0557 | Lumbini |
| Bardiya | 58 | 426576 | Bardiya | 459900 | Bardiya | NP0558 | Lumbini |
| Surkhet | 59 | 350804 | Surkhet | 415126 | Surkhet | NP0659 | Karnali |
| Dailekh | 60 | 261770 | Dailekh | 252313 | Dailekh | NP0661 | Karnali |
| Jajarkot | 61 | 171304 | Jajarkot | 189360 | Jajarkot | NP0660 | Karnali |
| Dolpa | 62 | 36700 | Dolpa | 42774 | Dolpa | NP0662 | Karnali |
| Jumla | 63 | 108921 | Jumla | 118349 | Jumla | NP0663 | Karnali |
| Kalikot | 64 | 136948 | Kalikot | 145292 | Kalikot | NP0664 | Karnali |
| Mugu | 65 | 55286 | Mugu | 64549 | Mugu | NP0665 | Karnali |
| Humla | 66 | 50858 | Humla | 55394 | Humla | NP0666 | Karnali |
| Bajura | 67 | 134912 | Bajura | 138523 | Bajura | NP0768 | Sudur Paschim |
| Bajhang | 68 | 195159 | Bajhang | 189085 | Bajhang | NP0767 | Sudur Paschim |
| Achham | 69 | 257477 | Achham | 228852 | Achham | NP0769 | Sudur Paschim |
| Doti | 70 | 211746 | Doti | 204831 | Doti | NP0770 | Sudur Paschim |
| Kailali | 71 | 775709 | Kailali | 904666 | Kailali | NP0771 | Sudur Paschim |
| Kanchanpur | 72 | 451248 | Kanchanpur | 513757 | Kanchanpur | NP0772 | Sudur Paschim |
| Dadeldhura | 73 | 142094 | Dadeldhura | 139602 | Dadeldhura | NP0773 | Sudur Paschim |
| Baitadi | 74 | 250898 | Baitadi | 242157 | Baitadi | NP0774 | Sudur Paschim |
| Darchula | 75 | 133274 | Darchula | 133310 | Darchula | NP0775 | Sudur Paschim |
| **Total** | | **26494504** | | **29164578** | | | |

---

## A7. Region names: Georgia

The two Geostat files label two regions differently, and the map uses its own short names. Master-file names (**confirmed**):

| `Region` | 2014 file label | 2024 file label | Map name (geoBoundaries) | ISO 3166-2 | 2014 population | 2024 population |
|---|---|---|---|---|---|---|
| Tbilisi | `C. Tbilisi` | `C. Tbilisi` | Tbilisi | GE-TB | 1 108 717 | 1 331 485 |
| Adjara AR | `Autonomous Republic of Adjara` | `Adjara of Autonomous Republic` | Adjara | GE-AJ | 333 953 | 402 929 |
| Guria | Guria | Guria | Guria | GE-GU | 113 350 | 102 408 |
| Imereti | Imereti | Imereti | Imereti | GE-IM | 533 906 | 510 741 |
| Kakheti | Kakheti | Kakheti | Kakheti | GE-KA | 318 583 | 303 833 |
| Mtskheta-Mtianeti | Mtskheta-Mtianeti | Mtskheta-Mtianeti | Mtskheta-Mtianeti | GE-MM | 94 573 | 94 039 |
| Racha-Lechkhumi and Kvemo Svaneti | same | same | Racha-Lechkhumi and Kvemo Svaneti | GE-RL | 32 089 | 29 901 |
| Samegrelo-Zemo Svaneti | same | same | Samegrelo-Zemo Svaneti | GE-SZ | 330 761 | 305 597 |
| Samtskhe-Javakheti | `Samtskhe-Javakheti` (hyphen) | same | `Samtskhe–Javakheti` (**en dash**) | GE-SJ | 160 504 | 155 282 |
| Kvemo Kartli | Kvemo Kartli | Kvemo Kartli | Kvemo Kartli | GE-KK | 423 986 | 441 630 |
| Shida Kartli | Shida Kartli | Shida Kartli | Shida Kartli | GE-SK | 263 382 | 251 736 |
| *(no data)* | — | — | Abkhazia | GE-AB | — | — |
| **Total** | | | | | **3 713 804** | **3 929 581** |

- **Adjara's label flips** between the files ("Autonomous Republic of Adjara" in 2014, "Adjara of Autonomous Republic" in 2024), so matching on the raw label fails.
- **"C." means city.** In the 2024 file, other city rows (C. Batumi, C. Kutaisi, C. Rustavi …) and all "… Municipality" rows are units **below** a region and must be dropped; only the 11 region rows are kept.
- **The map spells Samtskhe–Javakheti with an en dash (–)**, while Geostat uses a hyphen (-). A name join fails on this one unless `Map_key` copies the en dash.
- Abkhazia and Tskhinvali (South Ossetia) are not covered by either census. Abkhazia is a map polygon with no data rows; Tskhinvali has no separate polygon, so on the map it is part of the neighbouring regions (mostly Shida Kartli), whose census figures do not include it. Say so in the map note.
- Foreign citizens (6.6% of the 2024 population) are included in the published 2024 figures.

---

## A8. Region names: Hungary

`Region` = KSH name without the word *vármegye*. The map (HDX) writes the names **without accents**, and calls Pest "Pest megye".

| `Region` | KSH Excel label | KSH CSV code (NUTS 3) | Map name (HDX `adm1_name`) | HDX P-code | 2011 population | 2022 population |
|---|---|---|---|---|---|---|
| Budapest | Budapest | HU110 | Budapest | HU005 | 1 729 040 | 1 685 342 |
| Pest | Pest vármegye | HU120 | Pest megye | HU014 | 1 217 476 | 1 333 533 |
| Fejér | Fejér vármegye | HU211 | Fejer | HU007 | 425 847 | 419 656 |
| Komárom-Esztergom | Komárom-Esztergom vármegye | HU212 | Komarom Esztergom | HU012 | 304 568 | 300 631 |
| Veszprém | Veszprém vármegye | HU213 | Veszprem | HU019 | 351 898 | 335 361 |
| Győr-Moson-Sopron | Győr-Moson-Sopron vármegye | HU221 | Gyor Moson Sopron | HU008 | 447 985 | 465 945 |
| Vas | Vas vármegye | HU222 | Vas | HU018 | 256 629 | 249 513 |
| Zala | Zala vármegye | HU223 | Zala | HU020 | 282 179 | 260 800 |
| Baranya | Baranya vármegye | HU231 | Baranya | HU002 | 386 441 | 354 022 |
| Somogy | Somogy vármegye | HU232 | Somogy | HU015 | 317 307 | 293 470 |
| Tolna | Tolna vármegye | HU233 | Tolna | HU017 | 230 361 | 207 931 |
| Borsod-Abaúj-Zemplén | Borsod-Abaúj-Zemplén vármegye | HU311 | Borsod Abauj Zemplen | HU004 | 686 266 | 623 024 |
| Heves | Heves vármegye | HU312 | Heves | HU010 | 308 882 | 285 892 |
| Nógrád | Nógrád vármegye | HU313 | Nograd | HU013 | 202 427 | 182 459 |
| Hajdú-Bihar | Hajdú-Bihar vármegye | HU321 | Hajdu Bihar | HU009 | 546 721 | 519 141 |
| Jász-Nagykun-Szolnok | Jász-Nagykun-Szolnok vármegye | HU322 | Jasz Nagykun Szolnok | HU011 | 386 594 | 355 809 |
| Szabolcs-Szatmár-Bereg | Szabolcs-Szatmár-Bereg vármegye | HU323 | Szabolcs Szatmar Bereg | HU016 | 559 272 | 529 381 |
| Bács-Kiskun | Bács-Kiskun vármegye | HU331 | Bacs Kiskun | HU001 | 520 331 | 495 318 |
| Békés | Békés vármegye | HU332 | Bekes | HU003 | 359 948 | 315 222 |
| Csongrád-Csanád | Csongrád-Csanád vármegye | HU333 | Csongrad | HU006 | 417 456 | 391 184 |
| **Total** | | | | | **9 937 628** | **9 603 634** |

- In the Excel file, **"Budapest" and "Pest" appear twice**: once as a region (NUTS 2) and once as a county. The region rows ("Budapest" region, "Pest" without *vármegye*) have the same figures and must be dropped. So must "Magyarország" and the seven "… régió" rows.
- The map's name for Csongrád-Csanád is the old name "Csongrad".
- The HDX P-codes (HU001 …) are alphabetical and differ from the KSH NUTS codes.

---

## A9. Capital flags (both the city alone and the wider capital area)

| Country | `Capital_city` = Yes | `Capital_area` = Yes |
|---|---|---|
| Hungary | Budapest | Budapest, Pest |
| Georgia | Tbilisi | Tbilisi (no wider unit) |
| Nepal | Kathmandu | Kathmandu, Lalitpur, Bhaktapur |
| Greece | Attica | Attica (Athens has no unit of its own at NUTS 2) |
| Czechia | Prague | Prague, Central Bohemia (the region surrounding Prague, as Pest around Budapest) |

All other units: `No`.

---

## A10. Decisions for the master file

| Point | Decision |
|---|---|
| **`Map_key`** | **Map-file names**, copied exactly: the "Map name" columns of A6 (Nepal), A7 (Georgia), A8 (Hungary), A11 (Greece) and A12 (Czechia). The two dissolved Nepali polygons are named **`Nawalparasi`** and **`Rukum`** (set when dissolving), the same as their `Region` |
| Georgian `Region` names | As in A7 |
| Greek regional level | NUTS 2 (13 regions); the 2011 codes renamed to the 2021 codes; Mount Athos in Central Macedonia (A11) |
| Greek boundary file | `greece/boundaries_simplemaps_regions.geojson` (A11) |
| Czech regional level | NUTS 3 (14 regions, *kraje*); NUTS 2 would give only 8 units with up to 1.9 million people, NUTS 3 matches the Hungarian counties in size (A12) |
| Czech 2011 unknown ages | Distributed over the age groups in proportion, within region and sex (A12) |
| Province of merged Nepali districts | Larger half in 2021: Nawalparasi → Lumbini, Rukum → Karnali (A5) |
| HDX layer for Hungary and Nepal | Plain layers (`hun_admin1.geojson`, `npl_admin2.geojson`). Neighbouring countries are not drawn, so edge-matching doesn't matter |

### `Map_key` traps to watch

| Country | Trap | Example |
|---|---|---|
| Hungary | No accents, spaces instead of hyphens, "Pest megye", old name "Csongrad" | `Gyor Moson Sopron`, `Pest megye`, `Csongrad` |
| Georgia | En dash in one name; short names | `Samtskhe–Javakheti`, `Tbilisi`, `Adjara` |
| Nepal | Merged polygons renamed when dissolving | `Nawalparasi`, `Rukum` |
| Greece | Transliterated Greek names, accents in one; Athos dissolved into Central Macedonia | `Stereá Elláda`, `Kentriki Makedonia` |
| Czechia | Official Czech names with accents; the word *kraj* before or after the name; Prague is "Hlavní město Praha" | `Kraj Vysočina`, `Ústecký kraj`, `Hlavní město Praha` |

---

## A11. Region names: Greece

`Region` = the English name of the region (*periferia*, NUTS 2). The census files have only NUTS codes; the map (simplemaps) has only transliterated Greek names, one of them with accents. The 2011 file uses the **NUTS 2010** codes, the 2021 file the **NUTS 2016** codes; the borders of the 13 regions did not change, only nine codes did (NUTS 2013 recoding).

| `Region` | 2011 code (NUTS 2010) | 2021 code (NUTS 2016) | Map name (`name`) | 2011 population | 2021 population |
|---|---|---|---|---|---|
| Attica | EL30 | EL30 | Attiki | 3 828 434 | 3 814 065 |
| North Aegean | EL41 | EL41 | Voreio Aigaio | 199 231 | 194 940 |
| South Aegean | EL42 | EL42 | Notio Aigaio | 309 015 | 327 806 |
| Crete | EL43 | EL43 | Kriti | 623 065 | 624 427 |
| East Macedonia and Thrace | EL11 | EL51 | Anatoliki Makedonia kai Thraki | 608 182 | 562 200 |
| Central Macedonia | EL12 | EL52 | Kentriki Makedonia (+ `Ayion Oros`, dissolved) | 1 882 108 | 1 795 695 |
| West Macedonia | EL13 | EL53 | Dytiki Makedonia | 283 689 | 254 589 |
| Epirus | EL21 | EL54 | Ipeiros | 336 856 | 319 990 |
| Thessaly | EL14 | EL61 | Thessalia | 732 762 | 688 259 |
| Ionian Islands | EL22 | EL62 | Ionioi Nisoi | 207 855 | 204 533 |
| Western Greece | EL23 | EL63 | Dytiki Ellada | 679 796 | 648 219 |
| Central Greece | EL24 | EL64 | `Stereá Elláda` (**with accents**) | 547 390 | 508 258 |
| Peloponnese | EL25 | EL65 | Peloponnisos | 577 903 | 539 519 |
| **Total** | | | | **10 816 286** | **10 482 500** |

Populations are the sums of the age × sex cells; 2021 includes Mount Athos in Central Macedonia.

- **Mount Athos** (*Agio Oros*, a self-governed monastic community, men only). **2011:** included in Central Macedonia (`EL12`, Chalkidiki `EL127`) by the source, for confidentiality reasons (flag `d`); its own codes `ELS`, `ELSS`, `ELSSS` hold only `:`, and `ELZZ` is 0. **2021:** published on its own as `ELZ` / `ELZZ` / `ELZZZ` (1 744 men in the total row, 1 757 when the age cells are added up). The notebook adds the 2021 cells to Central Macedonia, and dissolves the map's separate `Ayion Oros` shape into `Kentriki Makedonia`.
- **Do not use NUTS 3:** between the two files Attica was split from 1 unit (`EL300`) into 7, and some units in Epirus and the Peloponnese were merged, so the 51 units of 2011 and the 52 of 2021 do not match one to one.
- **2021 is not exactly additive:** the age × sex cells differ from the published totals by up to about 20 persons per region (13 nationally), most likely because of ELSTAT's confidentiality adjustment. The output is built from the cells.
- The CARTO-based file `greece/not_used/boundaries_carto_regions.geojson` (13 regions, English names) is **not used**: its regions overlap slightly (about 1.7 km² between Western Greece and the Peloponnese), so the borders cannot be simplified without gaps or overlaps.

---

## A12. Region names: Czechia

`Region` = the short English name of the region (*kraj*, NUTS 3). The census files have only NUTS codes; the map (ČSÚ) has the codes and the official Czech names, which are used as `Map_key`. The NUTS 3 codes and borders are the same in both censuses.

| `Region` | NUTS 3 code | Map name (`naz_kraj`) | 2011 unknown age | 2011 population | 2021 population | Change |
|---|---|---|---|---|---|---|
| Prague | CZ010 | Hlavní město Praha | 5 824 | 1 268 796 | 1 301 432 | +2.6 % |
| Central Bohemia | CZ020 | Středočeský kraj | 3 976 | 1 289 211 | 1 415 463 | +9.8 % |
| South Bohemia | CZ031 | Jihočeský kraj | 2 030 | 628 336 | 631 803 | +0.6 % |
| Plzeň | CZ032 | Plzeňský kraj | 1 730 | 570 401 | 581 436 | +1.9 % |
| Karlovy Vary | CZ041 | Karlovarský kraj | 1 418 | 295 595 | 279 103 | −5.6 % |
| Ústí nad Labem | CZ042 | Ústecký kraj | 4 012 | 808 961 | 789 098 | −2.5 % |
| Liberec | CZ051 | Liberecký kraj | 1 626 | 432 439 | 435 220 | +0.6 % |
| Hradec Králové | CZ052 | Královéhradecký kraj | 1 871 | 547 916 | 538 303 | −1.8 % |
| Pardubice | CZ053 | Pardubický kraj | 1 661 | 511 627 | 510 037 | −0.3 % |
| Vysočina | CZ063 | Kraj Vysočina | 1 363 | 505 565 | 497 661 | −1.6 % |
| South Moravia | CZ064 | Jihomoravský kraj | 3 169 | 1 163 508 | 1 197 651 | +2.9 % |
| Olomouc | CZ071 | Olomoucký kraj | 1 809 | 628 427 | 619 788 | −1.4 % |
| Zlín | CZ072 | Zlínský kraj | 1 337 | 579 944 | 564 331 | −2.7 % |
| Moravia-Silesia | CZ080 | Moravskoslezský kraj | 3 801 | 1 205 834 | 1 162 841 | −3.6 % |
| **Total** | | | **35 627** | **10 436 560** | **10 524 167** | **+0.8 %** |

Populations are the published totals (2011 including the persons of unknown age, which the notebook allocates to the age groups).

- **Unknown age (2011):** the 2011 dataset counts people who did not state their age in the totals, but has no "unknown" age row, so the age cells add up to 35 627 persons less than the totals. The notebook distributes them over the 21 published age groups of their region and sex in proportion to each group's size, using whole persons (rounded down, the rest to the largest remainders). This assumes they have the same age structure as the rest of their region and sex; it keeps every total exact, and changes each age group by about 0.3 %. 2021 has no unknown ages in the published cells.
- **Two providers:** 2011 is taken from the Eurostat dataset `cens_11ag_r3`, because a Census Hub export of hypercube HC46 for Czechia 2011 held only zeros (it was discarded). 2021 is taken from the Census Hub (HC02); its totals equal those of ČSÚ's own census 2021 open data (`sldb2021_vek5_pohlavi.csv`) in every region.
- **`CZZZZ`** (extra-regio) in the 2021 file holds only zeros and is dropped.
- **Why NUTS 3:** the 14 regions have 0.28–1.42 million inhabitants, close to the Hungarian counties and Budapest (0.18–1.73 million). NUTS 2 would give only 8 units.
- **Capital area:** Prague is a region of its own; Central Bohemia surrounds it completely and holds most of its suburbs, so both are `Capital_area` (A9).
