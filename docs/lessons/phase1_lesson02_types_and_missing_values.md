# Phase 1 · Lesson 2 — Data types and missing values

**Goal of this lesson:** give every column the type that matches its meaning, understand *why* values are missing (not just how many), make our first documented data decisions, and save a fast, typed copy of the data.

**Where the work is:** `notebooks/01_data_cleaning_eda.ipynb`, new **sections 5, 6 and 7**. Sections 1–4 (Lesson 1) are unchanged. Every code cell has an explanation before it (objective, why, alternatives) and after it (line-by-line notes, expected output, interpretation).

> All numbers quoted in this lesson were **measured** by running the notebook on the real file (`online_retail_II.xlsx`, 45,622,278 bytes) on 7 December 2026 with pandas 3.0.5. Memory sizes can be different with pandas 2. Your run should reproduce the counts exactly.

---

## 1. Setup changes for this lesson

| Change | Why |
|---|---|
| Add `pyarrow>=15.0` to `requirements.txt`, then run `pip install -r requirements.txt` | pandas needs pyarrow to read and write Parquet files |
| New folder `data/interim/` (with an empty `.gitkeep`) | Stores data that is **typed but not cleaned**. `raw` → `interim` → `processed` shows how much has been done to the data |
| Add `data/interim/*` and `!data/interim/.gitkeep` to `.gitignore` | Data files never go into Git |

**How to add the new cells to your notebook:** the easiest way is to replace your notebook with the attached `01_data_cleaning_eda.ipynb` and run it from top to bottom (*Kernel → Restart Kernel and Run All Cells*). If you prefer to keep your own notebook, copy sections 5–7 into it **in order**, because each section uses variables from the previous ones (`raw_df`, `typed_df`, `missing_value_report`, `PROJECT_ROOT`, `time`).

---

## 2. What the lesson covers

| Section | Topic | Key idea |
|---|---|---|
| 5.1 | Levels of measurement (nominal, ordinal, interval, ratio) | *If you would never compute its average, it is not a number*, so identifiers are text |
| 5.2 | Diagnosing mixed types with `map(type)` | `object` can hide a mixture of `int` and `str` |
| 5.3 | A silent error | `.str` methods return `NaN` for non-strings, with no warning |
| 5.4 | **Hand calculation** of memory | float64 = 8 bytes × rows; category = 1-byte code per row |
| 5.5 | `apply_raw_schema()`: snake_case names and correct types | The `13085.0` → `"13085"` trap (go through `Int64`) |
| 5.6 | `validate_schema_conversion()` | A pipeline must check its own work with `assert` |
| 6.1 | MCAR, MAR, MNAR (Rubin, 1976), with a hand example | The *reason* for missingness decides what we may do |
| 6.2 | Explicit and hidden missing values | Placeholders like `?` and `Unspecified` |
| 6.3 | Is the missing customer ID random? | Compare the two groups; check at invoice level |
| 6.4 | Rows with missing description | Profile them before deciding |
| 6.5 | Documented decisions | What, why, rejected alternatives, business consequence |
| 7 | Saving to Parquet | Keeps types, small, fast; round-trip test |

---

## 3. The main results (measured)

**Mixed types.** `Invoice` contains 1,047,871 integers and 19,500 strings. `StockCode` contains 932,385 integers and 134,986 strings. `Description` contains 4 integers (!). The schema converts all identifiers to text.

**Memory (pandas 3.0.5).** The `Price` column was predicted by hand at 8.14 MiB and measured at 8.14 MiB. `Country` dropped from 21.80 MiB as text to 1.02 MiB as a category, exactly as predicted. The total dropped from 229.84 MiB to 101.59 MiB.

**Missing values.**

| Column | Missing | Share |
|---|---|---|
| `customer_id` | 243,007 | 22.77% |
| `description` | 4,382 | 0.41% |
| hidden: `country = "Unspecified"` | 756 | |
| hidden: `description = "?"` / `"??"` | 92 / 7 | |

**The missing customer IDs are not random.**

| | Without ID | With ID |
|---|---|---|
| Share of rows | 22.8% | 77.2% |
| Share of net line value | 13.7% | 86.3% |
| Median quantity | 1 | 5 |
| Mean unit price | £7.95 | £3.68 |
| Share UK | 98.8% | 89.9% |

The share of missing IDs is 20.5% in the first sheet and 24.9% in the second. **No invoice mixes lines with and without an ID**: 8,752 of 53,628 invoices (16.3%) have no ID at all. So a missing ID is a property of the whole purchase.

**Decision:** keep these rows for product, basket and revenue analysis. Exclude them only from customer-level models, and state in every report that customer models describe **registered customers only**.

**Missing descriptions:** all 4,382 rows have a unit price of £0 and no customer ID, and 61.4% have a negative quantity. They look like internal stock records (an assumption). The decision is postponed to the cleaning lesson.

**Parquet:** the typed file is 6.9 MiB, against 43.5 MB for the Excel file. It reloads in under 0.1 s in my environment, against about 51 s for the Excel file. All types survive the round trip.

---

## 4. Practical exercise 2

Write your answers in new cells at the end of the notebook (code) and in Markdown cells (explanations). Send me the notebook when you're done.

**Exercise 2.1 — Reproduce and record.** Run the full notebook and fill in the Lesson 2 observations log. Write your pandas version (`pd.__version__`). If any **count** differs from the numbers above, investigate before going further.

**Exercise 2.2 — The 4 numeric descriptions.** Find the 4 rows where the original `Description` was a Python `int`. Show them. Compare each description with the `stock_code` of the same row and of other rows: what do you think happened? Why would these rows be a problem for the product classifier in Phase 4?

**Exercise 2.3 — Check an identifier format.** The documentation says a stock code is "a 5-digit number".
1. Write `share_matching(series: pd.Series, pattern: str) -> float`, which returns the share of values that fully match a regular expression. Hint: use `Series.str.fullmatch`, and include a docstring and type hints.
2. Apply it to `stock_code` with the pattern `r"\d{5}"`, then with `r"\d{5}[A-Za-z]?"`. Explain the difference between the two patterns, symbol by symbol.
3. List the 15 most frequent stock codes that match **neither** pattern. Group them into 3–4 business categories and give each one a name. These are guesses, so label them as assumptions.

**Exercise 2.4 — Mean vs. median.** In the group comparison (6.3), customers **with** an ID have a median quantity of 5 but a mean of about 12.4. Without computing anything new, explain what this tells you about the shape of the quantity distribution. Then draw a small example of 5 numbers by hand that has a median of 5 and a mean of 12.

**Exercise 2.5 — Write a decision.** Write a decision row for `country = "Unspecified"` (756 rows), in the same 5-column format as section 6.5: problem, decision, why, rejected alternatives, business consequence.

**Exercise 2.6 — Theory.**
- a) Give one business question from our 8 goals whose answer would **change** if we deleted all rows without a customer ID. Explain the direction of the change.
- b) For each scenario, say whether it is MCAR, MAR or MNAR, and justify it in one sentence:
  1. The website crashed for one hour and no IDs were saved during that hour.
  2. Customers who buy very expensive items prefer not to register an account.
  3. Customer IDs are missing more often for UK orders, and we know the country of every order.

**Still open from Exercise 1:** parts 1.3 (overlap between the sheets) and 1.4 (cancellations) are the starting point of Lesson 3. Try them now. Section 5.3 gives you a strong hint for 1.4.

---

## 5. What comes next

**Lesson 3 — Duplicates, the sheet overlap, cancellations and returns:** exact and near duplicates, what to do with the rows that appear in both sheets, how cancelled invoices and returns are recorded, and how they affect revenue.
