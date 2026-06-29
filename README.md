###  Task 1 — Data Cleaning with the Titanic Dataset

> "Real-world data is never clean. This task taught me just how messy it can get — and how to fix it."


Dataset  Titanic Passenger Data (891 passengers) 
 Kaggle  [Download Dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset) 

#### What I Did

When I first loaded the Titanic dataset, it was far from ready. There were missing values scattered everywhere, some columns were borderline useless, and the data types didn't make sense for any kind of analysis. So I rolled up my sleeves and cleaned it step by step.

Step 1 — Looked at the raw data first.** Before touching anything, I used `.info()`, `.describe()`, and `.head()` to understand what I was working with. Getting a feel for the data before cleaning is something I'd skip in the past — now I know why you shouldn't.

Step 2 — Mapped out the missing values.** I plotted a heatmap to visually see where the gaps were. The `deck` column was basically empty (77% missing), `age` had about 177 missing values, and `embarked` had just 2.

Step 3 — Filled in the gaps smartly.
- `age` → I filled it with the **median** instead of the mean, because the mean gets skewed by extreme ages
- `embarked` → Filled with the **mode** (most common port: Southampton)
- `deck` → Just dropped it entirely — 77% missing is too much to salvage
- `alive` → Dropped because it's just a text version of `survived`, completely redundant

Step 4 — Checked for duplicates.** None found, but it's always worth checking.

Step 5 — Fixed the data types.** Made sure `pclass` and `survived` were integers, and `sex` and `embarked` were category types.

Step 6 — Hunted down outliers using IQR.** For both `age` and `fare`, I calculated the interquartile range and removed values that fell too far outside the normal range. Box plots before and after made it easy to see the difference.

Step 7 — Encoded the categories.** Machine learning models can't read "male" or "female" — so I converted `sex` to 0s and 1s (label encoding), and split `embarked` into three separate binary columns (one-hot encoding).

Step 8 — Exported the clean version. Saved everything to `titanic_cleaned.csv`.

#### The Before vs After

 What Changed  Before & After 

 Total Rows  891  ~800 
 Missing Values  866  0
 Outliers | Present  Removed
 Duplicate Rows  0  0 
 ML-Ready?   No   Yes 
