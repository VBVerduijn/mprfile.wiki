# Quick start

## 1. Put your files in one folder

- **One calibrant measurement**, e.g. MassFerence P1. Its file or sample name should contain *ladder*, *calib*, *massference*, *mpf* or *standard* so it's found automatically; otherwise name it explicitly.
- **Your sample measurements**, recorded **on the same day, on the same instrument, with the same camera settings** as the calibrant. mprfile checks this and warns if not.

No data yet? Generate simulated demo files:
```python
from mprfile.demo import make_demo_files
make_demo_files("demo_data")      # demo_ladder.mpr + demo_sample.mpr
```

## 2a. No coding: the notebook

```
conda activate mpr
jupyter lab
```
Open **`analyze_measurements.ipynb`**, set the folder in the first code cell and choose **Run → Run All Cells**:

```python
DATA_FOLDER    = "demo_data"          # folder with your .mpr files
CALIBRANT_FILE = None                 # None = auto-detect, or "002_Ladder.mpr"
CALIBRANT      = "MassFerence P1"     # or the calibrant's masses in kDa: [86, 172, 258, 344]
SAMPLE_FILES   = "*.mpr"
OUTPUT_FOLDER  = "results"
```
The notebook shows the calibration, a report per sample, a summary table and an overlay of all samples. Its last section is the [[Interactive ROI Tool]].

## 2b. No coding: one command

In the Miniforge/Anaconda Prompt:
```
conda activate mpr
cd C:\path\to\your\data
mpr-analyze
```
```
Calibrant file (auto-detected): demo_ladder.mpr
Calibration(mass = -30913·contrast -1.308 kDa, R²=0.99999) [MassFerence P1]
demo_sample.mpr: 2030 binding events -> 70 kDa (12%), 151 kDa (56%), 300 kDa (22%), 449 kDa (6%)
  ! Peak 1 (70 kDa): below calibrated range (86–516 kDa); cut off by lower mass limit (40 kDa)
Results written to ...\results
```

## 3. The results folder

| File | Contents |
|---|---|
| `all_reports.pdf` | calibration page plus one page per sample |
| `summary.csv` | one row per peak for all samples: mass, ± fit, σ, events, %, notes (opens in Excel) |
| `settings_used.csv` | every analysis setting, for your lab notebook |
| `calibration/calibration.json` | the calibration, reusable for later samples |
| `calibration/calibration_report.pdf/.png` | calibrant histogram, calibration line, residuals |
| `calibration/calibration_peaks.csv`, `ladder_check.csv` | calibration peaks and the independent ladder check |
| `<sample>/report.pdf/.png` | the sample page (figure below) |
| `<sample>/peaks.csv` | the sample's peak table |
| `<sample>/events.csv` | **every particle** with its contrast, mass, position and time |
| `<sample>/info.csv`, `warnings.txt` | sample metadata, QC numbers and all warnings |
| `<sample>/rois.json`, `roi_model_comparison.csv` | only with manual ROIs: the exact choice and the statistics |

[[/images/sample_report.png|alt=Sample report]]

How to read a report: see [[Analysing Samples]].

## 4. Next steps

- Peaks too close together, or a shoulder you know is real? Choose ROIs yourself: [[Manual ROIs and Overfitting]].
- Many measurement days? Reuse a calibration: `mpr-analyze new\*.mpr --calibration results\calibration\calibration.json`.
- Scripting: [[API Reference]] and the tutorial notebook `mpr_tutorial.ipynb`.
