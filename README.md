# Singapore HDB Resale Housing Prices Analysis 🏠

An exploratory data analysis of Singapore's HDB resale market, examining **resale price trends, transaction patterns, remaining leases, historical demand for home ownership, and household characteristics**. Completed as part of university coursework using Python and Jupyter Notebook.

## 📊 Analysis at a glance

- **Data:** Four CSV datasets covering resale transactions, historical flat demand, household dwelling types by ethnic group, and household income by dwelling type.
- **Resale transactions:** 197,247 records in the uploaded resale dataset, covering **January 2017–January 2025**.
- **Methods:** Data cleaning, transformation, grouping, aggregation, pivot tables, and visualisation.
- **Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## 📈 Visualisations

### 1. Average resale prices by flat type

![Average resale prices by flat type](charts/average-resale-prices.png)

Explores how average resale transaction prices have changed across flat types over the dataset period. The notebook observes a generally upward trend.

### 2. Resale transactions by town and flat type

![Transaction counts by town and flat type](charts/resale-transactions-by-town.png)

Compares the number of recorded transactions across towns and flat types. Transaction counts are **not necessarily a direct measure of buyer preference**, since housing supply differs by town.

### 3. Remaining lease categories of transacted flats

![Flat age distribution](charts/flat-age-distribution.png)

Groups transactions using the notebook's remaining-lease-based age categorisation. This measures the mix of *transacted flats*, not the ages of all HDB flats in Singapore.

### 4. Historical demand for home-ownership flats

![Home ownership demand over time](charts/home-ownership-demand.png)

Visualises the historical demand series recorded in the separate flat-demand dataset.

### 5. Flat types across ethnic groups

![Flat types by ethnic group](charts/flat-types-by-ethnic-group.png)

Illustrates the flat-type percentages in the uploaded household dataset. These percentages describe the dataset's household distributions, not necessarily the preferences of individual homebuyers.

### 6. Household income by dwelling type

![Household income by dwelling type](charts/household-income-by-dwelling.png)

Compares household income series across dwelling categories using the supplied income dataset.

## 🧹 Data preparation

- Inspected each of the four datasets and checked for missing values.
- Cleaned the household income table by skipping introductory metadata rows and removing irrelevant rows and columns.
- Extracted transaction years from the resale dataset's month values.
- Grouped transactions by year, flat type, and town to calculate summary statistics and counts.
- Extracted years from remaining-lease values to create categories for comparison.
- Transformed historical demand periods into readable year ranges.
- Renamed columns and created pivot tables for visualisation.

## 📂 Repository structure

~~~text
singapore-hdb-resale-analysis/
├── Singapore Resale Housing Prices.ipynb
├── resale_flat_prices_2017onwards.csv
├── demand_rental_resale_flats.csv
├── percentage_households_flattype_ethnic.csv
├── household_income_bytypeofdwelling.csv
├── charts/
│   ├── average-resale-prices.png
│   ├── resale-transactions-by-town.png
│   ├── flat-age-distribution.png
│   ├── home-ownership-demand.png
│   ├── flat-types-by-ethnic-group.png
│   └── household-income-by-dwelling.png
├── requirements.txt
├── .gitignore
└── README.md
~~~

## 🚀 Run the analysis

1. Download or clone the repository.
2. Use Python and install the dependencies:

   ~~~bash
   python -m pip install -r requirements.txt
   ~~~

3. Start Jupyter Notebook or open the notebook in VS Code:

   ~~~bash
   jupyter notebook "Singapore Resale Housing Prices.ipynb"
   ~~~

   If Jupyter is not installed, install it separately with `python -m pip install notebook`.

4. Run the notebook cells from top to bottom. Keep the **four CSV files in the same directory as the notebook**, as the notebook loads them using relative filenames.

## 🔎 Interpretation notes and limitations

- The resale dataset uploaded here covers **January 2017–January 2025**; findings should not be interpreted as describing the entire market through the end of 2025 or 2026.
- The analysis is exploratory and observational. Correlations and observed patterns do not establish causes of price movements or household choices.
- Transaction frequency can reflect the number of flats available in each town, not just buyer demand.
- The household and historical demand datasets have their own periods and definitions; they should not be treated as one directly comparable time series.
- Figures are exported from the **saved notebook outputs** and have not been independently rerun as part of this README preparation.

## 📚 Sources and references

See the notebook's **References and Resources** section for its original source links and supporting reading. The accompanying CSV files are included to make the notebook reproducible; review source attribution and redistribution permissions before public release.
