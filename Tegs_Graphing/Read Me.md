# TEG Graphing

Processes the Excel files exported by the **TEG machine** (thromboelastography, a blood-clotting test). It produces:

- cleaned data,
- summary statistics,
- outlier reports,
- publication-ready boxplots with significance markers.

This was the first project of the summer. It currently handles **three rounds of subjects** (see [Known limitations](#known-limitations)).

---

## Quick start

1. **Prepare the Excel file** (see [Input](#input)). It needs an `Original` sheet and a `Cleaned_Data` sheet.
2. **Open `Teg_Master_Script`** and set:
   ```r
   round1 <- (1:3)      # Subject IDs in round 1
   round2 <- (5:8)      # Subject IDs in round 2
   round3 <- (9:12)     # Subject IDs in round 3
   ref_model <- "fWB"   # Model every other model is compared against
   ```
3. **Run the master script.** It asks you to choose the Excel file.
4. **Find the results** in `Output Files/<Excel file name>/`. The `Output Files` folder is created **one level above** the scripts' folder.

You only ever run `Teg_Master_Script`. It loads `Tegs_Function_Script`, which does the work. Missing R packages are installed automatically.

---

## Input

The Excel workbook exported by the TEG machine needs two sheets:

| Sheet | Contents | Who makes it |
|---|---|---|
| `Original` | The raw TEG export. Each sample's details (model, subject, hemoglobin, albumin) are in its `SAMPLEDESCRIPTION` field. | The TEG machine |
| `Cleaned_Data` | The cleaned data, plus an **`Exclude_Instance`** column: **1** = leave this measurement out, **0** or blank = keep it | **You** (see below) |

> [!IMPORTANT]
> **The analysis reads `Cleaned_Data`, not `Processed_Data`.** The script writes its cleaned table to a `Processed_Data` sheet for you to review. Copy that sheet to `Cleaned_Data`, add the `Exclude_Instance` column to mark any measurements you want left out, then run the script again. The script stops with an error if `Cleaned_Data` is missing.

---

## What it does

### 1. Extract and clean

- Reads the `Original` sheet and splits each `SAMPLEDESCRIPTION` into separate columns: model, subject, hemoglobin concentration and albumin treatment.
- Tidies the data: reorders columns, corrects negative values, fills missing hemoglobin values, and adds helper columns used later.
- Writes the cleaned table back into your workbook as a **`Processed_Data`** sheet, and builds a **GraphPad-ready** version.

### 2. Analyse each round

Subjects are split into rounds using the ID ranges you set. For each round:

- **Outliers** are found with the 3 × IQR rule: values more than three interquartile ranges beyond the middle 50% of the data. Each round is analysed **twice**, with all data and with outliers removed, and every removed value is listed.
- **Summary statistics** (mean, SD, median and IQR) are calculated for each group (model × hemoglobin level × albumin treatment).
- **Significance testing:** a one-way ANOVA followed by Fisher's LSD test, giving two kinds of comparison:
  - ⚫ **Black asterisks:** each model compared with the reference model.
  - 🔴 **Red asterisks:** hemoglobin levels compared within the same model.
- **Boxplots** for the four main TEG measures:

  | Measure | Meaning |
  |---|---|
  | **R** (min) | Time until the clot starts forming |
  | **K** (min) | Time for the clot to reach a set strength |
  | **Angle** (degrees) | How fast the clot builds |
  | **MA** (mm) | Maximum clot strength |

If any samples were treated with albumin, the plots are split automatically: one page without albumin and one page with albumin, side by side.

---

## Output

Everything goes in `Output Files/<Excel file name>/`:

| File / folder | Contents |
|---|---|
| `RoundGraphs.pdf` | All boxplots for every round, with and without outliers |
| `Teg_Subject_Statistics.xlsx` | Summary statistics for each round, with and without outliers |
| `PNG_Output/`, `HTML_Output/` | The same summary tables as images and web pages |
| `GraphPad_Export.xlsx` | Data in GraphPad format (see [Known limitations](#known-limitations)) |

The `Processed_Data` sheet is also added to your original Excel file.

---

## How the code is organised

For anyone editing the code. `Tegs_Function_Script` is built as an **extract → transform → load** pipeline:

| Section | Role |
|---|---|
| Packages / Libraries | Installs and loads the required R packages |
| Extracting & Cleaning | Reads and cleans the data, writes `Processed_Data`, creates the output folder |
| Universal Functions | The reusable functions below |
| Round 1–3 Processing | Runs the functions on each round |
| Output Generation | Collects all plots into `RoundGraphs.pdf` and saves the statistics workbook |

| Function | What it does |
|---|---|
| `ADetection()` | Checks whether any samples are albumin-treated (`Alb = "A"`); the layout of the tables and plots adjusts to the answer |
| `ExportGroupStats()` | Summary statistics per round and group, exported as Excel, PNG and HTML tables |
| `DetectOutliers()` | Finds outliers (3 × IQR), and returns both the cleaned data and a table listing every removed value |
| `generate_hmt_plots()` | ANOVA + Fisher's LSD, then boxplots with significance asterisks for R, K, Angle and MA |

Plots are stored internally as `p_<data>_<round>_page<n>`:

- `<data>`: 1 = all data, 2 = outliers removed
- `<round>`: the round number
- `<n>`: the page number (page 2 exists only when albumin-treated samples are present)

---

## Known limitations

- **Fixed at three rounds.** `round1` to `round3` are hard-coded. The goal is to accept any number of rounds and subjects.
- **Round 3 leaves out every model whose name contains "CFF".**
- **The GraphPad export has two bugs:**
  - It saves the wrong workbook: `saveWorkbook(wb, ...)` should be `saveWorkbook(Graphpadwb, ...)`.
  - It's only written the first time a file is processed, because the save sits inside the `if (!dir.exists(Results_Folder))` block. Moving both lines below that block fixes it.
- **There are two outlier steps.** `ExportGroupStats()` removes outliers before calculating its statistics; `DetectOutliers()` reports them and produces the outlier-free data used for the plots. Both use the 3 × IQR rule.
