# Exploratory-Data-Analysis-on-India-World-Economic-Sectors
An end-to-end Exploratory Data Analysis (EDA) project in Python that cleans a messy economic dataset and explores GDP, employment and growth patterns across countries, sectors and years.

# Project Overview

The dataset contains sector-wise economic indicators for India and other countries. The goal of this project is to:
-->Clean and prepare raw, unclean data for analysis
-->Understand the distribution and spread of key economic indicators
-->Compare countries and sectors on GDP, employment and growth
-->Identify trends over time, correlations and outliers
-->Answer practical business questions using data

# Tech Stack

-->Python 3
-->Pandas – data loading, cleaning, aggregation
-->NumPy – numerical operations
-->Matplotlib – base plotting
-->Seaborn – statistical visualizations
-->Jupyter Notebook

# DATASET OVERVIEW : 

>> The dataset contains information about different countries, economic sectors, GDP values, employment percentages, and annual growth rates.
>> It includes both Indian and global economic sector data across multiple years.
>> objective is to analyze sector-wise and country-wise economic performance using Python

# WORKFLOW
1. Data Loading & Inspection

head(), tail(), shape, columns, dtypes, info(), sample()

2. Data Cleaning
Removed extra whitespace from column names
Removed the % symbol from Employment_% and converted it to numeric
Converted Growth_Rate_% to numeric
Checked missing values (count and percentage), duplicates and unique values
Filled missing Growth_Rate_% and Employment_% values with the column mean

3. Statistical Analysis

Mean, median, min, max and standard deviation of GDP, plus describe() summary.

4. Grouped Analysis
GDP, employment and growth by country
GDP, employment and growth by sector
Total GDP by year
Pivot table and crosstab of Country × Sector

5. Visualization
>> Bar Chart – Average GDP by Country.
>> Pie Chart – Distribution of Economic Sectors.
>> Histogram – Distribution of GDP Values.
>> Histogram with KDE – GDP distribution pattern.
>> Box Plot – Detection of GDP outliers.
>> Scatter Plot – Relationship between Employment and GDP.
>> Line Plot – GDP trend over the years.
>> Count Plot – Number of records for each country.
>> Correlation Heatmap – Correlation among numerical variables.
>> Pair Plot – Relationships among numerical features.
>> Violin Plot – Distribution of GDP across sectors.
sample:
<img width="748" height="529" alt="09_heatmap_correlation" src="https://github.com/user-attachments/assets/746363a5-6fdf-4349-9933-b64d9dbd93df" />

<img width="860" height="472" alt="07_line_year_vs_avg_gdp" src="https://github.com/user-attachments/assets/ecd8d2c9-2531-4c59-8ae6-860348edee85" />


# Business Questions Answered

1.Which country contributes the highest total GDP?

2.Which sector has the highest average GDP?

3.Which sector employs the largest workforce?

4.Is there a relationship between employment and GDP?

5.Which year recorded the highest GDP?

6.Which country has the highest economic growth?

7.Which sector has the lowest growth?

8.Are there any outliers in GDP?

9.Which variables are positively correlated?

10.Which variables are negatively correlated?

# Key findings

>> The Services sector contributes the highest GDP in most countries.
>> Employment percentages differ significantly across sectors.
>> Some countries show consistently higher GDP values than others.
>> GDP and employment exhibit varying relationships depending on the economic sector.
>> Growth rates vary across countries and sectors, indicating differences in economic performance.

# LIMITATIONS
>> The dataset contains missing values that required preprocessing.
>> Only a limited number of economic indicators were available.
>> The analysis is based on historical data and may not reflect current economic conditions.
>> External factors such as inflation, government policies, and global events were not considered.
>> Findings depend on the accuracy and completeness of the provided dataset.


# FUTURE SCOPE
** Include additional economic indicators such as inflation, exports, imports, and unemployment rates.
** Develop interactive dashboards using Power BI or Tableau.
** Apply machine learning models to forecast future GDP and growth rates.
** Integrate real-time economic data from public APIs.
** Expand the analysis to include more countries and longer time periods for deeper insights.
