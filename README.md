# Regression Diagnostics for Fund Returns

Ordinary least squares (OLS) captured some patterns in 2021 fund returns, but its conventional tests and confidence intervals provided a weak basis for comparing ETFs with mutual funds. Residual variance changed across fitted values, heavy tails persisted after transformations, and a single influential fund reversed the estimated difference in fee slopes.

[Read the research poster](fund-return-regression-poster.pdf) · [Open the R analysis](analysis.Rmd)

## What the analysis found

| Diagnostic | What it showed |
| --- | --- |
| Residual and normal Q–Q plots | Uneven error variance and extreme residuals persisted across the baseline, log, square-root, and Box–Cox specifications. The model with logged net assets offered a useful descriptive fit. |
| Cook’s distance | Omitting the most influential observation moved the estimated ETF-minus-mutual-fund fee slope from **+0.30 to −2.92** percentage points of return per percentage point of expense ratio. |
| Missingness audit | Complete-case filtering retained **763 of 2,132 eligible ETFs (36%)** and **15,806 of 23,380 eligible mutual funds (68%)**. This imbalance limits how broadly the comparison applies. |
| Variance inflation factors | Stock and bond allocation VIFs stayed near **7.4**, making their individual associations harder to separate. |

We modeled reported year-to-date returns with fund fees, holdings, size, age, turnover, technology exposure, and price-to-earnings reporting. A fee-by-fund-type interaction compared the two fee slopes. Five-fold cross-validation showed similar prediction error across folds, while the interaction varied in sign and size. The study found no stable difference in the fee–return association between ETFs and mutual funds. The estimates describe associations within the observed sample.

## Reproduce the analysis

Use R 4.5 and Pandoc. RStudio includes Pandoc. From the repository root, run the following in R.

    install.packages(c("rmarkdown", "knitr", "tidyverse", "dplyr", "car", "writexl"))
    rmarkdown::render("analysis.Rmd")

The notebook loads its helpers from [tools.Rmd](tools.Rmd) and reads the bundled [ETF data](data/ETFs.csv) and [mutual fund data](data/MutualFunds.csv). The render writes analysis.html.

## Data and contributors

The source is Stefano Leone’s [US Funds dataset from Yahoo Finance, via Kaggle](https://www.kaggle.com/datasets/stefanoleone992/mutual-funds-and-etfs), listed as CC0. The analysis uses the 2021 snapshot.

Contributors — Alexandros, Nikolas, and Johnathon.
