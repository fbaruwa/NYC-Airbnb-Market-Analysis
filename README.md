# NYC Airbnb Market Analysis

## Project Overview

This project analyzes Airbnb listings across New York City using Python, Pandas, SQL, and SQLite to examine pricing patterns, geographic distribution, property characteristics, and licensing trends across the five boroughs.

Developed as part of CIS 9650 at Baruch College's Zicklin School of Business.

## Project Highlights

- 29,918 Airbnb listings analyzed
- 32 cleaned data attributes
- Five NYC boroughs examined
- Relational database implemented using SQLite
- Automated data collection, cleaning, analysis, and visualization

## Technical Skills

- Python
- Pandas
- SQL
- SQLite
- NumPy
- Matplotlib
- BeautifulSoup
- Google Colab
- Database Management
- Exploratory Data Analysis

## My Individual Contributions

My primary responsibility within this collaborative project was database management and SQL analysis.

- Developed a SQLite database containing 29,918 Airbnb listings and 32 data attributes.
- Integrated the cleaned dataset into a structured database using Python and Pandas.
- Executed SQL aggregation queries to examine listing distribution and average listed prices across NYC boroughs.
- Prepared the database for downstream statistical analysis and visualization.
- Supported a reproducible analytical workflow through structured data storage and retrieval.

## Key Findings

| Borough | Total Listings | Average Listed Price |
|---|---:|---:|
| Manhattan | 13,681 | $443.77 |
| Brooklyn | 10,290 | $218.82 |
| Queens | 4,637 | $180.23 |
| Bronx | 989 | $153.76 |
| Staten Island | 321 | $140.21 |

Manhattan recorded the highest average listed price and the largest number of listings among the five boroughs.

Average prices were calculated using listings with available price information.

## Data Visualizations

### Average Price by Borough

![Average Price by Borough](avg_price_by_borough.png)

### Listing Distribution by Borough

![Listings by Borough](listings_by_borough.png)

### Geographic Distribution

![NYC Airbnb Listing Map](listing_map.png)

### Price Distribution

![Price Distribution](price_distribution.png)

### Short Stays by License Status

![Short Stays by License](short_stays_by_license.png)

## Project Files

- [Python Analysis Notebook](CIS9650_Group13_NYC_Airbnb_Final_Project_.ipynb)
- [Cleaned Airbnb Dataset](nyc_airbnb_cleaned.csv)
- [SQLite Database](nyc_airbnb.sqlite)

## Reproducing the Analysis

Open the Python notebook in Google Colab or Jupyter Notebook and execute the cells in order to reproduce the data collection, cleaning, database creation, analysis, and visualizations, subject to source data availability.

## Data Source

[Inside Airbnb](https://insideairbnb.com/get-the-data/)

New York City dataset — September 14, 2026 snapshot.

## Acknowledgments

This project was completed collaboratively by Group 13 as part of the CIS 9650 course at Baruch College. My primary contributions focused on database management, SQLite implementation, and SQL analysis.

## Author

**Fateen Baruwa**

M.S. Artificial Intelligence & Business Analytics — Baruch College

B.S. Business Finance — CUNY College of Staten Island
