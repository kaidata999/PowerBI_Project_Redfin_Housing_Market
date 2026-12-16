# U.S. Housing Market Dashboard (Power BI): Boston · Chicago · Los Angeles · New York
 
An interactive **Power BI** dashboard comparing residential real estate across four major U.S. metro areas, built from **Redfin** listing exports. It covers both **active listings** and **sales from the past 12 months** (Dec 2024 – Dec 2025). The report looks at pricing by location, property mix, housing age, sales over time and the factors behind price.
 
---
 
## Dataset
 
| | |
|---|---|
| **Source** | Redfin "Download All" exports (MLS listings), Dec 2025 |
| **Files** | 8 CSVs: an `active` and an `inactive` (sold) file for each metro area |
| **Rows after cleaning** | **2,415** properties |
| **Metro areas** | Boston (700) · Chicago (700) · Los Angeles (546) · New York (469) |
| **Status** | Active 1,295 · Sold 1,096 · Pre On-Market 24 |
| **Main property types** | Condo/Co-op, Single Family, Multi-Family (2-4 and 5+ units), Townhouse |
 
```
dataset/
├── redfin_..._boston_active.csv      redfin_..._boston_inactive.csv
├── redfin_..._chicago_active.csv     redfin_..._chicago_inactive.csv
├── redfin_..._los_active.csv         redfin_..._los_inactive.csv
└── redfin_..._newyork_active.csv     redfin_..._newyork_inactive.csv
house_market.pbix
```
 
> **Data notice:** the listing data comes from Redfin and the underlying MLSs. It is included only for personal, non-commercial demonstration, is **not** covered by any license in this repository, and remains the property of Redfin and the respective MLSs.
 
---
 
## Data Preparation (Power Query)
 
The 8 source files are loaded as separate queries, cleaned and **appended** into one fact table, `house_market`.
 
**Cleaning**
- Skipped Redfin's disclaimer row, removed blank rows, and **de-duplicated on `MLS#`**
- Removed columns that weren't needed (`URL`, `FAVORITE`, `INTERESTED`, `LOCATION`, the open-house times)
- Fixed the data types (dates, integers, MLS# as text) and renamed `$/SQUARE FEET` to `SQUARE FEET UNIT PRICE`
- Cleaned and trimmed the text fields; replaced blank `ADDRESS` with `unknown`, blank `STATUS` on past sales with `Sold`, and blank `SOURCE` with `Unknown`
- **Fixed ZIP codes**: restored the leading zero on Massachusetts ZIPs (for example `2116 → 02116`), which was lost when the column was read as an integer
 
**Feature engineering: bucket columns for consistent segmentation**
 
| Column | Buckets |
|---|---|
| `Beds_Buckets` | 0, 1, 2, 3, 4, 5, 5+, unknown |
| `Baths Buckets` | <1, 1–1.5, 2–2.5, 3–3.5, 4+, unknown |
| `Sqft Buckets` | <800, 800–1199, 1200–1799, 1800–2499, 2500+ |
| `Lot Size Buckets` | <5k, 5k–10k, 10k–20k, 20k+ |
| `Year Built Buckets` | pre-1949, 1950s … 2000s, 2010+ |
| `DOM Buckets` (days on market) | 0–7, 8–30, 31–60, 60–90, 90+ |
| `City_Area_Buckets` | Boston_Area, Chicago_Area, Los Angeles_Area, New York Area (derived from the state) |
 
**DAX**
```DAX
ct_property    = COUNTROWS(house_market)
Year_SoldDate  = YEAR(house_market[SOLD DATE])
Month_SoldDate = MONTH(house_market[SOLD DATE])
```
 
---
 
## Report Pages
 
| # | Page | Visuals | Purpose |
|---|---|---|---|
| 1 | **Average Price Map** | ArcGIS map of average price by ZIP · column chart by city area → city (drill-down) · detail table · slicers for city area and sale type | Where are homes most expensive? |
| 2 | **Average Price Diagram** | Average price by location, by house age and by property type | How do location, age and type affect price? |
| 3 | **Market Composition: Bedrooms and Bathrooms** | Bar charts of bedroom and bathroom buckets · total-property KPI card · city-area slicer | What does each market's housing stock look like? |
| 4 | **Market Composition: House Age** | Donut chart of age distribution · stacked columns of age by city area · slicers | How old is the housing stock in each metro? |
| 5 | **Time-Series** | Properties sold over time (year → quarter → month drill-down) · KPI card · city-area slicer | When did sales happen? |
| 6 | **Relations** | Scatter plots: **size vs price**, **year built vs price**, **listing price vs days on market**, coloured by city area | What drives price and time on market? |
 
---
 
## Sample Insights
- **Median price by metro** (all listings in the model): Los Angeles ≈ **$960K**, Boston ≈ **$850K**, New York ≈ **$849K**, Chicago ≈ **$390K**. Chicago is the most affordable of the four by a wide margin.
- **Condo/Co-op** is the most common property type overall (about 44% of listings), followed by single-family homes.
- The scatter plots show the expected **positive relationship between size and price**, with a different price level for each metro.
 
---
 
## How to Use
1. Clone the repository and open `house_market.pbix` in **Power BI Desktop**.
2. If you want to refresh the data, update the CSV path under **Transform data → Data source settings** to your local `dataset/` folder. The queries currently point to the author's local path.
3. Use the **City Area** and **Sale Type** slicers to filter each page.
 
To pull fresh data, run a search on Redfin for each city and use **Download All** under the results. Use the *For Sale* filter for active listings and *Sold → last 1 year* for past sales.
 
---
 
## Future Enhancements
- **Page design optimization**: a consistent layout, colour theme and visual hierarchy across all pages; clearer titles and tooltips; bookmarks and page navigation buttons for a smoother user experience.
- **Deeper drill-down analysis**:
  - drill through from a metro area to a city, then a ZIP code, then individual properties, using dedicated drill-through pages;
  - break price and days on market down further by property type, bedroom count and house age within each city;
  - compare active listing prices with recent sold prices to show market momentum by area.
 
---
 
## Skills Demonstrated
- Combining multiple sources (append) and de-duplicating them in **Power Query (M)**
- Data cleaning: type handling, null handling, text normalisation, fixing ZIP leading zeros
- **Feature engineering** with custom bucket columns
- **DAX** measures and calculated columns; date hierarchies for drill-down
- **Geospatial visualisation** with ArcGIS for Power BI
- Interactive report design with slicers, drill-downs, KPI cards and scatter analysis
 
---
 
## Tech Stack
**Power BI Desktop** · **Power Query (M)** · **DAX** · **ArcGIS for Power BI** · Redfin data
 
