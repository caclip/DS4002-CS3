# Data Summary
Our raw data is the City of Philadelphia's Real Estate Transfers dataset [1], downloaded from OpenDataPhilly as a single CSV of every document recorded in the city since December 1999. Each row is one recorded document for one property, such as a deed or a mortgage, described by 47 variables, including the document type, document date, ZIP code, and adjusted cash consideration [1]. The file we downloaded has 5,171,819 rows. From it I built a monthly series of median home sale prices for the 19147 ZIP code (Queen Village, Bella Vista, Pennsport, and nearby neighborhoods [2]) covering January 2000 to December 2015: 192 months. After cleaning, 12,874 deeds remain. No buyer or seller names appear in any file we publish. The repository stores the derived cleaned monthly series used for modeling at `DATA/rtt_19147_monthly.csv`.

# Downloading the Raw Data
To download the raw data, look at `data_download_instructions.md` for instructions.

# Provenance
Philadelphia's Department of Records records every deed filed in the city and collects the realty transfer tax on property transfers. The city matches each property to its address system, which assigns the ZIP code, gives each property in a multi-property transaction its own row with an equal share of the price, and publishes the records monthly back to December 6, 1999 [3], [1]. I downloaded the all-years CSV from OpenDataPhilly on 10/12/2026 and cleaned it with pandas [4] in `SCRIPTS/code.ipynb`. The script keeps only deeds dated January 1, 2000 through December 31, 2015 whose ZIP code starts with 19147 (so ZIP+4 codes are included). It then removes records with no price, records below a $10,000 price floor, same-day groups of two or more deeds that share one identical price (bulk or multi-property sales), and sales more than three standard deviations from their year's mean log price. The script then takes each month's median adjusted cash consideration and sale count, fills any month with no sales by linear interpolation, and writes the result to `rtt_19147_monthly.csv`.

# License
The data falls under the City of Philadelphia License [5]: the city keeps all rights, provides the data as is with no warranty, and holds users responsible for how they use it. We credit the City of Philadelphia, Department of Records, as the source. Our code is released separately under the MIT License (see `LICENSE.md`), which does not apply to the data.

# Ethical Statement
The city's records name buyers and sellers. We never analyze those fields and drop them during cleaning. The cleaned file keeps each deed's street address and price, which the city already publishes, but no names, and our analysis uses only ZIP-wide monthly medians. Our forecasts describe a ZIP-wide median, not the value of any one home, and should not be taken as financial advice.

# Data Dictionary
## Raw data: `rtt_summary.csv` (not stored in the repository)
The raw file has 47 variables; only the four below are used in cleaning.

| Feature | Type | Description | Values / Range | Missing | Uncertainty |
|:---|:---|:---|:---|:---|:---|
| document_type | String | Kind of recorded document [1] | 35 categories (e.g., DEED, MORTGAGE) | 0 | Some. Includes several deed variants (e.g., Sheriff Deed, Deed of Condemnation); only plain DEED records are kept. |
| document_date | POSIXct | Date written on the document [1] | 59,635 unique date-times, format YYYY-MM-DD HH:MM:SS UTC | 4,002,278 | A lot. Includes impossible dates from year 1016 to year 9798; dates outside 2000–2015 are removed. |
| zip_code | String | 5-digit ZIP or ZIP+4 code of the property | 45,797 unique codes | 321,921 | ZIP+4 codes are stored separately from their 5-digit code, so we match on codes that start with 19147. |
| adjusted_cash_consideration | Numeric | Cash price paid in USD, divided by the number of properties on the document [1] | $0 to $5,975,000,000 | 3,207,293 | Includes values that cannot be market sales, such as $0 and $1 deeds (mostly tax-exempt transfers, e.g., between family members [6]); handled with the price floor and outlier rules above. |

## `rtt_19147_monthly.csv`
The final series used for modeling: one row per month, 216 rows (January 1999 to December 2015), with 4 columns.

| Feature | Type | Description | Values / Range | Missing | Uncertainty |
|:---|:---|:---|:---|:---|:---|
| month_year | String (YYYY-MM) | Month and year of the deeds | 2000-01 to 2016-12 | 0 | None. One row per month, no duplicates. |
| median_price | Numeric | Median adjusted cash consideration of that month's deeds, in USD; months with no deeds are filled by linear interpolation. This is the column the model uses. | $70,000 to $429,500; median 268,125 | 0 | From 2000 on, every month has at least 22 deeds (fewest in 2009-01). |
| sale_count | Integer | Number of deeds used to compute the month's median | 22 to 127; median 65.50 | 0 | Counts sales left after cleaning, not every sale in the ZIP code. |
| interpolated | Boolean | True if the month had no deeds and its median_price was interpolated | True for 0 months | 0 | None. |

# References

[1] City of Philadelphia, "Real Estate Transfer Tax Documents (RTT Summary)," Metadata Catalog. [Online]. Available: https://metadata.phila.gov/#home/datasetdetails/5a04b8d39202605970a7457d/representationdetails/5a04b8d39202605970a74581/ [Accessed Oct. 13, 2026].

[2] Statistical Atlas, "ZIP Code 19147, Pennsylvania (ZIP Code)." [Online]. Available: https://statisticalatlas.com/zip/19147/Overview [Accessed Oct. 13, 2026].

[3] City of Philadelphia, Department of Records, "Real estate transfers," OpenDataPhilly. [Online]. Available: https://opendataphilly.org/datasets/real-estate-transfers/ [Accessed Oct. 13, 2026].

[4] pandas development team, "pandas - Python Data Analysis Library," pandas, 2026. [Online]. Available: https://pandas.pydata.org/ [Accessed Oct. 15, 2026].

[5] City of Philadelphia, "What are the terms of use?," Metadata Catalog Help. [Online]. Available: https://metadata.phila.gov/#help/help-faqs/what-are-the-terms-of-use/ [Accessed Oct. 13, 2026].

[6] City of Philadelphia, "Realty transfer tax," phila.gov. [Online]. Available: https://www.phila.gov/services/payments-assistance-taxes/property-taxes/realty-transfer-tax [Accessed Oct. 14, 2026].
