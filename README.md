# Case Study: When Should My Parents Sell?

**Class:** DS 4002 at the University of Virginia

**Creator:** Caroline Clippinger

## Contents of This Repository

This repository holds the data and code for the Cast Study. You will clean downloaded data from the City of Philadelphia's public Real Estate Transfers records to build a time series of monthly median home values for Philadelphia's 19147 ZIP code, then fit a SARIMA model in R to the 2000–2015 data and forecast a 36-month horizon up until the last day of 2018. The goal is to choose which of the two potential SARIMA models is best, weigh their limitations, compare to a seasonal naive baseline, and make a final recommendation regarding whether your parents should sell their home now or later. 

- `DATA/` holds the instructions for downloading the raw data, the final monthly series for analysis, and the data's metadata.
- `SCRIPTS/` holds the Python notebook that cleans the data and the R Markdown file for analysis.
- `RESOURCES/` holds helpful files to read before starting the case study.

## Section 1: Software and Platform

**Software**
- Python 3 (run in Google Colab) for downloading, cleaning, and aggregating the data
- R 4.5.3 (run in RStudio) for the SARIMA analysis

**Python packages**

*Note: Installation should not be necessary if using Google Colab.*

| Package | Version | Used for |
|---|---|---|
| `pandas` | 2.3.2 | Reading, filtering, and aggregating the CSV |
| `numpy` | 2.3.3 | Log prices and outlier calculations |

**R packages**

| Package | Version | Used for |
|---|---|---|
| `forecast` | 9.0.2 | `auto.arima`, `forecast`, `snaive`, `checkresiduals`, `BoxCox.lambda` |
| `tseries` | 0.10.63 | `adf.test` (Augmented Dickey-Fuller test) |
| `dplyr` | 1.2.1 | Data manipulation |
| `ggplot2` | 4.0.3 | Plotting |
| `scales` | 1.4.0 | Formatting axis labels (dollar amounts, dates) |
| `zoo` | 1.3.2 | Formatting axis labels (years) |
| `here` | 1.0.2 | Building file paths from the repository root |

Install them with:

```r
install.packages(c("forecast", "tseries", "dplyr", "ggplot2", "scales",
                   "zoo", "here"))
```


## Section 2: Map of Documentation

```
project2/
├── README.md                          # This file: orientation and reproduction steps
├── LICENSE.md                         # MIT License
├── Hook.pdf                           # Step 1: Document containing scenario and important 
|                                      #   context for cleaning and modeling decisions.
├── Rubric.pdf                         # Step 2: Document outlining how performance will be
|                                      #   evaluated and how to submit the final product.
├── DATA/
│   ├── README.md                      # Metadata: summary, provenance, license, ethics,
│   │                                  #   data dictionary, and exploratory plots
│   ├── data_download_instructions.md  # Step 4: guidance for how to download the raw CSV
│   ├── download_data.png              # Screenshot showing where to download the raw CSV
│   └── rtt_19147_monthly.csv          # Written by data_cleaning.ipynb: monthly median price and sale
│                                      #   count. This is the series the analysis uses.
├── SCRIPTS/
│   ├── data_cleaning.ipynb            # Step 5: cleans the raw CSV and builds the monthly series
│   ├── sarima_analysis.Rmd            # Step 6: SARIMA order selection, fitting, diagnostics,
│   │                                  #   forecast, and evaluation
│   ├── sarima_analysis.md             # Knitted (GitHub-rendered) output of sarima_analysis.Rmd
│   └── sarima_analysis_files/
│       └── figure-gfm/                # Figures knitr creates for sarima_analysis.md
│           ├── unnamed-chunk-2-1.png
│           ├── unnamed-chunk-3-1.png
│           ├── unnamed-chunk-4-1.png
│           ├── unnamed-chunk-5-1.png
│           ├── unnamed-chunk-6-1.png
│           ├── unnamed-chunk-7-1.png
│           ├── unnamed-chunk-7-2.png
|           ├── unnamed-chunk-8-1.png
|           ├── unnamed-chunk-8-2.png
|           ├── unnamed-chunk-9-1.png
│           ├── unnamed-chunk-10-1.png
│           └── unnamed-chunk-11-1.png
└── RESOURCES/
    ├── sarima_in_real_estate.pdf              # Article about using SARIMA and other forecasting
    |                                          #   models with real-estate data.
    └── sarima_in_R.png                        # Basic guide to SARIMA analysis in R
```

## Section 3: Instructions for Reproducing Our Results

Follow the steps in order. Step 6 reads `DATA/rtt_19147_monthly.csv`, the monthly series that Step 5 writes.

### Step 1: Review the Hook document

1. Click on `Hook.pdf` and read it in its entirety

### Step 2: Review the Rubric document

1. Click on `Rubric.pdf` and read it in its entirety

### Step 3: Read Resources

1. Navigate to the `RESOURCES` folder
2. Read the file `sarima_in_real_estate.pdf` to familiarize yourself with how the analysis and other forecasting models are applied to the type of data we are using.
3. Read the file `sarima_in_R.pdf` for a quick introduction to how SARIMA in R works. Do not feel obligated to take notes; all guidance necessary in the analysis will be provided to guide you through the analysis steps. 

### Step 4: Get the raw data

1. Download the raw Real Estate Transfers CSV. The file has about 5.2 million rows and is too large for GitHub.
   - See `DATA/data_download_instructions.md` for instructions.

### Step 5: Clean the data and build the monthly series (Python)
1. Navigate to the `SCRIPTS` folder and download `data_cleaning.ipynb`
2. Navigate to [Google Colab](https://colab.research.google.com/)
   - Press 'Upload notebook' at the top of the screen
   - Press Browse and find the `data_cleaning.ipynb` file you just installed
   - The Jupyter Notebook will automatically open
3. Press the folder icon in the tray on the left side of the screen.
   - Wait until it connects. Afterward, press the upward-pointing arrow icon and select the `rtt_summary.csv` file you downloaded in Step 4
4. Run all cells in order. Reading the full CSV can take a few minutes and a few GB of memory.
5. Save the resulting file locally as `rtt_19147_monthly.csv`

### Step 6: Fit, check, and evaluate the SARIMA model (R)

1. Navigate to the `SCRIPTS` folder and download `SCRIPTS/sarima_analysis.Rmd`
2. Open `SCRIPTS/sarima_analysis.Rmd` in RStudio.
3. Make sure your working directory is set to wherever you saved `rtt_19147_monthly.csv` during Step 5.
4. Click **Knit** near the top of the code window (or run `rmarkdown::render("sarima_analysis.Rmd")` in the Console).

### Step 7: Check the results

Check the results produced by the `sarima_analysis.Rmd`. What you recommended to your parents should vary depending on whether you decided on the Manually-fitted SARIMA or Automatically-fitted SARIMA. Refer back to `Rubric.pdf` and write the report to submit on Canvas as a PDF.
