# LendingClub Loan Portfolio Analysis

How does a consumer lending book perform? This is a five-page Power BI report on LendingClub's public loan-level data: how much was funded, which borrowers defaulted, where the book made or lost money, and how it grew from 2007 to 2018. The data was prepared with Python and SQL and modelled into a star schema.

## Data and licence
- All Lending Club loan data (Kaggle, dataset by wordsforthewise): the accepted-loans file, about 2.2 million loans issued from 2007 to 2018 Q4. https://www.kaggle.com/datasets/wordsforthewise/lending-club
- The Kaggle listing publishes the data as CC0 1.0 (public domain). The records themselves were released publicly by LendingClub, with loan IDs instead of borrower identities.
- This is my own analysis. It is not a LendingClub product and LendingClub does not endorse it.

## Contents
`4-LendingClub_Loan_Portfolio.pbix` (the report file in this repository): five-page Power BI report (Overview, Risk & Default, Profitability, Geography & Purpose, Trends).

Star schema: `FactLoans` (one row per loan) with `DimDate`, `DimGrade`, `DimPurpose`, `DimState` and `DimStatus`, plus a small `TopFilter` table that drives the "Show top N" selectors on the risk and profitability pages.

DAX measures cover portfolio size and funded amount, average loan size, interest rate, FICO, income and DTI, default and late rates, resolved loans, interest received, principal lost, late fees, net profit and ROI, running funded total and year-over-year growth, plus table helpers for the grade scorecards.

The report uses a 5% random sample of the accepted loans: 113,052 loans out of 2.26 million. That sample is embedded in the file, so the report opens and renders without re-running the Python or SQL steps.

`5-LendingClub_Loan_Portfolio_preview.pdf`: PDF export of the five report pages (Overview, Risk & Default, Profitability, Geography & Purpose, Trends), for anyone who does not want to open the .pbix.

## Opening the file
The report is saved in Power BI's enhanced report format (PBIR), so it needs a recent Power BI Desktop (2024 or later). Open the .pbix and the pages render from the embedded sample.

## Read this before quoting numbers
1. It is a 5% random sample, not the whole book. Rates and averages should be close to the full dataset, but counts are scaled down and will not match LendingClub's published totals.
2. Many loans in the file were still open at the cut-off, so they have no final outcome. Default rate is calculated on resolved loans only (fully paid, charged off, default). Late rate is shown for loans that were still active.
3. Interest received, principal lost, late fees, net profit and ROI are my own calculations from the loan-level cash fields in the data. They are not LendingClub accounting figures and not an investor return.
4. The data ends in 2018 Q4. Underwriting standards, interest rates and the economy have changed a lot since, so the report describes that period, not today's market.
5. Differences between grades, states, income bands and FICO bands are associations in this data, not proven causes of default.
6. All money figures are US dollars, not adjusted for inflation.

## Code
The data pull, cleaning and star-schema build were done in Python and SQL (MySQL). This repository holds the report and this README only.
