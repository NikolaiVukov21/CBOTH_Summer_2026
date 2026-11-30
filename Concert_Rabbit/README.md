# Rabbit Experiment Analysis – Scenarios A & B

This repository holds the analysis code for the CONCERT rabbit experiments. Each scenario has its own folder:

| Folder | What's in it |
|---|---|
| **Scenario A** | Statistics and figures for the Scenario A experiments |
| **Scenario B** | Statistics and figures for Scenario B, plus a tool for converting older Excel files |

All scripts are written in R. Open them in RStudio, then click **Knit** or **Run All**. Missing R packages are installed automatically the first time a script runs.

---

## Scenario A

Contains two versions of the Scenario A analysis:

| Project | Status |
|---|---|
| **MANU** |  **Current version: use this one.** |
| Lowres | Older version, kept for reference. MANU is built on it. |

Both versions read the per-rabbit Excel workbooks, combine them into one dataset, and produce summary statistics, figures and sample counts (N) comparing each treatment model against the LR control. See the README inside the MANU folder for details.

---

## Scenario B

Contains three folders:

| Folder | Purpose |
|---|---|
| **Processing_Old_Excels** | Converts older, inconsistently formatted Excel files into the standard layout |
| **Visualizations** | Main Scenario B analysis: statistics and figures |
| **Poster Presentation** | ANOVA excel used for a fellow intern's poster: heart-rate change from baseline |

> **Note:** *Visualizations* and *Poster Presentation* read the Excel files the same way as the Scenario A scripts.

### Processing_Old_Excels

Older Scenario B spreadsheets don't share one layout: variables, timepoints and rabbit IDs sit in different places from file to file. This script turns them into the standard format.

1. **Reads every Excel file** in the chosen folder.
2. **Recognises each cell** by matching it against built-in lists of names. It identifies variables (e.g. "Hb" → HGB), test groups (CBC, ABG, …), timepoints (e.g. "End of Shock" → EOS, "1st Bleed" → 10%) and rabbit IDs.
3. **Works out each sheet's layout,** such as whether the variable names run across the top or down the side, so it can pair every number with its variable and timepoint.
4. **Saves two files** in the project folder:
   - `Master_Parsed_Results.csv`: every value found, one per row.
   - `Formatted_Master_Results.xlsx`: one sheet per rabbit, in the standard layout used by the other scripts.

**Before running:** change the folder path at the top of the script (`files_Path`) to where the old Excel files are stored, or leave it blank (`" "`) to choose the folder when the script runs.

### Visualizations

The main Scenario B analysis. It compares **fWB, EM and LR** across the experiment's timepoints:

**Baseline → EOS → EOR → 1st–4th bleed → EOB → 1 hr → 24 hr → 48 hr**

It produces:

- **Summary statistics** for each measurement, model and timepoint (N, min, median, max, mean, SD).
- **Time-course figures:**
  - coagulation (Fib, APTT, PT, TT),
  - blood gas (pH, pO2, pCO2),
  - heart rate and MAP,
  - chemistry, CBC and lactate.
- **MAP and lactate analysis:**
  - % change from end of shock and area under the curve,
  - effect size versus LR,
  - time to recovery.
- **Sample counts (N)** per model and timepoint, as an Excel workbook and as graphs.

**Input:** `analysis_ready_data/df_INVIVO_scenarioB.csv`

**Output:** figures (PNG) and tables (CSV and Excel) in the results folders.

**To change which rabbits are included,** edit the ID list under *Selecting Specific Models* (e.g. `B-LR 01–20`).

### Poster Presentation

Reads selected Scenario B Excel files and calculates each rabbit's **change in heart rate (bpm) from baseline** for the poster figures.

---

## Where this fits in the overall project

1. **PDF Reader** (`R_Script_PDF`): turns the scanned lab printouts into Excel workbooks.
2. **REDCap Uploader** (`R_Script_Excel`): uploads the reviewed workbooks to REDCap.
3. **This repository:** reads the same workbooks to produce the statistics and figures for each scenario.
