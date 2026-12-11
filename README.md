# Book Bans on the Map: The Districts Behind the Numbers

**Story map:** https://storymaps.arcgis.com/stories/c35d0186af4844189690e187b9e4cb9c 

This project maps public school book bans from the 2024-25 school year and the demographics of their corresponding school districts. It uses ArcGIS Pro (Jupyter notebook), the Census Data API, and ArcGIS Online. The story map presents the results. This repository holds the code and the tables behind the storymap.

## Overview

The analysis starts with a table of 86 school districts that had documented book bans in the 2024-25 school year (district name, state, number of books banned). All book ban data comes from the PEN America Index of School Book Bans - 2024-2025. After getting the book ban data, the analysis then:

1. Matches each district to its official NCES ID and joins the counts to NCES school district boundaries.
2. Adds American Community Survey (ACS) estimates for income, education level, and race and ethnicity.
3. Maps the bans and the demographics.
4. Compares districts with the most bans per resident against their state averages in Florida, Tennessee and Texas (the states with the most bans in 2024-25), and across all 22 states.
5. Publishes the layers to ArcGIS Online for the story map.

Everything up to publishing is in `book_bans_analysis.ipynb`. The story map itself was created in the ArcGIS StoryMaps builder, so its text, layout and legends are not in the code.

## Data sources

| Data | Source |
|---|---|
| Book bans, 2024-25 | [PEN America Index of School Book Bans - 2024-2025: District Level Index (count of bans per district)](https://pen.org/book-bans/pen-america-index-of-school-book-bans-2024-2025/) |
| School district boundaries, SY 2024-25 | [NCES EDGE school district boundaries](https://nces.ed.gov/programs/edge/geographic/districtboundaries) (also on [Data.gov](https://catalog.data.gov/dataset/school-district-composites-sy-2024-25-tl-25)) |
| Demographics | [American Community Survey 5-year estimates, 2020-2024](https://www.census.gov/data/developers/data-sets/acs-5year/2024.html), via the Census Data API. Geography changes: [2024 table and geography changes](https://cdn.www.census.gov/programs-surveys/acs/technical-documentation/table-and-geography-changes/2024/5-year.html) |
| State outlines | Esri Living Atlas, USA States Generalized Boundaries |

ACS tables used: B19013 (median household income), B15003 (educational attainment), B03002 (Hispanic or Latino origin by race), B01003 (total population).

*This product uses the Census Bureau Data API but is not endorsed or certified by the Census Bureau.*

## Methods in brief

- **Joining.** Ban-table district names don't always match official district names, so each was matched to an NCES district ID within its own state using fuzzy name matching, then checked by hand. Joins use the 7-character NCES ID.
- **Bans per 1,000 residents.** Books banned divided by district population (resident population, not enrollment population), times 1,000. This puts small and large districts on one scale.
- **High-rate districts.** Among districts with a documented ban and at least 5,000 residents, the top quartile by bans per 1,000. In Texas, Florida, and Tennessee, the cutoff is set within each state. In the 22-state comparison it is one national cutoff.
- **State averages.** Population-weighted averages over every district in the state, including districts with no documented ban.
- **Pooled comparison.** Each district's value minus its own state's average, grouped as high-rate, other ban districts, and no recorded ban. Medians are reported because a few unusual districts pull the means.
- **"Not white non-Hispanic"** means residents who are not both white and non-Hispanic: Hispanic residents plus residents of any other racial group. Labeled as "Residents of Color" in the story map.
- **Placeholders.** Census "School District Not Defined" polygons (ID ending in `99997`) are excluded.

## Main findings

Medians of each district's difference from its state average (full tables in `outputs/`):

| Group | Districts | Median income | Bachelor's degree or higher | Residents of color |
|---|---|---|---|---|
| High-rate | 22 | +$10,266 | +0.1 points | -10.9 points |
| Other ban districts | 64 | +$2,176 | +2.0 points | -10.4 points |
| No recorded ban | 5,331 | -$11,318 | -11.7 points | -12.9 points |

Districts with documented bans tended to have higher incomes than their state averages and were somewhat less diverse than their state averages. Districts with no recorded ban tended to have lower incomes and education levels. 

## Limitations

- "No recorded ban" means none in the dataset, not that none occurred.
- The no-ban group is mostly small districts, so district size may explain part of the gap.
- These are district-level associations. They do not describe individuals or show cause.
- ACS 2020-2024 averages overlap the 2024-25 ban year but do not match it exactly. ACS estimates for small districts are imprecise, and margins of error were not used.
- The Tennessee and Texas high-rate groups have two districts each, so they are case profiles, not statistics.
- Very small districts can have extreme rates. Union County, Florida is one example.
- Small sample size overall - only 86 districts banned books in 2024-25, although the number of individual bans is high. 

## Repository contents

```
book_bans_analysis.ipynb     the full workflow, in order
outputs/                     CSV tables produced by the notebook
symbology/                   saved layer styling (.lyrx), optional
data/                        put input files here or in your Pro project folder (not tracked)
.gitignore
README.md
```

## How to run

1. Install ArcGIS Pro (with a license). The notebook uses `arcpy` and the `arcgis` package that come with it.
2. Create a new Pro project and open a new notebook inside it.
3. Download the inputs into the project folder:
   - the NCES EDGE district boundary shapefile 
   - the ban table as `book_bans_original.xlsx` with columns State, School District, Number of Books Banned
4. Get a free [Census API key](https://api.census.gov/data/key_signup.html) and set it as an environment variable named `CENSUS_API_KEY`.
5. Sign in to ArcGIS Online in Pro (only needed for publishing, section 6).
6. Run the notebook from top to bottom. Pause at section 2 to review the district matches in `bans_review.xlsx`.

The notebook is written to be rerun: geodatabase outputs are overwritten, and the match review file is never overwritten once it exists.

## Credits

Created by Matilda Krell, Pratt Institute School of Information. 
