# EMS-data-processing 
A hands-on course in data processing with Python, using energy data of a typical home. 

## Why data processing matters

With the growing number of distributed energy resources, such as PV systems, batteries, heat pumps and electric vehicles, homes and grids produce large amounts of data. This data must be managed well to support accurate decision-making.
However, raw data cannot be used directly by an energy management system (EMS). If it is not processed first, it can lead to incorrect decisions and cause financial and operational risks.

What you will learn in this repository is in 13 steps as follows: 

**Part 1: Foundations**
### 1. How to use Jupyter Notebook and load a dataset
### 2. Pandas basics for working with data
### 3. How to visualize data to understand it and spot problems

**Part 2: Cleaning**  

4. What kinds of wrong data exist
5. How to make an initial quality check of a dataset
6. How to handle missing data, and which method fits which situation
7. How to find and fix wrong data and outliers, using physics
8. How to clean text and categories (names, units, dates)

**Part 3: Preparing data for analysis** 

9. How to transform and scale data
10. How to create new features from existing data
11. How to write reusable code that checks itself

**Part 4: Capstone**  

12. A complete project: from raw data to a clean, ready-to-use dataset

**Part 1: Foundations**
1. How to read a dataset in Jupyter Notebook (in the browser: [JupyterLite](https://jupyter.org/try-jupyter/lab/))
   
First, upload the dataset (hems_row.csv) to Jupyter Notebook.

```python
import pandas as pd

df = pd.read_csv("hems_raw.csv")               # load the raw dataset into a table (DataFrame)

df["timestamp_utc"] = pd.to_datetime(df["timestamp_utc"], utc=True).dt.tz_convert("Europe/Berlin")
df = df.drop_duplicates("timestamp_utc").set_index("timestamp_utc")   # time becomes the row label
```

2. Pandas basics for working with data
   These help us to find any anomelies in the dataset.
```python
print(df.shape)                                # (rows, columns)
df.info()                                      # column names, data types, non-missing counts, memory usage
df.head(10)                                    # show the first 10 rows of the table
df.describe().round(2)                         # min, mean, max... of every column 
print(df.isna().sum())                         # missing values in every column
print(df["pv_power_kw"].min())                 # smallest PV value
print(df["load_power_kw"].max())               # largest load value
print(df.isna().sum()["outdoor_temp_c"])       # missing temperatures
print((df["load_power_kw"] > 30).sum())        # values above a physical limit (house connection ~30 kW)
print((~df["battery_soc_pct"].between(0, 100)).sum())   # values outside the allowed range (0-100 %)
print((df["pv_power_kw"] < 0).sum())           # how many negative PV values
print(df.duplicated("timestamp_utc").sum())    # duplicate timestamps
```

Exploring one day: 

What happened on 15 January 2025? With pandas, a few lines are enough to find out:

```python
day = df.loc["2025-01-15"]    # select all readings of 15 January 2025 and store them in a new table called "day"
print(day.shape)              # show the size of this table as (rows, columns)
print(day["load_power_kw"].max())        # highest load (kW)
print(day["load_power_kw"].idxmax())     # what time
print(day["load_power_kw"].min())        # lowest load (kW)
print(day["outdoor_temp_c"].mean())      # average temperature (°C)
print((day["load_power_kw"] * 0.25).sum())                  # energy consumption (kWh)
print((day["pv_power_kw"] * 0.25).sum())                    # solar energy (kWh)
print((day["grid_power_kw"].clip(lower=0) * 0.25).sum())    # energy bought from the grid (kWh)
print((-day["grid_power_kw"].clip(upper=0) * 0.25).sum())   # energy sold to the grid (kWh)
print(day["battery_soc_pct"].min(), day["battery_soc_pct"].max())   # emptiest and fullest (%)
```
more invaluable information: 

```python
hour = df.loc["2025-01-15 19:00"]          # one reading
month = df.loc["2025-01"]                  # a whole month
week = df.loc["2025-01-15":"2025-01-21"]   # a range (a week)
```
1 · A monthly overview:   

```python
energy = df[["pv_power_kw", "load_power_kw"]] * 0.25                      # kW -> kWh
energy["import_kwh"] = df["grid_power_kw"].clip(lower=0) * 0.25             # bought
energy["export_kwh"] = -df["grid_power_kw"].clip(upper=0) * 0.25            # sold
monthly = energy.loc["2025"].resample("MS").sum()                           # add up per month
monthly["self_sufficiency_%"] = 100 * (monthly["load_power_kw"] - monthly["import_kwh"]) / monthly["load_power_kw"]
monthly.round(0)
```
2 · The days with the highest peak power: 
```python
daily_peak = df["load_power_kw"].resample("D").max().loc["2025"]   # highest kW of each day
critical_days = daily_peak.nlargest(3)
```
3 · A weekly overview:
```python
df.groupby(df.index.dayofweek >= 5)["load_power_kw"].mean()   # False = weekday, True = weekend
```

**3. How to visualize data to understand it and spot problems** 

To visualise the data, first, we need to load matplotlib as follows: 
```python
import matplotlib.pyplot as plt
```
For the next step, we need to identify what we want to see using asking such these questions: how does it change over time? how do groups compare (months, days)? how are values distributed? are two things related? 
1. Example 1: daily profile of PV and load power
```python
profile = df.groupby(df.index.hour)[["pv_power_kw", "load_power_kw"]].mean()
profile.plot(figsize=(10, 4), title="Average day (kW)")
plt.xlabel("hour of the day")
plt.show()
```
2. Example 2: weekly profile of PV and load power
```python
week = df.loc["2025-06-16":"2025-06-22"]
week[["pv_power_kw", "load_power_kw"]].plot(figsize=(12, 4), title="A summer week (kW)")
plt.ylabel("kW")
plt.show()
```
3. Example 3: monthly profile of PV and load power
```python
monthly = (df[["pv_power_kw", "load_power_kw"]] * 0.25).loc["2025"].resample("MS").sum()
monthly.index = monthly.index.strftime("%b")          # Jan, Feb, ... as labels
monthly.plot(kind="bar", figsize=(12, 4), title="Solar vs. consumption per month (kWh)")
plt.ylabel("kWh")
plt.show()
```
4. Example 4: corrolation between temperature and consumption
```python
daily = pd.DataFrame({
    "load_kwh": (df["load_power_kw"] * 0.25).resample("D").sum(),
    "temp": df["outdoor_temp_c"].resample("D").mean(),
}).loc["2025"]
daily.plot(kind="scatter", x="temp", y="load_kwh", figsize=(7, 5), title="Daily consumption vs. temperature")
plt.show()
```
