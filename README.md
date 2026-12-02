# Rabbit Summer 2026

Code for projects carried out during summer 2026 for the **CBOTH lab** at the University of Maryland, Baltimore. The repository was created in June 2026 by **Nikolai I. Vukov**, summer intern.

All code is written in R.

> [!NOTE]
> To download and access this github:
>- please make sure you have `Git` installed on your device
>- Follow the `Terminal_Commands` Markdown file to download and save a local instance of this github onto your device 

## Projects at a glance

| # | Project | Folder Name |What it does | Status |
|---|---|---|---|---|
| 1 | [TEG](#1-teg) | [Tegs_Graphing](Tegs_Graphing) |Statistics, tables and graphs for TEG (clotting) results | ✅ Completed: needs to scale |
| 2 | [Concert_Rabbit](#2-concert_rabbit) | [Concert_Rabbit](Concert_Rabbit) | Statistics and figures for the CONCERT rabbit experiments (Scenarios A & B) | ✅ Completed |
| 3 | [Cohort](#3-cohort) | [Cohort](Cohort) | The Scenario A analysis with all models pooled together, to show overall trends | ✅ Completed |
| 4 | [PAD](#4-pad) | [PAD](PAD) | Plate-reader absorbance analysis: group curves, timing measurements and an Excel workbook | ✅ Completed |
| 5 | [REDCap](#5-redcap) | [REDCap](REDCap) | Reads scanned lab reports and uploads the results to the REDCap database | ✅ Completed |

---

## 1. TEG

The first project of the summer. It was a chance to get back into R, set up this repository, and get comfortable with the environment.

**What it does:** takes an Excel workbook of TEG (thromboelastography, a clotting test) results and compares each model against a reference model (fWB by default). It produces:

- **A cleaned copy of the data,** saved back into the workbook.
- **A GraphPad-ready export** (`GraphPad_Export.xlsx`).
- **Summary statistics** (mean, SD, median, IQR) for each round of subjects, both with and without outliers, saved to `Teg_Subject_Statistics.xlsx` and as PNG and HTML tables.
- **Outlier tables and graphs.**

Results are saved in `Output Files/<workbook name>/`.

**How to use:** in `Teg_Master_Script`, set which subjects belong to each round and the reference model, then run it. It asks you to choose the Excel file.

**Known limitation:** the script currently handles a fixed set of three subject rounds. It should be extended to accept any number of rounds and subjects set by the user.

---

## 2. Concert_Rabbit

Statistics and figures for the CONCERT rabbit experiments.

### Scenario A

| Project | Status | Description |
|---|---|---|
| **MANU** | ✅ Completed | **Current version.** Reads the per-rabbit Excel workbooks and produces summary statistics, publication figures and sample-count (N) sheets, comparing each model against the LR control. |
| Lowres | ⛔ Abandoned | Earlier version that MANU is built on. Work moved to MANU and REDCap. Its reading script was rewritten to scale better, but its plotting file was not. |

Both are recreations of **Yuxin Wang's** original CONCERT code.

### Scenario B

| Project | Status | Description |
|---|---|---|
| **Processing Old Excels** | ✅ Completed | Converts the older Scenario B Excel logs (models B-B, B-LR and B-PRC) into the standard format used by the newer logs. |
| **Visualizations** | ✅ Completed | Statistics and figures comparing fWB, EM and LR across the Scenario B timeline (baseline through 48 h after resuscitation). |
| **Poster Presentation** | ✅ Completed | Heart-rate change from baseline, for a poster. |

**How Processing Old Excels works.** The old logs don't share one layout. The script recognises each cell (variable, test group, timepoint, rabbit ID or number) by matching it against built-in lists of names. It then works out how the sheet is laid out, and pairs each number with its nearest variable and timepoint.

**Known limitation:** sheets with merged cells or little structure may not convert correctly, so check the output for those files.

---

## 3. Cohort

Runs the Scenario A analysis with **every model pooled into one group**, to show overall trends and changes across the whole cohort rather than model-by-model differences. It uses the same Scenario A dataset as MANU.

It produces:

- **'Comb' figures:** the MANU figures for the pooled cohort, as line plots and box plots.
- **Statistics workbooks:** the median and spread for each measurement and timepoint, with outliers listed, both by model and combined.
- **Sample-count (N) sheets.**
- **MAP and lactate analysis:** change from end of shock, area under the curve, effect size, and time to recovery.

---

## 4. PAD

Analyses plate-reader absorbance data for the PAD project. It takes one plate-reader export and turns it into group curves, timing measurements and a single Excel workbook.

**What it does:**

1. **Reads the plate-reader export** (CSV) and finds the 405 nm and 630 nm reading blocks, wherever they sit in the file.
2. **Corrects the readings.** For each well:
   - subtracts the 630 nm background reading from the 405 nm reading,
   - subtracts the average of the blank wells (the last three columns),
   - converts to milli-OD (×1000).
3. **Averages the wells by group.** Wells are grouped by plate row letter (A, B, C, …).
4. **Measures each group's curve:**

   | Measure | Meaning |
   |---|---|
   | **Tlag5** | when the reading first rises 5% above its starting value |
   | **T1** | time of the peak |
   | **MA** | peak height (highest minus lowest reading in the first 30 min) |
   | **AUC** | area under the curve over the first 30 min |
   | **T2** | after the peak, when the reading begins falling steadily (a drop of more than 10 mOD per minute) |
   | **T2 − T1** | time from the peak to that decline |

**Output**, in `PAD_Results_/Results_<date>/`:

- **`Plots/`:** group curves over time (in seconds and in minutes), and an annotated graph marking Tlag5, T1 and T2.
- **`Excels/Pad_Results.xlsx`:** every step on its own sheet, from the raw 405/630 nm readings to the final group measurements.

**Before running:** set the input file path (`csv_file`) at the top of the script. Group F is left out of the plots and measurements. The *Testing* section at the end runs the same calculations on a sample file (`Test_PAD.xlsx`), as a check.

---

## 5. REDCap

Moves lab data into the university's **REDCap** database, so results don't have to be entered by hand.

| Part | Status | Description |
|---|---|---|
| Setup script | ✅ Completed | Saves the REDCap access key securely, as a one-time setup. |
| Excel upload script | ✅ Completed | Checks the Excel workbooks and uploads them to REDCap. |
| PDF reader script | ✅ Completed | Reads scanned lab printouts (ABG, CBC, CMP, TEG, Coag) into Excel. Uncertain values are flagged for review. |
