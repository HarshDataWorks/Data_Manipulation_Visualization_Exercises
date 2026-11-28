# Data Manipulation & Visualization with Python (90 Exercises)

A hands-on Python project of **90 exercises** that takes raw data from 11 different sources (restaurant orders, user demographics, student grades, cars, wind speeds, stock prices, online retail and FMCG sales) and works it through the full data analyst toolkit: **import, inspect, clean, filter, group, join, work with dates and time series, and visualize**. Every exercise is answered with commented code and a visible result, and 12 charts are produced in Section 8.

**Author:** Harsh Kumar Sharma
**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
**Project brief (scenario, data dictionary, notes):** [`Data_Manipulation_Visualization_Project_Brief.pdf`](Data_Manipulation_Visualization_Project_Brief.pdf)

---

## Table of Contents
1. [Results at a Glance](#results-at-a-glance)
2. [Project Structure and Topics](#project-structure-and-topics)
3. [Datasets](#datasets)
4. [Results: Sections 1 to 7](#results-sections-1-to-7)
5. [Visualizations (Section 8)](#visualizations-section-8)
6. [Data Notes and Observations](#data-notes-and-observations)
7. [Repository Structure](#repository-structure)
8. [How to Run](#how-to-run)
9. [Skills Demonstrated](#skills-demonstrated)

---

## Results at a Glance

| Dataset | Key result |
| :--- | :--- |
| Chipotle orders | 4,622 order lines in 1,834 orders; 12 distinct items cost more than $10.00 |
| User occupations | 943 users in 21 occupations; mean age 34.1; 71% male |
| Wind speeds | 6,574 days at 12 stations (1961 to 1978); overall mean 10.23 knots |
| Apple stock | 8,465 trading days over 404 months; adjusted close rose from 0.45 to 95.35 |
| Online Retail | United Kingdom is 82.4% of net quantity; Netherlands and EIRE lead the export markets |
| FMCG 2019 | 312,330 units, 48.47 million revenue and 3.12 million profit; November is the peak month |

## Project Structure and Topics

| Section | Exercises | Topic | Main dataset(s) |
| :-: | :-: | :--- | :--- |
| 1 | 1 to 7 | Creating and inspecting DataFrames | Dictionary of Pokemon data (built in code) |
| 2 | 8 to 20 | Handling missing values, deleting rows and columns | `wine.txt` |
| 3 | 21 to 27 | Filtering and sorting | `chipotle.tsv` |
| 4 | 28 to 33 | Grouping, aggregation, pivot tables, crosstabs | `occupation.csv` |
| 5 | 34 to 41 | `apply()` and lambda functions | `student-mat.csv`, `student-por.csv` |
| 6 | 42 to 48 | Data inspection and simple joins | `cars1.csv`, `cars2.csv` |
| 7 | 49 to 75 | Date and time operations, time series | `wind.data`, `appl_1980_2014.csv` |
| 8 | 76 to 90 | Data visualization | `appl_1980_2014.csv`, `Online_Retail.csv`, `FMCG_Company_Data_2019.csv` |

## Datasets

All datasets are in the [`data/`](data) folder and are read by the notebook with relative paths. A full column-by-column data dictionary is in the [project brief PDF](Data_Manipulation_Visualization_Project_Brief.pdf).

| File | Contents | Rows x columns |
| :--- | :--- | :--- |
| `wine.txt` | Chemical analysis of wines (no header row) | 178 x 14 |
| `chipotle.tsv` | Restaurant order lines (tab separated) | 4,622 x 5 |
| `occupation.csv` | User demographics (pipe separated) | 943 x 5 |
| `student-mat.csv` | Student performance in Mathematics | 395 x 33 |
| `student-por.csv` | Student performance in Portuguese | 649 x 33 |
| `cars1.csv` | Car specifications, first list | 198 x 14 (5 blank columns) |
| `cars2.csv` | Car specifications, second list | 200 x 9 |
| `wind.data` | Daily average wind speed at 12 stations, 1961 to 1978 | 6,574 x 15 |
| `appl_1980_2014.csv` | Apple daily stock prices, Dec 1980 to Jul 2014 | 8,465 x 7 |
| `Online_Retail.csv` | Online retail transactions, Dec 2010 to Dec 2011 | 541,909 x 8 |
| `FMCG_Company_Data_2019.csv` | Monthly sales of an FMCG company, 2019 | 12 x 10 |

Several of these are widely used public practice datasets. If you reuse them, please credit their original sources.

---

## Results: Sections 1 to 7

### Section 1: Creating and inspecting DataFrames (Ex. 1 to 7)
A dictionary of four Pokemon (name, type, HP, evolution, Pokedex status) is converted into a DataFrame, its columns are reordered, a `place` column is added, and data types and `info()` are inspected.

### Section 2: Missing values and deleting data (Ex. 8 to 20)
`wine.txt` has no header, so it is read with `header=None`. Seven of the 14 columns are dropped and the remaining seven are named (`alcohol`, `malic_acid`, `alcalinity_of_ash`, `magnesium`, `flavanoids`, `proanthocyanins`, `hue`). Missing values are then created on purpose, counted, filled with fixed values, spread randomly with a seeded generator, and finally dropped before the index is reset.

### Section 3: Filtering and sorting (Ex. 21 to 27)
The text prices in `chipotle.tsv` (for example "$2.39") are converted to numbers before filtering.

- **12 distinct items** cost more than $10.00, across **1,130 order lines**.
- The most expensive order line was **15 units of Chips and Fresh Tomato Salsa at $44.25**.
- **Veggie Salad Bowl** was ordered 18 times, and more than one **Canned Soda** was ordered 20 times.

### Section 4: Grouping and aggregation (Ex. 28 to 33)
Using 943 users across 21 occupations (mean age 34.1, 71% male):

- **Students are the youngest group on average (22.1 years)** and **retired users the oldest (63.1 years)**.
- **Doctors are 100% male**, followed by engineers (97.0%) and technicians (96.3%), while **homemakers are 85.7% female** and healthcare workers 68.8% female.
- Results are shown with `groupby`, `agg`, `pivot_table` and `crosstab`, with `numpy.where` used to encode gender.

### Section 5: apply() and lambda functions (Ex. 34 to 41)
The Mathematics (395 rows) and Portuguese (649 rows) student files are combined into **1,044 records**. A lambda function capitalizes the `Mjob` and `Fjob` columns, a `majority` function creates a `legal_drinker` flag from age, and numeric columns are multiplied by 10. The notebook also explains why `apply()` returns a new Series instead of changing the original DataFrame.

### Section 6: Inspection and joins (Ex. 42 to 48)
`cars1` (198 rows) and `cars2` (200 rows) are inspected with the standard pandas attributes and methods, the five blank columns of `cars1` are removed, and the two tables are joined with `concat` into **398 cars**. A seeded random `owners` column (15,000 to 73,000) is added.

### Section 7: Dates and time series (Ex. 49 to 75)

**Date handling (Ex. 49 to 55):** current date parts, string and Unix-timestamp conversion, date arithmetic, two-digit years forced into the 1900s, and custom date formatting.

**Wind speeds (Ex. 56 to 66):** 6,574 daily readings at 12 stations. The year, month and day columns are combined into a datetime index, and years wrongly read as 20XX (for example 2061) are corrected to 19XX.

- 78,857 valid readings and 31 missing values; **overall mean wind speed 10.23 knots**.
- **MAL is the windiest station on average (15.60 knots) and KIL the calmest (6.31 knots).**
- Statistics are also computed per location, per day, for January only, per month and per week.

**Apple stock (Ex. 67 to 75):** `Date` is converted and set as the index and the data is sorted oldest first.

- **No duplicate dates**; 8,465 trading days spanning **12,261 days (404 months)**.
- The last business day of each month is extracted with `resample("BME")`.

---

## Visualizations (Section 8)

All 12 charts below are produced by the notebook and saved in the [`images/`](images) folder.

### Apple stock (Ex. 76)
Adjusted close rose from **0.45 in December 1980 to 95.35 in July 2014**, with a peak of **96.28 in September 2012**. Most of the growth comes after 2004, which is why the line looks nearly flat for the first two decades.

![Apple adjusted close price](images/01_apple_adjusted_close_1980_2014.png)

### Online Retail (Ex. 77 to 80)
Excluding the United Kingdom, the **Netherlands (200,128 units)** and **EIRE (142,637)** order the most, followed by Germany (117,448), France (110,480) and Australia (83,653). The UK itself accounts for 82.4% of all net quantity.

![Top 10 countries by quantity](images/02_top10_countries_by_quantity_excl_uk.png)

After removing negative quantities (returns, 10,624 rows), the **top three countries by revenue are the United Kingdom, the Netherlands and EIRE**. The scatter plots compare quantity with mean unit price per customer in each of them.

![Quantity vs unit price for the top 3 countries](images/03_quantity_vs_unit_price_top3_countries.png)

### FMCG company sales, 2019 (Ex. 81 to 90)
The company sold **312,330 units** for **48.47 million revenue** and **3.12 million profit** in 2019.

**Revenue** ranges from 2.86 million in June to a peak of **6.79 million in November**. July (5.74 million) and August (5.20 million) are the second and third strongest months, while the first half of the year stays mostly below 3.6 million apart from a spike in March (4.06 million).

![Monthly total revenue](images/04_fmcg_monthly_total_revenue.png)

**Units sold** follow the same seasonal pattern: the low is 18,330 in February and the high is **41,280 in November**.

![Monthly total units](images/05_fmcg_monthly_total_units.png)

**By product,** Soap leads in every month and climbs in the second half of the year to its peak in December, ToothPaste is second, and the remaining four products stay below 4,000 units a month.

![Monthly units by product](images/06_fmcg_monthly_units_by_product.png)

**Soap alone** ranges from 6,100 units in February to **14,400 in December**. This chart is also saved by the notebook to [`outputs/soap_sales_chart.png`](outputs/soap_sales_chart.png).

![Monthly soap sales](images/07_fmcg_soap_sales_bar.png)

**Soap, Shampoo and ToothPaste stacked** show that the combined total of the three products tends to rise through the year, driven mostly by Soap.

![Stacked sales of Soap, Shampoo and ToothPaste](images/08_fmcg_stacked_soap_shampoo_toothpaste.png)

**Revenue distribution:** five of the 12 months fall in the lowest revenue band (about 2.9 to 3.2 million), with a long tail of high months up to 6.8 million, so monthly revenue is skewed to the right.

![Histogram of total revenue](images/09_fmcg_total_revenue_histogram.png)

**Product mix:** **Soap is 40.6%** of the units of the six listed products, ToothPaste 24.9%, FaceCream 12.3%, Shampoo 9.0%, and FaceWash and Moisturizer 6.6% each.

![Product share of 2019 unit sales](images/10_fmcg_product_share_pie.png)

**Soap vs FaceWash:** Soap trends upward through the year, while FaceWash stays within a narrow range (1,120 to 2,100 units) and rises towards November.

![Soap and FaceWash side by side](images/11_fmcg_soap_vs_facewash_subplots.png)

**Profit spread:** monthly profit has a median of about 229,000 and ranges from 183,300 to 412,800.

![Box plot of total profit](images/12_fmcg_total_profit_boxplot.png)

---

## Data Notes and Observations

- **FMCG file:** the `Moisturizer` column is identical to `FaceWash` in every month, and `Total_Profit` is exactly 10 times `Total_Units` in every month. `Total_Units` also differs from the sum of the six listed products in most months (for example July: 20,760 against 29,550). The charts are correct for the data provided, but the file looks synthetic, and the pie chart therefore shows FaceWash and Moisturizer with identical shares.
- **Online Retail:** the file needs Windows-1252 encoding, about a quarter of rows have no `CustomerID`, and negative quantities (10,624 rows) are returns or cancellations. They are removed in Exercise 79 before the revenue analysis.
- **wind.data:** years are stored with two digits and are first read as 20XX, so they are corrected in Exercise 57. Missing readings stay as `NaN` so that averages ignore them.
- **Reproducibility:** the random numbers in Exercises 15 and 47 use a fixed seed (42).

## Repository Structure

```text
Data_Manipulation_Visualization_Exercises/
|-- Data_Manipulation_Visualization_Exercise.ipynb      # full notebook: code, results, charts
|-- Data_Manipulation_Visualization_Project_Brief.pdf   # scenario, objectives, data dictionary
|-- README.md
|-- .gitignore
|-- data/                                               # the 11 dataset files
|-- images/                                             # the 12 charts used in this README
`-- outputs/
    `-- soap_sales_chart.png                            # chart saved by Exercise 85
```

## How to Run

1. Clone or download this repository.
2. Install the requirements (pandas 2.2 or newer is needed for the `BME` month-end alias in Exercise 73):
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open the notebook from the repository folder, so that the `data/` folder is found:
   ```bash
   jupyter notebook Data_Manipulation_Visualization_Exercise.ipynb
   ```

The notebook is saved with all outputs, so the results can be read on GitHub without running anything.

## Skills Demonstrated

- Importing files with different separators, headers and encodings
- Cleaning and transforming data: text prices, missing values, two-digit years
- Filtering, sorting, grouping, pivoting and cross-tabulating
- Writing functions and lambdas, and understanding how `apply()` works
- Joining datasets and inspecting them thoroughly
- Date parsing, datetime indexes, resampling and time-series statistics
- Choosing and formatting the right chart with Matplotlib and Seaborn
- Spotting data quality issues and documenting them honestly
