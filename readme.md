# Seattle Housing Price Dashboard

An interactive Tableau dashboard analyzing residential listing prices across Seattle by bedroom count, zipcode, and time.

![Dashboard Preview](dashboard-preview.png)

## Overview

This project explores how home/listing prices vary by:
- Number of bedrooms
- Zipcode (geographic distribution)
- Time (weekly price trends across 2016)

## Key Insights

- **Price scales with bedroom count** — average price rises from ~$96K (1 bedroom) to ~$585K (6 bedrooms).
- **98119 has the highest average price** among all zipcodes, followed by 98109 and 98199.
- **Prices climbed steadily through 2016**, rising sharply in Q1–Q2 before leveling off in the second half of the year.
- Listings are heavily concentrated in the 1–2 bedroom range (1,811 and 483 listings respectively), while 5–6 bedroom homes are rare (20 and 5 listings).

## Dashboard Contents

| Sheet | Description |
|---|---|
| Avg Price per Bedroom | Bar chart of average price by number of bedrooms |
| Distinct Count of Bedroom Listings | Breakdown of listing volume by bedroom count |
| Price per Zipcode (Map) | Filled map showing average price across Seattle zipcodes |
| Price by Zipcode | Ranked bar chart of average price, highest to lowest zipcode |
| Revenue for Year | Weekly price trend line across 2016 |

## Tools Used

- **Tableau Desktop / Tableau Public** for data visualization and dashboard design
- Data cleaned and geocoded using Tableau's built-in geographic roles (Country → State/Province → Zipcode hierarchy) to ensure accurate map plotting

## Data Source

https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset

## Files in This Repo

- `Tableau-Full-Project.twbx` — Packaged Tableau workbook (includes data)
- `dashboard-preview.png` — Static screenshot of the dashboard
- `README.md` — This file

## How to View

1. Download the `.twbx` file from this repo.
2. Open it using [Tableau Reader](https://www.tableau.com/products/reader) (free, no license needed) or [Tableau Desktop](https://www.tableau.com/products/desktop) if you already have it installed.
3. Explore interactively — filters, tooltips, and the map all work the same as in the original workbook.

## Author
Sujal sao