# NYC Flight Price Analysis 2024

## Overview
Analysis of domestic flight pricing from NYC-area airports (JFK, LGA, EWR) using real government data from the U.S. Bureau of Transportation Statistics.

The full write-up is in [NYC Flight Price Analysis.pdf](NYC%20Flight%20Price%20Analysis.pdf).

## Key Findings
- LGA is $129 cheaper than JFK on average across the 10 most popular routes in 2024, but almost all of that gap comes from LA and San Francisco. On the other eight routes the two airports are within $35 of each other.
- MCO, BNA and ATL are the most affordable of the popular destinations from NYC
- Among the five largest airlines, Southwest (WN) is the cheapest, about $100 less than the next. Only the budget airlines Spirit (NK) and Frontier (F9) are cheaper, at $122, and they sold 9% of top-route tickets
- Q3 (July-September) offers the lowest average fares despite being peak summer travel season

## Tools Used
- R (data cleaning and preparation)
- Microsoft Excel (analysis and dashboard)

## Data Source
U.S. Bureau of Transportation Statistics DB1B Market Survey, 2024 Q1-Q4: a 10% sample of all domestic airline tickets sold in 2024, filtered to flights leaving JFK, LGA and EWR.

The quarterly files were downloaded with a New York State filter, which leaves out most Newark (EWR) flights because Newark is in New Jersey. EWR is under 1% of the rows, so the airport comparison is JFK vs LGA.

## Methodology
The raw data consisted of four quarterly CSV files from the BTS DB1B Market Survey totaling about 675 MB. Data was loaded and processed in R using the vroom and dplyr packages.

Cleaning steps performed in R:
- Loaded all four quarterly files and combined into a single dataframe (3.1M rows)
- Filtered to flights originating from JFK, LGA, and EWR only
- Removed rows with zero fares or zero passengers
- Removed outlier fares below $30 and above $2,000
- Exported a cleaned 34MB CSV for analysis (970,961 rows)

Analysis performed in Excel:
- Built pivot tables analyzing average fare by destination, quarter, origin airport, and airline
- Focused analysis on top 10 most popular destinations by ticket count
- Key comparison: JFK vs LGA pricing across identical routes
- Compared airlines overall and route by route: Southwest was cheapest or tied for cheapest of the five largest airlines on 7 of the 9 top routes it flies

## Files
- `Travel Pricing Analysis.Rmd` - R cleaning script
- `nyc_flights_2024.csv` - cleaned dataset (970,961 rows)
- `NYC Travel Workbook.xlsx` - main workbook with the raw data, pivot tables and dashboard
- `Analysis Sheet.xlsx` / `Dashboard Sheet.xlsx` - the pivot tables and dashboard on their own
- `NYC Flight Price Analysis.pdf` - full report

The four raw quarterly files (q1-q4.csv) are not included because each is over GitHub's 100MB limit. They can be downloaded from the BTS DB1B Market table for 2024, filtered to New York State as described above.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)
