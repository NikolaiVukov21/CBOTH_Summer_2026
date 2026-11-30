# PAD – Plate Reader Analysis

Turns a plate-reader absorbance export into **blank-corrected group curves**, a set of **timing and size measurements** for each curve, **graphs**, and **one Excel workbook** holding every step.

Script: `PAD_Reading.Rmd` (R Markdown). Author: Nikolai I. Vukov.

---

## Quick start

1. Put the plate-reader export (CSV) in the `Input` folder.
2. Open `PAD_Reading.Rmd` in RStudio and set the file path at the top:
   ```r
   csv_file <- r"(C:\...\PAD\Input\<your file>.csv)"
   ```
3. Click **Run All**, or **Knit**.
4. Find the results in `PAD_Results_/Results_<today's date>/`.

Missing R packages are installed automatically the first time.

---

## Input

One CSV export from the plate reader (e.g. `20261021_PAD-5 CLOFAL_ACR(Absorbance 1_02).csv`), containing:

- **A reading block for each wavelength,** 405 nm and 630 nm. Each block is labelled with its wavelength and has a header row that starts with **"Reading"**.
- **In each block,** one row per reading over time, with an `avg. time [s]` column and one column per well.
- **Well columns named with their plate position in brackets,** e.g. `(A1)`, `(B3)`. The letter is used to group wells.
- **The blank wells as the last three columns.**

The script finds each block on its own, so it doesn't matter where the blocks sit in the file. It also repairs common text-encoding problems in plate-reader exports.

---

## What the script does

### 1. Correct the readings

| Step | Calculation | Why |
|---|---|---|
| Background | **OD = 405 nm − 630 nm** for every well and reading | Removes background (plate and well) absorbance measured at 630 nm |
| Blank | Subtract the **average of the three blank wells** at each time point | Removes the signal that isn't from the sample |
| Milli-OD | OD × 1000 (saved for reference) | Easier-to-read numbers |

The curves and measurements below use the **blank-corrected OD**.

### 2. Average the wells by group

Wells are grouped by plate row letter (A, B, C, …), and each group's wells are averaged at every time point. This gives one curve per group, with time in both seconds and minutes.

**Group F is left out** of the graphs and measurements.

### 3. Measure each group's curve

| Measure | What it means | How it's found |
|---|---|---|
| **Tlag5** | Lag time: when the signal starts to rise | First time the reading is **5% above its starting value** |
| **T1** | Time to peak | Time of the **highest reading** |
| **MA** | Peak height | **Highest reading − lowest reading** in the first 30 min |
| **AUC** | Total signal in the first 30 min | **Area under the curve** from 0 to 1,800 s |
| **T2** | When the fall after the peak levels off | Starting 1 min after the peak, the first time the **drop over the previous minute slows to less than 10 mOD** |
| **T2 − T1** | How long the fall after the peak lasts | T2 minus T1 |

T2 is left blank when the curve never shows a fast fall that then slows down.

---

## Output

Everything goes in a new dated folder: `PAD_Results_/Results_<date>/`.

### `Plots/`

| File | Shows |
|---|---|
| `Group_Seconds.png` | Each group's curve over time (seconds) |
| `Group_Minutes.png` | The same curves over time (minutes) |
| `Annotated Graph.png` | The curves with **Tlag5 ●, T1 ▲ and T2 ■** marked, and a dashed line at T2 (first 4,000 s) |

### `Excels/Pad_Results.xlsx`

One sheet per step, so every number can be traced back to the raw readings:

| Sheet | Contains |
|---|---|
| `df_analytics` | **The results:** Tlag5, T1, MA, AUC, T2 and T2 − T1 for each group |
| `df_points` | The time and reading at each marked point (Tlag5, T1, T2) |
| `df_group` | Group-averaged readings over time (one column per group) |
| `df_group_plt`, `df_group_plt_noF` | The same, in long format (with and without group F) |
| `df_BlankNorm` | Per-well readings after blank correction |
| `df_OD`, `df_mOD` | Per-well 405 − 630 nm readings, in OD and milli-OD |
| `df_405nm`, `df_630nm` | The raw readings for each wavelength |

---

## Settings you may want to change

| Setting | Where | Default |
|---|---|---|
| Input file | `csv_file`, top of the script | – |
| Measurement window (MA, AUC) | `window_end` in `calc_metrics()` | 1,800 s (30 min) |
| Wait after the peak before looking for T2 | `buffer` in `calc_metrics()` | 60 s |
| T2 threshold | `delta_cut` in `calc_metrics()` | −10 mOD per minute |
| Excluded group | `filter(Group != "F")` | Group F |
| Wavelengths | `wavelengths` | 405 and 630 nm |

---

## Testing section

The last section of the script, *Testing*, runs the same measurements on a sample file (`Test_PAD.xlsx`, groups A–E). Its results go to `Sample_Folder/`, so you can check the calculations against values worked out by hand.

**One difference:** the testing copy of `calc_metrics()` doesn't multiply by 1,000 when it measures the fall after the peak. So its T2 threshold is −10 in the sample file's own units, not −10 mOD.

---

## Known issues

- **The input path is hard-coded.** `csv_file` and the test file path point to one computer and must be changed on any other.
- **The annotated graph has no axis labels.** The `coord_cartesian(...)` line is missing a `+` at the end, so the `labs(...)` line below it is never applied.
- **The "Average Blank" column isn't saved.** `df_mOD %>% mutate("Average Blank" = ...)` isn't assigned back to `df_mOD`.
- **The blank wells must be the last three columns.** If the plate layout changes, the blank correction will be wrong.
- **`geom_line(se = FALSE)`:** `se` isn't a setting of `geom_line`, so R prints a warning. It's harmless and can be removed.
