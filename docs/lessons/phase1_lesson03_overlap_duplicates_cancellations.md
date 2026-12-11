# Phase 1 · Lesson 3 — Sheet overlap, duplicates, cancellations and returns

**Goal of this lesson:** find rows that are counted twice, decide what to do with them, and understand the different meanings of negative quantities: cancellations, returns, bad-debt adjustments and stock adjustments.

**Where the work is:** `notebooks/01_data_cleaning_eda.ipynb`, new **sections 8 to 11** (after Lesson 2). Each code cell has an explanation before it and after it.

**Start point:** the typed Parquet file from Lesson 2 (`data/interim/online_retail_ii_typed.parquet`). It loads in a fraction of a second, so you don't need the Excel file any more.

> All numbers below were **measured** by running the notebook on the real file on 11 December 2026. Your counts should be identical.

---

## 1. What the lesson covers

| Section | Question | Answer (measured) |
|---|---|---|
| 8 | Do the two sheets contain the same transactions? | Yes. From 2010-12-01 08:26 to 2010-12-09 20:01, **22,523 rows / 1,088 invoices** are identical in both sheets |
| 8.3 | What do we do? | Keep one copy of each invoice. Rows go from 1,067,371 to **1,044,848** |
| 9 | Are there identical rows inside the data? | **11,812** extra copies (22,813 rows involved), mostly pairs |
| 9.2 | Errors or real repeated purchases? | Can't be proven. The shop does record a product on several lines (2.1% of invoice–product pairs), but the copies are worth only **£54,228 (0.26%)**. Decision: remove the extra copies and document the uncertainty |
| 10 | What do negative quantities mean? | Five transaction types (table below) |
| 10.2 | **Hand calculation** | A sale of 80,995 units (£168,469.60) cancelled 12 minutes later. The net value is £0 |
| 10.4 | Does every cancellation have an earlier sale? | **88.8%** do. The rest probably reverse purchases made before the data starts (left censoring), which leaves **84 customers with a negative net value** |
| 11 | Save | `data/interim/transactions_labelled.parquet` (1,033,036 rows) |

### Transaction types (after removing overlap and duplicates)

| Type | Rule (first match wins) | Rows | Net value |
|---|---|---|---|
| sale | quantity > 0 and price > 0 | 1,007,912 | £20,465,198 |
| cancellation | invoice starts with `C` | 19,104 | −£1,462,051 |
| bad_debt_adjustment | invoice starts with `A` | 6 | −£147,614 |
| stock_adjustment | quantity < 0 and price = 0 | 3,393 | £0 |
| zero_price_line | quantity > 0 and price = 0 | 2,621 | £0 |
| other | none of the above | **0** (checked with `assert`) | |

**Key idea:** a negative quantity doesn't always mean "return". We **label** each row instead of deleting it, because each later phase needs a different view. Revenue uses sales plus cancellations, while baskets and recommendations use sales only.

### The cleaning log so far

| Step | Rows before | Removed | Rows after |
|---|---|---|---|
| Sheet overlap | 1,067,371 | 22,523 | 1,044,848 |
| Exact duplicates | 1,044,848 | 11,812 | 1,033,036 |
| Cancellations and adjustments | 1,033,036 | 0 (labelled) | 1,033,036 |

---

## 2. New Python tools in this lesson

| Tool | What it does | Where |
|---|---|---|
| `set` and `&` | Unique values and their intersection | 8.2 |
| `DataFrame.value_counts()` | Counts each distinct row, used to compare two tables as multisets | 8.2 |
| `isin()` | True if a value is in a list or set | 8.3 |
| `duplicated(keep=...)` | Extra copies (`"first"`) vs every member of a group (`False`) | 9.1 |
| `groupby(..., dropna=False)` | Keeps groups with missing values | 9.1 |
| `np.select` | Vectorised `if / elif / else`; the first true condition wins | 10.3 |
| `pd.Categorical(..., categories=...)` | A category with a fixed list of allowed values | 10.3 |
| `merge(how="left")` | SQL-style LEFT JOIN | 10.4 |

---

## 3. Practical exercise 3

**First, finish Exercise 2** (from my last review): fix `share_matching` with `astype(str)`, print the shares, group the 15 non-matching codes into business categories, and write your own 5 numbers for the mean/median question.

Then write these in new cells after section 11.

**Exercise 3.1 — Reproduce and record.** Run sections 8–11 and fill in the Lesson 3 observations log.

**Exercise 3.2 — Prove two rules give the same result.** In 8.3 we removed the overlap **by invoice**. Write the **date** rule instead: remove the rows of sheet 2 with `invoice_date <= overlap_end`. Then prove with code that both rules remove exactly the same rows. Hint: compare the two resulting DataFrames with `pd.testing.assert_frame_equal` after `reset_index(drop=True)`. In 2–3 sentences, explain why the invoice rule is still the safer one.

**Exercise 3.3 — The row that appears 20 times.** In 9.1 one duplicate group has 20 identical rows. Find it, and show it with its invoice, product, quantity, price and time. Is it more likely a recording error or a real behaviour? Justify your answer, and label it as an assumption.

**Exercise 3.4 — Cancellation rate by country.** For each country, compute:

$$\text{cancellation rate} = \frac{\text{number of cancellation lines}}{\text{number of sale lines}}$$

Show the 5 highest rates, but only for countries with **at least 1,000 sale lines**. Explain why we need that minimum. What could go wrong with a country that has 20 sale lines and 5 cancellations?

**Exercise 3.5 — Hand calculation, then code.** This is a small **illustrative** customer (invented numbers):

| Invoice | Product | Quantity | Unit price |
|---|---|---|---|
| 600001 | A | 10 | 2.50 |
| 600001 | B | 4 | 6.00 |
| 600002 | A | 20 | 2.50 |
| C600003 | A | −5 | 2.50 |
| C600004 | B | −4 | 6.00 |

1. By hand, compute the gross sales, the cancellation value, the net value, and the share of gross sales that was cancelled. Show every step.
2. Build this table as a DataFrame and compute the same four numbers with pandas. Your code must match your hand results.

**Exercise 3.6 — Business thinking.** In Phase 2 we'll predict customer spending.
- a) Why is a customer with a **negative** total net value a problem for that model?
- b) Propose **two** different rules for handling these 84 customers, and give one disadvantage of each.

---

## 4. What comes next

**Lesson 4 — Outliers and the remaining cleaning decisions:** non-product stock codes (postage, manual entries, fees; your Exercise 2.3 categories will help), zero prices, missing descriptions, extreme quantities and prices. Then we save the first clean analytical dataset in `data/processed/`.
