# Bank Marketing: Inspect First, Clean Later

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

Hi, I'm **al-sumayni**. This project explores and cleans the Bank Marketing dataset, starting with a close look at the data before making any changes.

The dataset contains results from a Portuguese bank's direct-marketing campaigns. The target column, `y`, shows whether a client subscribed to a term deposit.

## What I did, in one minute

- **Inspected the data.** The first notebook checks its structure, distributions, unusual values, and data-quality issues.
- **Cleaned with Python.** The second notebook uses Pandas and NumPy in Jupyter and documents the cleaning decisions and validation.
- **Worked with the same dataset in Power BI.** The Power BI project is included in `Using_BI/`.
- **Kept every row.** The Python-cleaned dataset has 45,211 rows and 18 columns, including one new column: `was_contacted_before`.

## The numbers

| | |
|---|---|
| Rows × columns | 45,211 × 18 (17 original + 1 new) |
| Subscribed (`y = yes`) | 5,289 (11.7%) |
| Missing values in raw data | 0 |
| Missing values in cleaned data | 36,954 (`pdays` only) |
| Duplicate rows | 0 |
| Rows removed | 0 |
| `pdays` values recoded | 36,954 (`-1` → missing) |
| New column | `was_contacted_before` (`Yes` 8,257 / `No` 36,954) |

## What I found

- `unknown` appears in `job`, `education`, `contact`, and `poutcome`; it was kept rather than replaced with guessed values.
- `pdays = -1` indicates no contact in a previous campaign and matches `previous = 0` in every row.
- `balance`, `duration`, and `campaign` contain extreme values. I kept them because they may be valid observations.

## Cleaning decisions

| Decision | Reason |
|---|---|
| `pdays` `-1` → missing | It is a code, not a number of days; contact history is also represented by `previous`. |
| Added `was_contacted_before` | A `Yes` / `No` flag based on `pdays`; subscription rates are 23.1% for previously contacted clients and 9.2% for others. |
| Kept `unknown` values and outliers | They may contain useful information; replacing or removing them could introduce assumptions. |
| Checked labels and duplicates | No changes were needed. |
| Updated data types | Text columns use `category`, `month` is ordered, and `pdays` uses nullable `Int64`. |

## How I checked the results

- All 45,211 rows and the original target values remain in the same order.
- The raw file was not modified (its MD5 checksum matched before and after cleaning).
- Reversing the `pdays` change and removing the added column restores the original data exactly.
- The exported CSV was reloaded and checked against the cleaned dataframe.

## Project structure

```
bank-marketing-project/
├── data/
│   ├── raw/
│   │   └── bank-full.csv
│   └── processed/
│       └── bank-full-cleaned.csv
├── Notebook/
│   ├── 01_data_inspection.ipynb
│   └── 02_data_processing.ipynb
└── Using_BI/
    └── Bank_Marketing_Clean.pbix
```

## Run it yourself

```bash
git clone https://github.com/al-sumayni/bank-marketing-project.git
cd bank-marketing-project
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open `Notebook/01_data_inspection.ipynb` first, then `Notebook/02_data_processing.ipynb`.

## Good to know

- The raw CSV uses a semicolon (`;`) delimiter; the cleaned CSV uses commas.
- Missing `pdays` values are saved as empty cells in the cleaned CSV.
- One row has `previous = 275`. I kept it because there is no way to verify whether it is an error.
- `duration` is only known after a call ends, so it should not be used when predicting subscription before the call.
- The dataset has no year column, so full dates cannot be created from `day` and `month` alone.

---

Built by [al-sumayni](https://github.com/al-sumayni). The data is the public UCI *Bank Marketing* dataset.
