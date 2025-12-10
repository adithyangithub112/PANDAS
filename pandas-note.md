
## PANDAS

Pandas (stands for Python Data Analysis) is an open-source software library designed for **data manipulation** and **analysis**.

# What is Pandas Used for?

- Reading and writing data from various file formats like CSV, Excel and SQL databases.
- Cleaning and preparing data (handling missing values, filtering, removing duplicates).
- Merging, joining, and reshaping datasets.
- Performing statistical analysis and descriptive statistics.
- Visualizing data quickly.

| Category | Function | Purpose / What it does |
| --- | --- | --- |
| **Loading & Saving** | `read_csv()` | Load data from a CSV file |
|  | `to_csv()` | Save DataFrame to a CSV file |
| **Viewing Data** | `head()` | Show first 5 rows |
|  | `tail()` | Show last 5 rows |
|  | `info()` | Display column types + non-null counts |
|  | `describe()` | Summary statistics (mean, std, etc.) |
| **Selecting Data** | `loc[]` | Select rows/columns by **label** |
|  | `iloc[]` | Select rows/columns by **index number** |
|  | `[]` | Select a column (e.g., df["age"]) |
| **Filtering** | `df[df["col"] == value]` | Filter based on condition |
|  | `isin()` | Filter for multiple values |
|  | `query()` | SQL-like filtering |
| **Handling Missing Data** | `isna()` / `isnull()` | Detect missing values |
|  | `fillna()` | Fill missing values |
|  | `dropna()` | Drop missing rows or columns |
| **Modifying Data** | `rename()` | Rename columns |
|  | `drop()` | Drop rows/cols |
|  | `astype()` | Convert data type |
|  | `apply()` | Apply function to rows/columns |
| **Combining Data** | `concat()` | Join DataFrames vertically/horizontally |
|  | `merge()` | Merge DataFrames (SQL join) |
| **Grouping & Aggregation** | `groupby()` | Group data by column |
|  | `agg()` | Apply multiple aggregate operations |
|  | `value_counts()` | Count occurrences of each value |
| **Datetime** | `to_datetime()` | Convert to datetime format |
|  | `dt` accessor | Extract year, month, hour (e.g., df['time'].dt.hour) |


### **Install Pandas**

You must have **Python** and **pip** installed.

Open your terminal / CMD and run:

```
pip install pandas

```

This program loads a CSV file, prints it, and shows basic info.

```python
import pandas as pd

# Load a CSV file
df = pd.read_csv("sample.csv")

# Display first 5 rows
print("First 5 rows:")
print(df.head())

# Show column info and data types
print("\nDataFrame Info:")
print(df.info())

# Describe numerical columns
print("\nSummary Statistics:")
print(df.describe())

```
