# Book Bans on the Map: The Districts Behind the Numbers

**Story map:** [https://storymaps.arcgis.com/stories/c35d0186af4844189690e187b9e4cb9c]

This project maps school book bans during the 2024-25 school year and the corresponding districts' demographics. It uses ArcGIS Pro (Jupyter notebook), the Census Data API, and ArcGIS Online. The story map presents the results. This repository holds the code and the associated tables.

## Overview

The analysis starts with a table of 86 school districts that had documented book bans (district name, state, number of books banned). It then:

1. Matches each district to its official NCES ID and joins the counts to NCES school district boundaries.
2. Adds American Community Survey (ACS) estimates for income, education and race and ethnicity.
3. Maps the bans and the demographics.
4. Compares districts with the most bans per resident against their state averages in Florida, Tennessee and Texas, and across all 22 states.
5. Publishes the layers to ArcGIS Online for the story map.

The code is in two notebooks, run in order: `01_prepare_ban_data.ipynb` (district boundaries, matching the ban table to district IDs, join) and `02_demographics_analysis_publish.ipynb` (Census demographics, analysis, publishing). The story map itself was assembled in the ArcGIS StoryMaps builder, so its text, layout and legends are not in the code.

## Data sources

| Data | Source |
|---|---|
| Book bans, 2024-25 | [PEN America Index of School Book Bans - 2024-25: District Level Index](https://pen.org/book-bans/pen-america-index-of-school-book-bans-2024-2025/). Transcribed by hand from the source's Airtable into a spreadsheet, one row per district (State, District, Number of Books Banned 2024-25). |
| School district boundaries, SY 2024-25 | [NCES EDGE school district boundaries](https://nces.ed.gov/programs/edge/geographic/districtboundaries) (also on [Data.gov](https://catalog.data.gov/dataset/school-district-composites-sy-2024-25-tl-25)) |
| Demographics | [American Community Survey 5-year estimates, 2020-2024](https://www.census.gov/data/developers/data-sets/acs-5year/2024.html), via the Census Data API. Geography changes: [2024 table and geography changes](https://cdn.www.census.gov/programs-surveys/acs/technical-documentation/table-and-geography-changes/2024/5-year.html) |
| State outlines | Esri Living Atlas, USA States Generalized Boundaries |

ACS tables used: B19013 (median household income), B15003 (educational attainment), B03002 (Hispanic or Latino origin by race), B01003 (total population).

*This product uses the Census Bureau Data API but is not endorsed or certified by the Census Bureau.*

## Methods in brief

- **Joining.** Ban-table district names don't always match official district names, so each was matched to an NCES district ID within its own state using fuzzy name matching, then checked by hand. Joins use the 7-character NCES ID, not the name, because district names repeat (Texas has two Highland Park ISDs) and rarely match official names.
- **Bans per 1,000 residents.** Books banned divided by district population, times 1,000. This puts small and large districts on one scale.
- **High-rate districts.** Among districts with a documented ban and at least 5,000 residents, the top quartile by bans per 1,000. In the focus states the cutoff is set within each state. In the 22-state comparison it is one national cutoff.
- **State averages.** Population-weighted averages over every district in the state, including districts with no documented ban.
- **Pooled comparison.** Each district's value minus its own state's average, grouped as high-rate, other ban districts, and no recorded ban. Medians are reported because a few unusual districts pull the means.
- **"Not white non-Hispanic"** means residents who are not both white and non-Hispanic: Hispanic residents plus residents of any other racial group. Labeled as "Residents of Color" in the tables. 
- **Placeholders.** Census "School District Not Defined" polygons (ID ending in `99997`) are excluded.

## Main findings

Medians of each district's difference from its state average (full tables in `outputs/`):

| Group | Districts | Median income | Bachelor's degree or higher | Residents of color |
|---|---|---|---|---|
| High-rate | 22 | +$10,266 | +0.1 points | -10.9 points |
| Other ban districts | 64 | +$2,176 | +2.0 points | -10.4 points |
| No recorded ban | 5,331 | -$11,318 | -11.7 points | -12.9 points |

Districts with documented bans tended to have higher incomes than their state averages and were somewhat less diverse than their state averages. Districts with no recorded ban tended to have lower incomes and education levels. Results for Black and Hispanic populations were inconsistent across measures and are not interpreted.

## Limitations

- "No recorded ban" means none in the dataset, not that none occurred.
- The no-ban group is mostly small districts, so district size may explain part of the gap.
- These are district-level associations. They do not describe individuals or show cause.
- ACS 2020-2024 averages overlap the 2024-25 ban year but do not match it exactly. ACS estimates for small districts are imprecise, and margins of error were not used.
- The Tennessee and Texas high-rate groups have two districts each, so they are case profiles, not statistics.
- Very small districts can have extreme rates (for example, Union County, Florida)

## Repository contents

```
01_prepare_ban_data.ipynb                 boundaries, ID matching, join
02_demographics_analysis_publish.ipynb    ACS demographics, analysis, publishing
outputs/                                  CSV tables produced by the notebooks
layer_backups/                            saved layer styling (.lyrx), including books_banned.lyrx for the centroid layer
.gitignore
README.md
```

## How to run

1. Install ArcGIS Pro (with a license). The notebook uses `arcpy` and the `arcgis` package that come with it.
2. Create a new Pro project and open a notebook inside it.
3. Download the inputs into the project folder:
   - the NCES EDGE district boundary shapefile, unzipped into a folder named `EDGE_SCHOOLDISTRICT_TL25_SY2425` (keep all of its files together, including `.dbf`, `.shx` and `.prj`)
   - the ban table as `2425 US Book Bans.xlsx` with columns State, School District, Number of Books Banned 2024-25 (in that order)
4. Get a free [Census API key](https://api.census.gov/data/key_signup.html). Either set it as an environment variable named `CENSUS_API_KEY`, or save it alone in a file called `census_key.txt` in the project folder (git-ignored). Do not paste it into a notebook.
5. Sign in to ArcGIS Online in Pro (only needed for publishing, section 6 of notebook 02).
6. Run notebook 01 from top to bottom, pausing to review the district matches in `bans_review.xlsx`, then run notebook 02 in the same project.

Geodatabase outputs are overwritten when the notebooks are rerun, and the match review file is never overwritten once it exists.

## Credits

Created by Matilda Krell, Pratt Institute School of Information.
