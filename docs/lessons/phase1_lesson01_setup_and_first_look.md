# Phase 1 · Lesson 1 — Project setup and first look at the data

**Goal of this lesson:** understand the business problem and the dataset, set up a professional project and Python environment, download the data with code, and make a first, honest inspection of it.

**Files created in this lesson**

| File | Purpose |
|---|---|
| `README.md` | Short project description and setup instructions (it grows every phase) |
| `requirements.txt` | The Python libraries this project needs |
| `.gitignore` | Tells Git which files must never be committed |
| `src/__init__.py` | Makes `src/` a Python package, ready for reusable modules |
| `notebooks/01_data_cleaning_eda.ipynb` | Sections 1–4: acquisition and first inspection |
| `docs/lessons/` | Lesson guides like this one |

---

## 1. The business problem

Imagine you have just joined a UK-based online retailer as a Data Scientist. The company sells mostly gift and home-decoration items, and many of its customers are wholesalers (shops that buy in bulk to resell).

Management gives you eight questions. Look at how they **depend on each other**:

```
                 ┌────────────────────────────────────┐
                 │  Phase 1: reliable analytical data  │  ← everything depends on this
                 └──────────────────┬─────────────────┘
       ┌──────────────┬─────────────┼──────────────┬──────────────┐
       ▼              ▼             ▼              ▼              ▼
  Spending        Inactivity     Product        Segments      Baskets
  (regression)    (classif.)     categories     (K-Means,     (Apriori)
                                 (Naive Bayes)   PCA)
       └──────────────┴─────────────┼──────────────┴──────────────┘
                                    ▼
                    Recommendations  →  Dashboard
```

This is why the project is **one integrated system**: the same cleaned customer table feeds the spending model, the inactivity model and the segmentation; the same transaction table feeds market-basket analysis and the recommender.

**Key idea:** a model is never better than the data it learns from. A cleaning mistake in Phase 1 (for example counting cancelled orders as sales) silently damages every model in Phases 2–11. That is why Phase 1 is long and careful.

---

## 2. The UCI Online Retail II dataset

Facts below come from the [UCI dataset page](https://archive.ics.uci.edu/dataset/502/online+retail+ii). They are **documented facts, not yet measured by us**. In the notebook we check them against the real file.

| Property | Documented value |
|---|---|
| Creator | Daqing Chen (donated 2019) |
| Instances (rows) | 1,067,371 |
| Period | 01/12/2009 to 09/12/2011 (UK date format: day/month/year) |
| File | `online_retail_II.xlsx`, about 43.5 MB |
| Licence | CC BY 4.0 (free to use, including commercially, if we credit the source) |
| Citation | Chen, D. (2012). Online Retail II [Dataset]. UCI ML Repository. https://doi.org/10.24432/C5CG6D |

### Variables (as documented)

| Variable | Documented meaning | First thoughts |
|---|---|---|
| `InvoiceNo` | 6-digit transaction number. A code starting with **"c"** means a **cancellation** | An identifier, not a number we can do maths with. Cancellations will need special treatment. |
| `StockCode` | 5-digit product code | Also an identifier. "Documented as 5 digits" is a claim to verify. |
| `Description` | Product name | Free text → input for product classification (Phase 4). |
| `Quantity` | Units of the product in this transaction | Numeric. What does a negative value mean? |
| `InvoiceDate` | Date and time of the transaction | Essential for time-based features and chronological splits. |
| `UnitPrice` | Price per unit in pounds sterling (£) | Revenue per line = Quantity × UnitPrice. |
| `CustomerID` | 5-digit customer number | Identifier. Needed for every customer-level model. |
| `Country` | Country where the customer lives | Categorical variable. |

### What does one row represent?

This is the most important question to ask about any dataset. Here, one row is **one product line inside one invoice**. An invoice (a basket) with 12 different products produces 12 rows. So:

- number of rows ≠ number of orders,
- number of rows ≠ number of customers.

This is called the **grain** (or granularity) of the data. Later we will build tables at other grains: one row per invoice, one row per customer, one row per product.

### Documentation vs. the real file

Documentation describes the data; the file **is** the data. Column names, formats and even row counts can differ between them. Our rule for the whole project: **trust what you measure, and record every difference.** The notebook prints the real column names so you can compare them with the table above.

---

## 3. Project architecture

We follow the structure you proposed, with small, justified changes.

```
E-Commerce-Intelligence-Recommendation-Platform/   ← the repository root is the project root
├── data/
│   ├── raw/          original files, never modified (read-only by convention)
│   └── processed/    cleaned datasets produced by our code
├── notebooks/        01_... to 10_...  (learning + documentation)
├── src/              reusable modules (created when needed)
├── tests/            automated tests for src/
├── models/           saved models
├── dashboard/        Phase 11 application
├── reports/figures/  exported charts
├── docs/lessons/     lesson guides  (NEW)
├── README.md
├── requirements.txt
└── .gitignore
```

**Why raw and processed are separate.** Raw data is our "evidence". If we overwrite it with cleaned data and later discover a cleaning mistake, we cannot go back. Keeping raw data untouched means the whole pipeline can always be re-run from the original source.

**Changes I made, and why**

| Change | Reason |
|---|---|
| The repository root is the project root (no extra `ecommerce-intelligence-platform/` folder inside it) | Your GitHub repository already plays that role. An extra nested folder would make every path longer for no benefit. |
| Added `docs/lessons/` | Phase 12 needs methodology and dataset documentation. Writing lesson notes as we go means that documentation grows naturally. |
| Added `reports/figures/` | Charts used in the README and reports need a stable home. |
| Added `src/__init__.py` | Makes `src` an importable package (`from src.data_processing import ...`). |
| Did **not** create empty `src/*.py` modules or notebooks `02`–`10` yet | Rule 3 (progressive development). A module is created when we have a stable function to put in it. Empty files suggest work that does not exist. |
| `.gitkeep` files in empty folders | Git tracks files, not folders. An empty file named `.gitkeep` keeps the folder in the repository. |

**Notebooks vs. modules: when do we move code?** We explore in notebooks. A function moves to `src/` when (1) it works and has been checked, (2) we need it in another notebook or in the dashboard, and (3) it is worth testing automatically. The first move will happen at the end of Phase 1 cleaning, when the cleaning functions become `src/data_processing.py` with tests in `tests/`.

---

## 4. Development environment and libraries

### Why a separate environment?

An **environment** is an isolated Python installation with its own set of libraries. Without one, every project on your computer shares the same libraries, and upgrading pandas for one project can break another. With one environment per project, each project has exactly the versions it needs, and anyone can rebuild it from `requirements.txt`.

| Tool | Advantage | Disadvantage |
|---|---|---|
| **conda (chosen)** | Already installed with your Anaconda; manages the Python version too | Environments take more disk space |
| `venv` | Built into Python, light | Uses whatever Python version is installed |
| Poetry / uv | Precise dependency locking | Extra tools to learn; not needed yet |

We use conda to create the environment and **pip** to install the libraries from `requirements.txt`. This is a common, simple pattern. (Rule of thumb: once you use pip inside an environment, keep installing with pip there, to avoid two tools fighting over the same packages.)

### Libraries for Phase 1

| Library | Role |
|---|---|
| pandas | Tables: loading, cleaning, grouping, joining |
| numpy | Fast numerical arrays; the engine under pandas, and our tool for implementing algorithms from scratch |
| openpyxl | The "engine" pandas uses to read `.xlsx` files |
| matplotlib, seaborn | Charts for EDA |
| jupyterlab, ipykernel | Notebooks, and connecting the notebook to our environment |
| pytest | Automated tests (used when functions move to `src/`) |

We add libraries **only when a phase needs them** (scikit-learn in Phase 2, mlxtend in Phase 8, Streamlit in Phase 11). Fewer dependencies = fewer things that can break.

**Why `>=` versions and not exact pins?** `pandas>=2.2` means "version 2.2 or newer". This keeps installation easy while the project is young. When we produce final results (and before deployment) we will record exact versions with `pip freeze` so experiments are fully reproducible.

---

## 5. Step-by-step setup on your Windows computer

Open the **Anaconda Prompt** from the Start menu (not the normal Command Prompt, because the Anaconda Prompt knows where conda is).

### Step 5.1 — Check Git

```bat
git --version
```

Prints the installed Git version. If you get "not recognized", install Git for Windows from https://git-scm.com and reopen the Anaconda Prompt.

### Step 5.2 — Get the repository

```bat
cd %USERPROFILE%\Documents
git clone https://github.com/ghaflareda-ds/E-Commerce-Intelligence-Recommendation-Platform.git
cd E-Commerce-Intelligence-Recommendation-Platform
```

- `cd %USERPROFILE%\Documents` moves into your Documents folder. `%USERPROFILE%` is a Windows variable that contains your home folder path.
- `git clone <url>` downloads the repository and its full history into a new folder.
- The last `cd` enters the project folder. **Every following command must be run from here.**

If you already cloned it, run `git pull` instead to get the newest files.

### Step 5.3 — Create and activate the environment

```bat
conda create -n ecom-ml python=3.12 -y
conda activate ecom-ml
```

- `conda create -n ecom-ml` creates a new environment named `ecom-ml`.
- `python=3.12` installs Python 3.12 inside it. We choose a recent, stable version that all our libraries support.
- `-y` answers "yes" to the confirmation question automatically.
- `conda activate ecom-ml` switches to the environment. The prompt now starts with `(ecom-ml)`. **Activate it every time you open a new terminal.**

### Step 5.4 — Install the libraries

```bat
pip install -r requirements.txt
```

`-r` means "read the list of packages from this file". pip downloads each library and the libraries they depend on.

Check it worked:

```bat
python -c "import pandas, numpy, openpyxl; print(pandas.__version__, numpy.__version__)"
```

`python -c "..."` runs one line of Python directly. If it prints two version numbers without errors, the installation worked. **Write these two versions in your observations log.**

### Step 5.5 — Register the environment in Jupyter

```bat
python -m ipykernel install --user --name ecom-ml --display-name "Python (ecom-ml)"
```

Jupyter runs code through a **kernel**. This command creates a kernel that uses our environment's Python. Without it, Jupyter might run your notebook with Anaconda's base Python, which has different library versions: a very common source of "it works on my machine" bugs.

### Step 5.6 — Start Jupyter

```bat
jupyter lab
```

A browser tab opens. Open `notebooks/01_data_cleaning_eda.ipynb`, check that the kernel in the top-right corner says **Python (ecom-ml)**, then run the cells **in order** with `Shift + Enter`.

(If you prefer VS Code: open the project folder, open the notebook, and select the "Python (ecom-ml)" kernel.)

---

## 6. Dataset acquisition and inspection

Everything for this part is in the notebook, sections 4.1 to 4.10. Every code cell has a Markdown cell before it (objective, why, alternatives) and after it (line-by-line notes, expected output, how to interpret).

| Section | What it does | Key concept |
|---|---|---|
| 4.1 | Imports and project paths | Paths relative to the project root, failing fast |
| 4.2 | Download the zip from UCI | Reproducibility, error handling, idempotent cells |
| 4.3 | List and extract the Excel file | Never assume what is inside an archive |
| 4.4 | Load **every** sheet | `read_excel` loads only the first sheet by default |
| 4.5 | Combine sheets + `source_sheet` column | `concat` aligns by column name; traceability |
| 4.6 | `head`, `tail`, `sample` | Sorted files can hide problems |
| 4.7 | `info()` | Data types and non-null counts |
| 4.8 | Missing value report | Counts **and** percentages |
| 4.9 | `describe()` | Mean vs. median, impossible values |
| 4.10 | `nunique()` and date ranges | Grain of the data; time coverage |

**An honest note on numbers.** I wrote and tested this code, but I could not download the real dataset from my workspace (the UCI server is not reachable from it). So this lesson contains **no dataset statistics**: the only numbers quoted are the ones documented on the UCI page. The real numbers will come from your run. This is exactly the discipline we want in the whole project: *measured* results are separate from *documented* claims and from *assumptions*.

---

## 7. Practical exercise 1 — "Know your data"

Do these in new cells at the end of the notebook (after section 4.10). Don't look for answers online first: reason from the data. Send me your code, your outputs and your answers, and I will review them.

**Exercise 1.1 — Observations log.** Run the whole notebook and fill in the observations table at the end with your **measured** values.

**Exercise 1.2 — Reconcile with the documentation.** Write a short table comparing the UCI documentation with what you measured: column names, number of rows, date range. For each difference, write one sentence with a possible explanation, and label it clearly as an *assumption* if you cannot prove it yet.

**Exercise 1.3 — Do the sheets overlap?** Using the per-sheet date ranges from section 4.10:
1. Is there a period that appears in **both** sheets?
2. If yes, write code that counts how many rows from each sheet fall inside the overlapping period.
3. Write 2–3 sentences: what problem could this cause if we simply combine the sheets and compute total revenue?

**Exercise 1.4 — Cancellations.** The documentation says cancelled invoices start with the letter "c". Write code that counts how many rows have an invoice code starting with "C" or "c". Hint: the invoice column may contain a mix of numbers and text, so think about what you must do before you can use string methods like `.str.startswith()`. Then answer: does every cancellation row have a negative quantity? (Check it, don't assume it.)

**Exercise 1.5 — Write a reusable function.** Write `summarise_column(df, column)` that returns a dictionary with: the column's dtype, number of missing values, percentage missing, number of unique values, and 5 example values. Requirements: a docstring, type hints, and a clear error (`KeyError` with a helpful message) if the column does not exist. Apply it to every column with a loop.

**Exercise 1.6 — Business thinking (short written answers).**
- a) Give two possible business reasons why some rows have no customer identifier.
- b) Which of the eight business questions **cannot** use rows without a customer identifier? Which ones **can**?
- c) Give two possible reasons for a negative quantity.

---

## 8. What comes next

**Lesson 2 — Data types and missing values:** we will decide the correct type for every column (identifiers as text, dates as datetime, etc.), investigate missing values in depth, make our first documented cleaning decisions, and save a fast typed copy of the data so we don't have to read the slow Excel file again.
