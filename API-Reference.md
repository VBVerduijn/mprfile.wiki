# API reference

*Generated from the docstrings of mprfile 0.4.0 by `tools/make_api_md.py`. Everything listed under "Reading files", "Calibration" and "Analysis" can be imported directly: `from mprfile import MPRFile, calibrate, analyze, ...`.*

**Contents**

- **Reading files** (`mprfile.reader`): `MPRFile`, `load_events`
- **Calibration** (`mprfile.calibration`): `calibrate`, `Calibration`, `CALIBRANTS`, `get_calibrant`
- **Analysis** (`mprfile.analysis`): `analyze`, `analyze_sample`, `AnalysisSettings`, `SampleResult`, `BatchResult`, `find_calibrant_file`, `write_sample`, `update_summary`
- **Manual ROIs and model comparison** (`mprfile.mixture`): `fit_roi`, `fit_rois`, `bootstrap_roi`, `ROIResult`, `fit_mixture`, `compare_models`, `MixtureFit`, `evidence_label`, `ashman_d`
- **Interactive tool** (`mprfile.interactive`): `ROIFitter`
- **Automatic peak finding** (`mprfile.peaks`): `fit_peaks`, `PeakFit`
- **Reports** (`mprfile.report`): `plot_calibration`, `plot_sample`, `write_reports`
- **Demo data** (`mprfile.demo`): `make_demo_files`, `write_demo_mpr`

---

## Reading files

*Module `mprfile.reader`:* low-level access to Refeyn mass-photometry .mpr files (AcquireMP).

### `MPRFile` <sub>(class)</sub>
`mprfile.MPRFile`


```python
MPRFile(path: str | os.PathLike)
```
Read-only access to a Refeyn .mpr file.


| Member | Description |
|---|---|
| `.analysis_params` *(property)* | Parameters AcquireMP used for its particle analysis (n_avg, thresholds, PSF model). |
| `autofocus_image() -> np.ndarray` | Image from the autofocus camera saved with the measurement. |
| `.camera` *(property)* | Acquisition camera settings: frame rate, frame/pixel binning, exposure, image size. |
| `close()` | Close the underlying HDF5 file (also done by the `with` block). |
| `events(only_good: bool = True, calibration=None) -> dict[str, np.ndarray]` | Fitted landing/unbinding events from AcquireMP's analysis. Keys: contrast, x, y (px), frame, time (s), fit_error, residual_error, nn_distance (px), id, good, selected (+ mass if a calibration is given or stored in the file). |
| `events_df(**kw)` | events() as a pandas DataFrame. |
| `export_events_csv(path: str, **kw) -> str` | Write events() to a CSV file; keyword arguments go to events() (e.g. calibration=cal). |
| `export_movie_tiff(path: str, ratiometric: bool = False, **kw) -> str` | Write the raw (uint16) or ratiometric (float32) movie as a multi-page TIFF for ImageJ/Fiji. Requires `tifffile`. |
| `frame(i: int) -> np.ndarray` | Single decoded frame (random access via keyframes). |
| `.frame_rate` *(property)* | Effective rate of the stored (binned) frames, in Hz. |
| `.frame_shape` *(property)* | (ny, nx) of one frame in pixels. |
| `frames(start: int = 0, stop: int \| None = None, cache: bool = True) -> np.ndarray` | Decoded raw movie frames[start:stop] as uint16 (n, ny, nx). The full movie is ~n*ny*nx*2 bytes (≈50 MB for a typical 1-minute file). |
| `gaussian_fits() -> list[dict]` | Gaussian peaks fitted in the GUI histogram, sorted by position (contrast units unless the histogram was in mass mode, see display/histogram/xAxisMode). |
| `histogram(bin_width: float = 0.0002, key: str = contrast, events: dict \| None = None, range: tuple[float, float] \| None = None)` | Histogram of event contrasts (or masses with key='mass'). Returns (counts, bin_edges). |
| `.instrument` *(property)* | Instrument name and device serial numbers. |
| `metadata(group: str = /) -> Any` | Full metadata tree (or a sub-tree, e.g. 'movie/configuration') as nested dicts/lists. Large arrays (movie, events, scores) are included as numpy arrays only if you ask for their group explicitly. |
| `.n_frames` *(property)* | Number of stored (binned) frames. |
| `ratiometric(n_avg: int \| None = None, acquiremp_sign: bool = True) -> np.ndarray` | Sliding ratiometric contrast movie, same shape as the raw movie:     r[i] = mean(F[i : i+n]) / mean(F[i-n : i]) - 1 so r[i] shows what changed at raw frame i — the same frame index AcquireMP stores in events()['frame']. The first n and last n-1 frames are NaN. |
| `.sample_info` *(property)* | Sample name, buffer, pH, operator, comments and timestamp as entered in AcquireMP. |
| `scores() -> dict[str, np.ndarray]` | Per-frame quality scores (brightness, sharpness, saturation, ...). |
| `summary() -> str` | One-paragraph human-readable overview of the file. |
| `times(relative: bool = True) -> np.ndarray` | Time of each stored frame in seconds (mean of its sub-exposures). |
| `verify() -> bool` | Check the decoded movie against every stored keyframe. |


### `load_events()`
```python
mprfile.load_events(path: str, **kw) -> dict[str, np.ndarray]
```
One-liner: events of a .mpr file.

---

## Calibration

*Module `mprfile.calibration`:* contrast-to-mass calibration from a calibrant measurement.

### `calibrate()`
```python
mprfile.calibration.calibrate(source, calibrant=MassFerence P1, *, contrast_range=(0.0008, 0.05), bin_width: float = 0.0001, tolerance: float = 0.08, max_fit_error: float | None = None, min_peak_counts: int = 100) -> Calibration
```
Build a Calibration from a calibrant .mpr file (path or open MPRFile).

calibrant: a name from CALIBRANTS (e.g. "MassFerence P1") or a list of masses in kDa.
contrast_range: |contrast| window searched for binding peaks.
tolerance: max relative mismatch when assigning peaks to known masses (0.08 = 8%).
max_fit_error: optionally drop events with AcquireMP fit_error above this value.

### `Calibration` <sub>(dataclass)</sub>
`mprfile.calibration.Calibration`

```python
Calibration(
    slope: float,
    intercept: float = 0.0,
    unit: str = 'kDa',
    r2: float | None = None,
    calibrant: str | None = None,
    peaks: pd.DataFrame | None = None,
    validation: pd.DataFrame | None = None,
    source: dict,
    warnings: list[str],
    peakfit: PeakFit | None = None
)
```
Linear calibration  mass = slope · contrast + intercept  (masses in kDa).


| Member | Description |
|---|---|
| `fit(contrasts, masses, unit: str = kDa, **kw) -> "Calibration"` | Least-squares line through known (contrast, mass) pairs. |
| `inverse(mass)` | Contrast corresponding to a mass (the inverse calibration). |
| `load(path) -> "Calibration"` | Load a calibration saved with save() (a calibration.json from the results folder). |
| `.mass_range` *(property)* | Mass range supported by calibrant peaks (fitted + validated ladder peaks). |
| `report() -> str` | Text report: formula, calibrant peaks with residuals, ladder check, range, warnings. |
| `.resolution_kDa` *(property)* | Typical width (σ, kDa) of a single species: median width of the calibrant peaks. Used to flag fitted components that are implausibly narrow. |
| `save(path) -> str` | Save as JSON (formula, peaks, source file and settings) for reuse with later samples. |
| `to_dict() -> dict` | Plain-dict form of the calibration (what save() writes). |


### `CALIBRANTS`
`mprfile.calibration.CALIBRANTS` — constant.
```python
'MassFerence P1': masses [86.0, 172.0, 258.0, 344.0] kDa  (Refeyn MassFerence P1 product datasheet (July 2025): 86, 172, 258, 344 kDa)
```

### `get_calibrant()`
```python
mprfile.calibration.get_calibrant(name_or_masses) -> tuple[str, list[float], float | None]
```
Resolve a calibrant name (case-insensitive, aliases allowed) or a list of
masses in kDa. Returns (name, masses, unit_mass).

---

## Analysis

*Module `mprfile.analysis`:* from .mpr files to masses, peak tables and reports.

### `analyze()`
```python
mprfile.analysis.analyze(samples=None, *, calibrant_file=None, calibrant=MassFerence P1, calibration: Calibration | str | None = None, out=results, settings: AnalysisSettings | None = None, reports: bool = True, verbose: bool = True) -> BatchResult
```
Calibrate once and analyse all samples, writing everything to `out`.

samples:        files, folders or wildcards (default: all *.mpr in the current folder).
calibrant_file: the calibrant measurement; if None it is picked automatically from the
                files (name contains 'ladder', 'calib', ...), unless `calibration` is given.
calibrant:      calibrant name (e.g. "MassFerence P1") or list of masses in kDa.
calibration:    an existing Calibration or a saved calibration .json (skips calibrant).
out:            output folder (None = don't write files).

### `analyze_sample()`
```python
mprfile.analysis.analyze_sample(path, calibration: Calibration, settings: AnalysisSettings | None = None) -> SampleResult
```
Convert one sample's events to mass and fit its mass peaks.

### `AnalysisSettings` <sub>(dataclass)</sub>
`mprfile.analysis.AnalysisSettings`

```python
AnalysisSettings(
    mass_range: tuple[float, float] = (40.0, 1500.0),
    bin_width: float = 5.0,
    smooth_bins: float = 2.0,
    min_prominence: float = 0.05,
    min_counts: int = 20,
    min_fraction: float = 0.03,
    sigma_max: float = 40.0,
    max_fit_error: float | None = None,
    background: bool = False,
    min_events: int = 500,
    plot_max: float | None = None,
    rois: list | None = None,
    roi_background: bool = True,
    roi_k_max: int = 4,
    bootstrap: int = 0
)
```
Settings for the sample analysis. Defaults suit a Refeyn TwoMP with MassFerence P1.

mass_range      (kDa) window in which peaks are searched and fitted. The lower limit
                keeps the fit away from the noise near zero mass.
bin_width       (kDa) histogram bin width for fitting and plots.
smooth_bins     smoothing (in bins) used only to *find* peaks, not for the fit.
min_prominence  a peak must stand out by this fraction of the highest bin.
min_counts      peaks with fewer fitted events are ignored.
min_fraction    peaks with a smaller share of events in mass_range are ignored.
sigma_max       (kDa) upper limit on a peak's width.
max_fit_error   drop events whose AcquireMP PSF-fit error exceeds this (None = keep all
                events AcquireMP marked good).
background      fit one extra broad Gaussian under the peaks (for smeared samples).
min_events      warn when a sample has fewer binding events than this.
plot_max        (kDa) right edge of the histogram plot; None = automatic.

Manual ROI mode (replaces the automatic peak search when `rois` is set):
rois            list of (lo, hi, k): fit k Gaussians to the binding events in lo–hi kDa,
                e.g. [(400, 620, 2), (40, 160, 1)]. Every ROI is also fitted with
                1..roi_k_max Gaussians and compared by BIC; overfitting is flagged.
roi_background  include a flat background in each ROI (recommended).
roi_k_max       largest number of Gaussians tried for the model comparison.
bootstrap       number of bootstrap refits per ROI for stability checks (0 = off; ~100).


### `SampleResult` <sub>(dataclass)</sub>
`mprfile.analysis.SampleResult`

```python
SampleResult(
    file: str,
    info: dict,
    events: pd.DataFrame,
    peaks: pd.DataFrame,
    fit: PeakFit,
    qc: dict,
    warnings: list[str],
    calibration: Calibration,
    settings: AnalysisSettings,
    rois: list[ROIResult] | None = None
)
```
SampleResult(file: 'str', info: 'dict', events: 'pd.DataFrame', peaks: 'pd.DataFrame', fit: 'PeakFit', qc: 'dict', warnings: 'list[str]', calibration: 'Calibration', settings: 'AnalysisSettings', rois: 'list[ROIResult] | None' = None)


| Member | Description |
|---|---|
| `.mode` *(property)* | 'automatic' or 'manual ROIs'. |
| `.name` *(property)* | File name without extension; used as the results sub-folder name. |
| `summary_rows() -> pd.DataFrame` | This sample's rows for summary.csv (one per peak, with sample/file/date columns). |


### `BatchResult` <sub>(dataclass)</sub>
`mprfile.analysis.BatchResult`

```python
BatchResult(
    calibration: Calibration,
    samples: list[SampleResult],
    out: str | None = None
)
```
BatchResult(calibration: 'Calibration', samples: 'list[SampleResult]' = <factory>, out: 'str | None' = None)


| Member | Description |
|---|---|
| `.summary` *(property)* | One row per peak for all samples (what summary.csv contains). |


### `find_calibrant_file()`
```python
mprfile.analysis.find_calibrant_file(files) -> str | None
```
Pick the calibrant among files: flagged as calibrant in AcquireMP, or with a
sample/file name containing ladder/calib/massference/mpf/standard.

### `write_sample()`
```python
mprfile.analysis.write_sample(r: SampleResult, out, reports: bool = True) -> Path
```
Write one sample's CSVs (and report) to out/<sample>/.

### `update_summary()`
```python
mprfile.analysis.update_summary(r: SampleResult, out) -> None
```
Replace this sample's rows in out/summary.csv (or create it).

---

## Manual ROIs and model comparison

*Module `mprfile.mixture`:* Gaussian-mixture fits in user-defined regions (ROIs), with model
comparison and overfitting diagnostics.

### `fit_roi()`
```python
mprfile.mixture.fit_roi(values, lo: float, hi: float, k: int, *, resolution: float | None = None, k_max: int = 4, background: bool = True, min_events: int = 20, min_weight: float = 0.05, sigma_min: float | None = None, seed: int = 0, models: pd.DataFrame | None = None) -> ROIResult
```
Fit k Gaussians in [lo, hi], compare with k = 1..k_max and diagnose overfitting.

resolution: typical width (σ, kDa) of a single species on this instrument, e.g. the
            calibrant peak width (Calibration.resolution_kDa). Enables the width checks.
background: include a flat background in the ROI. Recommended: without it, the
            continuum of events between peaks tends to be 'explained' by extra broad
            Gaussians, which BIC then rewards.

### `fit_rois()`
```python
mprfile.mixture.fit_rois(values, rois, *, resolution=None, k_max: int = 4, bootstrap: int = 0, **kw) -> list[ROIResult]
```
Fit several ROIs given as (lo, hi, k) tuples.

### `bootstrap_roi()`
```python
mprfile.mixture.bootstrap_roi(values, res: ROIResult, n_boot: int = 100, seed: int = 1, resolution: float | None = None) -> pd.DataFrame
```
Resample the events with replacement and refit; unstable components are flagged in
res.warnings. Returns per-component SDs of mass and weight.

### `ROIResult` <sub>(dataclass)</sub>
`mprfile.mixture.ROIResult`

```python
ROIResult(
    lo: float,
    hi: float,
    k: int,
    fit: MixtureFit,
    models: pd.DataFrame,
    warnings: list[str],
    bootstrap: pd.DataFrame | None = None,
    bic_best_k: int | None = None,
    background: bool = True
)
```
ROIResult(lo: 'float', hi: 'float', k: 'int', fit: 'MixtureFit', models: 'pd.DataFrame', warnings: 'list[str]' = <factory>, bootstrap: 'pd.DataFrame | None' = None, bic_best_k: 'int | None' = None, background: 'bool' = True)


| Member | Description |
|---|---|
| `components(n_total: int \| None = None) -> pd.DataFrame` | Component table with the ROI label, and percentages relative to n_total events if given. |
| `.label` *(property)* | 'lo–hi kDa'. |
| `model_summary() -> str` | One-line verdict: chosen k, BIC-preferred k and the evidence (ΔBIC). |
| `.risk` *(property)* | 'low', 'moderate' or 'high' risk that the chosen k over- (or under-)fits. |
| `spec() -> tuple` | (lo, hi, k): the ROI definition to reproduce this fit via AnalysisSettings(rois=[...]). |


### `fit_mixture()`
```python
mprfile.mixture.fit_mixture(values, lo: float, hi: float, k: int, *, background: bool = False, sigma_min: float = 2.0, n_starts: int = 6, seed: int = 0, errors: bool = True) -> MixtureFit
```
Maximum-likelihood fit of k truncated Gaussians (+ optional flat background) to the
values inside [lo, hi]. sigma_min (kDa) prevents the degenerate zero-width solutions
every mixture likelihood has.

### `compare_models()`
```python
mprfile.mixture.compare_models(values, lo, hi, k_max: int = 5, *, background: bool = False, sigma_min: float = 2.0, seed: int = 0)
```
Fit k = 1..k_max in the same ROI. Returns (table, fits).

### `MixtureFit` <sub>(dataclass)</sub>
`mprfile.mixture.MixtureFit`

```python
MixtureFit(
    lo: float,
    hi: float,
    k: int,
    n: int,
    weights: np.ndarray,
    mu: np.ndarray,
    sigma: np.ndarray,
    loglik: float,
    converged: bool,
    mu_err: np.ndarray | None = None,
    sigma_err: np.ndarray | None = None,
    weight_err: np.ndarray | None = None,
    sigma_at_bound: np.ndarray | None = None,
    background_weight: float = 0.0,
    sigma_at_max: np.ndarray | None = None,
    has_background: bool = False
)
```
MixtureFit(lo: 'float', hi: 'float', k: 'int', n: 'int', weights: 'np.ndarray', mu: 'np.ndarray', sigma: 'np.ndarray', loglik: 'float', converged: 'bool', mu_err: 'np.ndarray | None' = None, sigma_err: 'np.ndarray | None' = None, weight_err: 'np.ndarray | None' = None, sigma_at_bound: 'np.ndarray | None' = None, background_weight: 'float' = 0.0, sigma_at_max: 'np.ndarray | None' = None, has_background: 'bool' = False)


| Member | Description |
|---|---|
| `.aic` *(property)* | Akaike information criterion, 2p − 2 ln L. |
| `.background_share` *(property)* | Share of the ROI's events assigned to the flat background. |
| `.bic` *(property)* | Bayesian information criterion, p ln n − 2 ln L (lower is better). |
| `.counts` *(property)* | Expected number of events per component (inside the ROI). |
| `density(x, bin_width: float = 1.0, per_component: bool = False)` | Fitted curve in *events per bin* for a histogram with this bin width. |
| `.n_params` *(property)* | Number of free parameters: 3k − 1 (+1 with a flat background). |
| `table() -> pd.DataFrame` | Fitted components: mass, ± error, σ, share of the ROI's events, events. |
| `.weights_in_roi` *(property)* | Share of the events *inside the ROI* belonging to each Gaussian (the fitted weights refer to the untruncated Gaussians; the background takes the rest). |


### `evidence_label()`
```python
mprfile.mixture.evidence_label(dbic: float) -> str
```


### `ashman_d()`
```python
mprfile.mixture.ashman_d(mu1, s1, mu2, s2) -> float
```
Ashman's D: separation of two Gaussians in units of their widths.
D > 2 is needed for two components to be cleanly separable.

---

## Interactive tool

*Module `mprfile.interactive`:* choose regions (ROIs) and the number of Gaussians by hand, with
live statistics that warn about overfitting.

### `ROIFitter` <sub>(class)</sub>
`mprfile.interactive.ROIFitter`


```python
ROIFitter(source, *, k_max: int = 4, background: bool = True, bin_width: float | None = None, plot_max: float | None = None, out=None)
```
Interactive ROI / Gaussian-count selection with overfitting statistics.

source:   a BatchResult (dropdown over its samples) or a single SampleResult.
k_max:    largest number of Gaussians in the model comparison.
background: flat background term in each ROI (recommended).


| Member | Description |
|---|---|
| `add_roi(lo: float, hi: float, k: int \| None = None)` | Add an ROI; k=None uses the BIC-preferred number of Gaussians. |
| `.bin_width` *(property)* | Histogram bin width used for display (kDa). |
| `bootstrap(n: int = 100)` | Bootstrap stability check for every ROI of the current sample. |
| `remove_roi(i: int)` | Delete ROI number i (0-based, ROIs are sorted by mass). |
| `.resolution` *(property)* | Single-species width σ (kDa) from the calibration, used by the checks. |
| `result() -> SampleResult` | The current sample re-analysed with the chosen ROIs (reuses the fits). |
| `.rois` *(property)* | ROIs (ROIResult objects) of the currently shown sample. |
| `.sample` *(property)* | The currently shown sample. |
| `save(out=None)` | Write the ROI analysis of the current sample (report, CSVs, rois.json). |
| `set_k(i: int, k: int)` | Change the number of Gaussians of ROI i and refit (reuses the model comparison). |
| `settings() -> AnalysisSettings` | AnalysisSettings reproducing the current ROI choice for this sample. |
| `show()` | Display the tool (same as leaving `fitter` as the last line of a cell). |


---

## Automatic peak finding

*Module `mprfile.peaks`:* histogram peak detection and Gaussian-mixture fitting.

### `fit_peaks()`
```python
mprfile.peaks.fit_peaks(values, lo: float, hi: float, bin_width: float, *, smooth_bins: float = 2.0, min_prominence: float = 0.04, min_counts: int = 20, min_fraction: float = 0.02, sigma_guess: float | None = None, sigma_max: float | None = None, max_shift_bins: float = 4.0, background: bool = False, max_peaks: int = 12, detect_pad_bins: int = 10) -> PeakFit
```
Find and fit Gaussian peaks in `values` within [lo, hi].

min_prominence: peak must stand out by this fraction of the tallest (smoothed) bin.
min_counts / min_fraction: peaks with fewer events, or a smaller share of all
    values in range, are dropped after fitting.
sigma_guess / sigma_max: starting width and upper limit (default 3 and 15 bins).
max_shift_bins: how far a fitted centre may move from the detected maximum.
background: add one broad Gaussian that absorbs unresolved events between peaks.
detect_pad_bins: peak *detection* also looks this many bins below `lo`, so a peak just
    inside the lower limit is still recognised (the fit itself stays within [lo, hi]).

### `PeakFit` <sub>(dataclass)</sub>
`mprfile.peaks.PeakFit`

```python
PeakFit(
    peaks: pd.DataFrame,
    edges: np.ndarray,
    counts: np.ndarray,
    params: np.ndarray,
    background: np.ndarray | None = None,
    n_total: int = 0,
    notes: list[str]
)
```
Result of fit_peaks().

peaks: one row per peak — position, position_err, sigma, counts (events under
       the Gaussian), fraction (counts / all values in the fitted range).
edges, counts: the histogram that was fitted.
params: flat Gaussian parameters [amplitude, mu, sigma, ...] (background first
        if background=True), usable with multi_gauss(x, *params).


| Member | Description |
|---|---|
| `.bin_width` *(property)* | Histogram bin width. |
| `.centers` *(property)* | Histogram bin centres. |
| `curve(x)` | Total fitted curve (all peaks + background), in counts per bin. |
| `peak_curves(x)` | List of individual peak curves (without background). |


---

## Reports

*Module `mprfile.report`:* one-page PDF/PNG reports for the calibration and each sample.

### `plot_calibration()`
```python
mprfile.report.plot_calibration(cal)
```


### `plot_sample()`
```python
mprfile.report.plot_sample(r)
```


### `write_reports()`
```python
mprfile.report.write_reports(res, out) -> None
```


---

## Demo data

*Module `mprfile.demo`:* realistic *simulated* .mpr files, for trying the package without data,
for the documentation and for tests.

### `make_demo_files()`
```python
mprfile.demo.make_demo_files(folder=demo_data, seed: int = 7) -> tuple[str, str]
```
Write demo_ladder.mpr and demo_sample.mpr to `folder` and return their paths.

### `write_demo_mpr()`
```python
mprfile.demo.write_demo_mpr(path, masses_bind, masses_unbind, *, sample: str, comments: str, seed: int = 0, n_frames: int = 500, shape=(48, 120), is_calibrant: bool = False, timestamp: str = 2026_01_01-12_00_00) -> str
```


---

## Command line

`mpr-analyze` (module `mprfile.cli`). Full option list:

```
usage: mpr-analyze [-h] [-c CALIBRANT_FILE] [-k CALIBRANT]
                   [--calibration CALIBRATION] [-o OUT] [--no-reports] [-q]
                   [--mass-range MIN MAX] [--bin-width BIN_WIDTH]
                   [--min-fraction MIN_FRACTION] [--min-counts MIN_COUNTS]
                   [--min-prominence MIN_PROMINENCE] [--sigma-max SIGMA_MAX]
                   [--max-fit-error MAX_FIT_ERROR] [--background]
                   [--plot-max PLOT_MAX] [--roi LO HI K]
                   [--bootstrap BOOTSTRAP] [--no-roi-background] [--version]
                   [samples ...]

Calibrate with a calibrant measurement and determine masses in Refeyn .mpr
sample files. Writes per-sample reports (PDF/PNG), peak tables and event lists
(CSV) and a summary.csv.

positional arguments:
  samples               sample files, folders or wildcards (default:
                        ['*.mpr'])

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit

calibration:
  -c CALIBRANT_FILE, --calibrant-file CALIBRANT_FILE
                        calibrant .mpr file (default: auto-detect a file whose
                        name contains ladder/calib/massference/mpf/standard)
                        (default: None)
  -k CALIBRANT, --calibrant CALIBRANT
                        calibrant name (MassFerence P1) or masses in kDa, e.g.
                        '66,132,480' (default: MassFerence P1)
  --calibration CALIBRATION
                        reuse a saved calibration.json instead of a calibrant
                        file (default: None)

output:
  -o OUT, --out OUT     output folder (default: results)
  --no-reports          skip PDF/PNG reports (CSV only) (default: False)
  -q, --quiet

expert settings:
  --mass-range MIN MAX  kDa window for peak fitting (default: (40.0, 1500.0))
  --bin-width BIN_WIDTH
                        histogram bin width (kDa) (default: 5.0)
  --min-fraction MIN_FRACTION
                        ignore peaks with a smaller share of events (default:
                        0.03)
  --min-counts MIN_COUNTS
                        ignore peaks with fewer events (default: 20)
  --min-prominence MIN_PROMINENCE
                        peak detection threshold (fraction of highest bin)
                        (default: 0.05)
  --sigma-max SIGMA_MAX
                        max peak width σ (kDa) (default: 40.0)
  --max-fit-error MAX_FIT_ERROR
                        drop events with AcquireMP PSF fit error above this
                        (default: None)
  --background          fit a broad background under the peaks (default:
                        False)
  --plot-max PLOT_MAX   right edge of the histogram (kDa) (default: None)

manual ROI mode (replaces the automatic peak search):
  --roi LO HI K         fit K Gaussians between LO and HI kDa; repeat for
                        several ROIs. Each ROI is also fitted with 1..4
                        Gaussians and compared by BIC to flag overfitting
                        (default: None)
  --bootstrap BOOTSTRAP
                        bootstrap refits per ROI (stability check) (default:
                        0)
  --no-roi-background   no flat background in ROIs (default: False)
```
