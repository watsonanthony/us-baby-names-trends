# U.S. Baby Name Trends, 1880 to 2018

Exploring how the popularity of baby names in the United States changed over 139 years, using the Social Security Administration's national names data. Built in Python for CS 4373 Data Mining at UTSA (Fall 2026).

## What it does
- Reads 139 yearly SSA files (`yob1880.txt` to `yob2018.txt`) and combines them into one dataset of about 1.96 million rows.
- Indexes the data by sex, name and year for fast lookups.
- Plots a name's count over time and its share of all births that year.
- Defines reusable `plotname` and `comparenames` functions to compare several names on one chart.

## Tools
Python, pandas, NumPy, matplotlib, Google Colab

## Running it
Open `us_baby_names.ipynb` in Google Colab or Jupyter. The notebook expects the SSA national names files in a `names/` folder. They are available from the Social Security Administration's baby names page.
