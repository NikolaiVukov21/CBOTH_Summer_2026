# Cohort – Scenario A, All Models Combined

Runs the Scenario A analysis with **every model pooled into one "Combined" group**. Where the MANU project compares models against each other, Cohort shows how the whole cohort of rabbits behaves over the experiment: the overall trends and changes.

It produces:

- **"Comb" figures:** the MANU figures for the pooled cohort, as line plots and box plots.
- **A statistics workbook** with outliers listed.
- **Sample counts (N).**
- **MAP and lactate analyses:** change over time and time to recovery.

Script: `Rabbit_Low_Cohort.Rmd` (R Markdown). Author: Nikolai I. Vukov.

---

## Quick start

1. Set up the folders as for Scenario A MANU (see below) and put the Excel workbooks and subject log in `Data/Input`.
2. Open `Rabbit_Low_Cohort.Rmd` in RStudio.
3. Click **Knit**, or **Run All**.
4. Find the results in `results/rabbit_<date>/results_<date>_<time>/`.

**You only run the `.Rmd` file.** It runs `Cohort_Reading_Script.R` first to build the dataset. Missing R packages are installed automatically.

### Folder layout

```
Project folder/
├── scripts/            ← Rabbit_Low_Cohort.Rmd and Cohort_Reading_Script.R
├── Data/
│   ├── Input/          ← per-model Excel workbooks + subject log
│   └── analysis_ready_data/   (created by the reading script)
└── results/                   (created by the analysis)
```

---

## Input

The same as Scenario A MANU. The reading script collects every rabbit's sheet from the per-model workbooks and applies the subject log. It saves the dataset of **included rabbits** as `Data/analysis_ready_data/df_INVIVO_scenarioA.csv`, which this analysis reads.

The analysis then labels **every rabbit "Combined"**, whatever its model, so all statistics and figures describe the pooled cohort. The `n` shown in figure legends is the total number of rabbits.

**Timepoints:** Baseline → EOS → EOR → 1 hr → 3 hr → 6 hr → 24 hr

---

## What it produces

Each run creates a new, time-stamped results folder, so earlier results are never overwritten:

```
results/rabbit_YYYY_MM_DD/results_YYYY_MM_DD_HHMM/
├── CSV Files/
├── Single Graphs/
└── Combined Graphs/
```

### Statistics (`CSV Files/`)

| File | Contents |
|---|---|
| `df_Combined_DesStats.xlsx` | For **lactate, pH, pO2 and pCO2** at **Baseline and EOS**: mean, SD, median, IQR, Q1, Q3 and count, plus a list of **outliers** (3 × IQR rule) with each rabbit's ID |
| `df_primary_stats_plt_cb.csv` | Summary statistics for **MAP and lactate** at Baseline, EOS and EOR |
| `df_n_Counts.xlsx` | **Number of rabbits (N)** with data for each measurement and timepoint |
| `df_rel_change_*.csv`, `df_cross_*.csv` | Data behind the change-over-time and time-to-recovery figures |

### Figures (`Combined Graphs/` and `Single Graphs/`)

All figures are high-resolution PNG files (600 DPI).

| Figures | Show |
|---|---|
| `WBC_CMB_…` | **Line plots** (mean over time), all panels together and by panel: vitals, ABG, TEG, CMP |
| `CBC_CMB` | Line plots for the CBC panel |
| `BOX_CMB_…` | **Box plots** of the same measurements, showing the spread across rabbits at each timepoint |
| `FACET_…` | Individual-measurement panels (facet graphs) |
| `LAC_MAP_EOS` | MAP and lactate at end of shock |
| `plot_TPP_rel_change_…` | **% change from EOS** and the area under the curve for MAP and lactate |
| `plot_TPP_cross_…` | **Time to recovery:** when the cohort recovers 80% of its shock-induced change |

---

## Settings you may want to change

| Setting | Where | Default |
|---|---|---|
| Measurements in the statistics workbook | `target_metric_cb` | LAC, pH, pO2, pCO2 |
| Timepoints in the statistics workbook | `target_timepoint_cb` | BL, EOS |
| Timepoint names and spacing on the graphs | `Time_lookup` | BL → 24 hr |
| Label and colour of the pooled group | `Style_Guide` | "Combined", black |

---

## Switched-off sections

These sections are kept in the script but set not to run (`eval = FALSE`):

- **Separate statistics workbook** (`df_Seperate_DesStats.xlsx`): the same statistics, split by model. To produce it, change the chunk's `eval = FALSE` to `eval = TRUE`.
- **Effect-size and non-inferiority analysis:** compares each model against LR. With every rabbit pooled into one group there's nothing to compare against, so it's switched off.

---

## Known issues

- **`Mean()` with a capital M.** The statistics sections call `Mean(VALUE, ...)`. That only works if a package that provides `Mean()` (such as DescTools) is loaded. Otherwise it stops with *"could not find function 'Mean'"*. Changing it to `mean()` makes it safe in every case.
- **The final figure (`NI_ANALYSIS_LAC`) depends on the switched-off effect-size sections.** If those stay off, this last chunk may stop with an error, so switch it off too.
