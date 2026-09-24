# Contributing

## Development setup
```
git clone https://github.com/VBVerduijn/mprfile.git
cd mprfile
conda env create -f environment.yml
conda activate mpr
nbstripout --install          # once per clone: strips notebook outputs on commit
```
`nbstripout` matters: notebook outputs contain **measurement data** (sample names, results, sometimes operator names). `.gitattributes` applies the filter to every `.ipynb`. `.gitignore` also excludes `*.mpr`, `*.csv`, `*.tif`, `results*/` and `exports/`.

## Package layout

| Module | Contents |
|---|---|
| `mprfile/reader.py` | `MPRFile`: HDF5 access, movie decoding, ratiometric movie, events, metadata |
| `mprfile/calibration.py` | `calibrate`, `Calibration`, `CALIBRANTS`, acquisition comparison |
| `mprfile/peaks.py` | automatic histogram peak finding and Gaussian fitting |
| `mprfile/mixture.py` | ROI mixture models, BIC comparison, overfitting diagnostics, bootstrap |
| `mprfile/analysis.py` | `analyze`, `analyze_sample`, settings, results, file output |
| `mprfile/report.py` | PDF/PNG report pages |
| `mprfile/interactive.py` | `ROIFitter` (ipywidgets + ipympl) |
| `mprfile/cli.py` | `mpr-analyze` |
| `mprfile/demo.py` | simulated `.mpr` files |

## Testing without real data

`mprfile.demo.make_demo_files()` writes simulated files with a known truth: a ladder of n × 86 kDa, and a sample with species at 150/300/450 kDa plus a broad population at 70 kDa. A change should still recover these values:
```python
from mprfile.demo import make_demo_files
from mprfile import analyze
make_demo_files("demo_data")
res = analyze("demo_data/*.mpr", out=None)
res.summary.loc[:, ["mass_kDa", "percent"]]      # ≈ 70, 151, 300, 449 kDa
```
Also run both notebooks top to bottom (*Restart Kernel and Run All*). The project is tested with the oldest and newest allowed dependency versions and on Python 3.11 and 3.12.

## Updating this wiki

The wiki is a separate git repository (`mprfile.wiki.git`). The figures and the API reference are generated from the code and the demo data:
```
python tools/make_wiki_figures.py ../mprfile.wiki/images
python tools/make_api_md.py ../mprfile.wiki/API-Reference.md
```
The two ROI-tool screenshots (`roi_fitter_*.png`) are taken from a browser.

## Adding a calibrant
Add an entry to `CALIBRANTS` in `mprfile/calibration.py`: a name, the certified `masses`, the `aliases`, a `source`, and `unit_mass` for an oligomer ladder. Document it on the [[Calibration]] page.

## Versioning
`mprfile.__version__` and `pyproject.toml` follow *major.minor.patch*. Changes to output files or defaults bump the minor version.
