# Analysing samples

```python
from mprfile import calibrate, analyze_sample, analyze, AnalysisSettings
cal = calibrate("002_Ladder.mpr", "MassFerence P1")
r = analyze_sample("019_sample.mpr", cal)          # one file
r.peaks, r.events, r.qc, r.warnings

res = analyze("data/*.mpr", out="results")          # all files; calibrant auto-detected
res.summary                                         # one row per peak, all samples
```
From the notebook or the command, the same happens for every sample file ([[Quick Start]]).

## What happens

1. AcquireMP's fitted particles are read (`good` and `selected` only) and converted to mass with the calibration.
2. **Binding events** (positive mass) inside `mass_range` (default 40–1500 kDa) are histogrammed.
3. Peaks are **found** on a lightly smoothed histogram and **fitted** together as Gaussians on the unsmoothed one. Peaks with too few events or too small a share are dropped, and the rest refitted.
4. Each peak gets **notes**, and the sample gets **QC checks** (below).

Want to decide the peaks yourself? Use [[Manual ROIs and Overfitting]].

## Reading the report

[[/images/sample_report.png|alt=Sample report]]

- **Histogram:** binding events point up (blue) and unbinding events down (grey, mirrored). Masses and % come from binding events only. The grey band on the left is below the fitted range.
- **Peak labels** give mass and %. Orange labels have notes.
- **Mass peaks table:** *mass* is the fitted peak position. *± fit* is its uncertainty from the fit; the peak width is shown separately as **σ**. *Events* are the events under the Gaussian, and *%* is their share of all binding events in the fitted range. The shares don't add up to 100%: events between or below peaks belong to no peak, and the line under the table says how many do.
- **Quality control:** event counts, the landing rate, and the calibration used and its valid range.
- **Warnings:** everything worth checking (below). They are also saved in `warnings.txt`.

For a paper or report, give each peak's **mass ± σ and its number of events**, and name the calibrant and calibration file.

## Peak notes and QC warnings

| Note / warning | Meaning | What to do |
|---|---|---|
| *below / above calibrated range* | the mass is extrapolated from the calibration line | use a calibrant covering this range, or report it as extrapolated |
| *width hit the limit* | a broad smear, not one species; mass and % are approximate | fit it as an ROI with a background, or report it as heterogeneous |
| *cut off by lower/upper mass limit* | part of the peak lies outside `mass_range` | widen `mass_range` if the data allow |
| *Calibrant and sample differ in instrument / frame binning / …* | the calibration may not apply | calibrate with the same settings |
| *Calibrant measured N day(s) from the sample* | calibrations drift | calibrate on the same day |
| *Only N binding events* | positions and % are uncertain | measure longer or at higher concentration |

## Settings

All in `AnalysisSettings`. In the notebook they're in the *Advanced settings* cell; on the command line they're options ([[Command Line]]). Every run saves them to `settings_used.csv`.

| Setting | Default | Meaning |
|---|---|---|
| `mass_range` | (40, 1500) | kDa window for finding and fitting peaks |
| `bin_width` | 5 | histogram bin width (kDa) for fitting and plots |
| `smooth_bins` | 2 | smoothing used only to *find* peaks |
| `min_prominence` | 0.05 | a peak must stand out by this fraction of the highest bin |
| `min_counts`, `min_fraction` | 20, 0.03 | ignore peaks with fewer events, or a smaller share |
| `sigma_max` | 40 | maximum peak width σ (kDa) |
| `max_fit_error` | None | drop particles whose AcquireMP PSF fit error is above this (e.g. 0.2) |
| `background` | False | fit one broad Gaussian under the peaks |
| `min_events` | 500 | warn below this many binding events |
| `plot_max` | auto | right edge of the plots (kDa) |
| `rois`, `roi_background`, `roi_k_max`, `bootstrap` | – | manual ROI mode: [[Manual ROIs and Overfitting]] |

```python
analyze_sample("sample.mpr", cal, AnalysisSettings(bin_width=4, max_fit_error=0.2, mass_range=(30, 2000)))
```

## Comparing samples

`analyze_measurements.ipynb` (section 6) overlays the normalised mass distributions of all samples, which is useful for dilution series or before/after experiments. In code, every `SampleResult.events` has a `mass` column to plot as you like.
