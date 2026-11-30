The **MANU** project builds on the earlier Low Res project. It reuses the Low Res processing and analysis scripts, extended to meet the criteria of the newer MANU project.

> **Note:** The code is a recreation of Yuxin Wang's original MANU CONCERT code.

## What it does

The two scripts take the per-rabbit Excel workbooks for Scenario A and turn them into **summary statistics, publication figures and sample counts**. They compare each treatment model against the LR control at every timepoint.

| Script | Role |
|---|---|
| `Lowres_ReadingData_INVIVO_Script.R` | **Reads the data.** Collects every rabbit's results into one clean dataset. |
| `Rabbit_low_INVIVO_Updated.Rmd` | **Analyses it.** Runs the statistics and produces all figures and tables. |

**You only run the `.Rmd` file.** It runs the reading script automatically as its first step.

---

## Before you start

**Folder layout.** The scripts expect this structure. Missing `Data` and `Input` folders are created automatically.

```
Project folder/
├── scripts/          ← both scripts live here
├── Data/
│   ├── Input/        ← put the Excel workbooks and the subject log here
│   └── analysis_ready_data/   (created by the scripts)
└── results/                   (created by the scripts)
```

**Input files** (in `Data/Input`):

- **One workbook per model,** named as in the list inside the reading script (e.g. `CONCERT Y2 Low Res - A-LR.xlsx`). Each rabbit is on its own sheet, in the standard layout used by the lab data sheets.
- **The subject log:** `Scenario A-Experimental Subject Log-UMB.xlsx`. Its second sheet says which rabbits are included or excluded, and which are internal.

Excel files dropped directly in the project or `Data` folder are moved into `Input` automatically.

---

## How to run

1. Open `Rabbit_low_INVIVO_Updated.Rmd` in RStudio.
2. Click **Knit**, or **Run All**.
3. Missing R packages are installed automatically the first time.

---

## Step 1 – Reading the data (`Lowres_ReadingData_INVIVO_Script.R`)

1. **Picks the models to include.** A list in the script names each model's workbook with an include switch (`TRUE`/`FALSE`). These models are currently switched on: fWB, sWB, LR, WBA-pHb, and WBA-EM v2.0 and v3.0. Every SAC model is switched off.
2. **Reads every rabbit's sheet** in those workbooks. It skips template sheets (names containing "Round", "Example" or "Sheet"), tidies clock times, and attaches each measurement's group and units.
3. **Applies the subject log.** It splits the rabbits into **included** and **internal** groups.
4. **Saves three files** in `Data/analysis_ready_data`:

| File | Contains |
|---|---|
| `df_INVIVO_scenarioA_Master.csv` | All rabbits read |
| `df_INVIVO_ScenarioA.csv` | Included rabbits only (used for the analysis) |
| `df_INVIVO_scenarioA_internal.csv` | Internal rabbits only |

---

## Step 2 – Analysis (`Rabbit_low_INVIVO_Updated.Rmd`)

1. **Safety check.** It stops with a clear message if a rabbit marked *Included* in the log is missing from the data. That's usually a sheet-naming mismatch.
2. **Summary statistics** for every measurement, model and timepoint: N, min, median, max, mean and SD. Timepoints run from Baseline, EOS and EOR through 1 h, 3 h, 6 h and 24 h.
3. **MANU figures:** multi-panel time-course plots for blood gas, CBC, chemistry, TEG and vitals, plus MAP and lactate at end of shock.
4. **Non-inferiority (NI) analysis** for **MAP and lactate**:
   - **% change from EOS,** and the **area under the curve** from EOS to each later timepoint.
   - **Effect size versus LR,** using sWB versus LR as the target, with a 30% margin.
   - **Time to recovery:** when each rabbit recovers 80% of its shock-induced change. Rabbits that didn't survive to 24 h are excluded from this step.
5. **Sample counts (N)** per model and timepoint, as an Excel workbook and as graphs.

### Where the results go

Each run creates a new, time-stamped folder, so earlier results are never overwritten:

```
results/rabbit_YYYY_MM_DD/results_YYYY_MM_DD_HHMM/
├── CSV Files/        ← statistics tables and the N-count workbook (df_n_Counts.xlsx)
├── Single Graphs/    ← one figure per measurement or analysis
└── Combined Graphs/  ← multi-panel MANU and NI figures, ready for publication
```

Figures are saved as high-resolution PNG files (600 DPI).

---

## Common changes

| To… | Change… |
|---|---|
| Add or remove a model | its include switch in `master_dataset` (reading script) **and** its row in `Style_Guide` (`.Rmd`, which also sets its colour and label) |
| Use a different subject log | `log_filename` at the top of the reading script |
| Rename or add timepoints | the `Time_lookup` table in the `.Rmd` |
