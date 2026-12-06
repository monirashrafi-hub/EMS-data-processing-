# EMS-data-processing
A hands-on course in data processing with Python, using energy data of a typical home. 

## Why data processing matters

With the growing number of distributed energy resources, such as PV systems, batteries, heat pumps and electric vehicles,
homes and grids produce large amounts of data. This data must be managed well to support accurate decision-making.

However, raw data cannot be used directly by an energy management system (EMS). If it is not processed first,
it can lead to incorrect decisions and cause financial and operational risks.

What you will learn in this repository is in 12 steps as follows: 

**Part 1: Foundations**
1. How to use Jupyter Notebook and load a dataset
2. Python, NumPy, and pandas basics for working with data
3. How to work with time series (time zones, resampling, lags)
4. How to visualize data to understand it and spot problems

**Part 2: Cleaning**  

5. What kinds of wrong data exist
6. How to make an initial quality check of a dataset
7. How to handle missing data, and which method fits which situation
8. How to find and fix wrong data and outliers, using physics
9. How to clean text and categories (names, units, dates)

**Part 3: Preparing data for analysis** 

10. How to transform and scale data
11. How to create new features from existing data
12. How to write reusable code that checks itself

**Part 4: Capstone**  

13. A complete project: from raw data to a clean, ready-to-use dataset

**Part 1: Foundations**
1. How to load a dataset in Jupyter Notebook (in the browser: [JupyterLite](https://jupyter.org/try-jupyter/lab/)) 
```python
import pandas as pd

df = pd.read_csv("hems_raw.csv")
print(df.shape)
df.head(4)
```


