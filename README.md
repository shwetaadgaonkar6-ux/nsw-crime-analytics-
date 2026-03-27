# nsw-crime-analytics-
What does it take to turn two messy government datasets into something you can trust? A complete data wrangling pipeline in R — merging, tidying, cleaning, and transforming NSW crime data.

# 🔍 NSW Crime & Population Data Wrangling — R

![R](https://img.shields.io/badge/R-4.x-276DC3?style=flat&logo=r)
![RMarkdown](https://img.shields.io/badge/RMarkdown-Report-blue?style=flat&logo=rstudio)
![tidyverse](https://img.shields.io/badge/tidyverse-Data%20Wrangling-1A162D?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

---

## Introduction

Raw data is rarely ready to use. It's messy, inconsistent, wide when it should be long, and full of values that will break your analysis if you don't catch them first.

This project takes two real open datasets — NSW crime offence statistics and Australian population data — and puts them through a complete data wrangling pipeline in R. The result is a clean, tidy, analysis-ready dataset revealing patterns in crime rates across NSW regions from 1995 to 2012.

The question behind the work: *what does it actually take to turn two messy government datasets into something you can trust?*

---

## Technologies Used

| Tool | Purpose |
|------|---------|
| R 4.x | Core language |
| R Markdown | Reproducible report generation |
| tidyverse | Data manipulation and visualisation |
| dplyr | Filtering and transformation |
| tidyr | Wide to long reshaping |
| lubridate | Date handling |
| ggplot2 | Visualisation |
| Hmisc | Missing value imputation |
| outliers | Outlier detection |
| stringr | String manipulation |

---

## Features

- Two open government datasets merged on LGA key
- 220+ monthly columns reshaped into 2M+ row long format
- Data type conversions — character to factor, numeric to ordered factor
- Feature engineering: Crime Severity, Offence Type, Season
- Missing value detection and treatment
- Outlier detection via IQR and Z-score methods
- Log and square root transformations to reduce skewness
- Fully reproducible via R Markdown

---

## The Wrangling Pipeline

**1. Data import**
Loaded NSW monthly crime data (9,613 rows × 220 columns) and ABS estimated resident population data using `read_csv()`.

**2. Merge**
Performed a left join on the LGA field — retaining all crime records while attaching population context where available.

**3. Reshape**
Used `pivot_longer()` to convert 220 monthly columns (Jan 1995 – Dec 2012) into a clean long format with Year and Month as separate variables.

**4. Feature engineering**
Created three new columns from existing data:
- `Crime_Severity` — Low / Medium / High based on Count
- `Offence_Type` — concatenation of Category + Subcategory
- `Season` — Summer / Autumn / Winter / Spring derived from Month

**5. Missing values**
Scanned all variables with `colSums(is.na())`. Removed structurally missing rows and imputed remaining gaps where appropriate.

**6. Outlier handling**
Applied IQR and Z-score methods to the Count variable. Extreme values (up to 1,354) were capped at the IQR upper bound (69.02) rather than deleted to preserve data volume.

**7. Transformation**
Applied `log(Count + 1)` and `sqrt(Count)` to reduce right skew. Post-transformation Z-score check confirmed zero remaining outliers.

---

## What I Learned

- Why wide datasets are problematic and how `pivot_longer()` solves it
- The difference between removing and capping outliers — and when each is right
- How log and square root transformations stabilise variance in count data
- That merging real government datasets is messier than any textbook example
- How to write fully reproducible analysis in R Markdown

---

## How It Could Be Improved

- **Spatial analysis** — map crime rates across NSW LGAs using `sf` and `leaflet`
- **Time series modelling** — detect seasonal trends and forecast future crime rates
- **Per capita normalisation** — express counts relative to population for fair regional comparison
- **Shiny dashboard** — interactive filtering by region, year, and offence type
- **National scope** — extend to other Australian states for broader comparison

---

## How to Run

### Install dependencies
```r
install.packages(c("tidyverse", "lubridate", "Hmisc", "outliers",
                   "validate", "deducorrect", "stringr", "knitr", "kableExtra"))
```

### Steps

1. Clone this repository
2. Place dataset files in the same directory as the `.Rmd` file
3. Open `data_wrangling.Rmd` in RStudio
4. Click **Knit → Knit to PDF** or **Knit to HTML**

---

## Datasets

- [NSW Bureau of Crime Statistics — Offences by Month](https://www.bocsar.nsw.gov.au/)
- [ABS — Estimated Resident Population by Region](http://www.abs.gov.au/)

Both datasets are open with Creative Commons licences.

---

## Author

**Shweta Adgaonkar**


[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/shweta-adgaonkar-b852a6223)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?style=flat&logo=github)](https://github.com/shwetaadgaonkar6-ux)
