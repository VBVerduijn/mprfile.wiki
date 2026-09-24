# Command line: `mpr-analyze`

Available in the `mpr` conda environment (Miniforge/Anaconda Prompt on Windows, a terminal elsewhere). It does the same as `analyze_measurements.ipynb`.

## Common uses

```
mpr-analyze
```
Analyses all `*.mpr` in the current folder. The calibrant is detected by name (*ladder*, *calib*, *massference*, *mpf*, *standard*) and the results go to `results\`.

```
mpr-analyze data\*.mpr -c data\002_Ladder.mpr -o results_2026-09-10
```
Uses an explicit calibrant file and output folder. Wildcards work on Windows too.

```
mpr-analyze new\*.mpr --calibration results\calibration\calibration.json
```
Reuses a saved calibration.

```
mpr-analyze -k "66,132,480" -c my_standard.mpr samples\*.mpr
```
Uses another calibrant, given by its masses in kDa.

```
mpr-analyze --mass-range 30 2000 --bin-width 4 --max-fit-error 0.2
```
Changes the analysis settings ([[Analysing Samples]]).

```
mpr-analyze --roi 100 200 1 --roi 230 560 2 --bootstrap 100
```
Manual ROI mode with model comparison and bootstrap ([[Manual ROIs and Overfitting]]).

```
mpr-analyze --no-reports -q
```
CSV files only, no PDF/PNG reports, and no console output.

Exit code 0 means success and 1 means an error. The message explains the problem, e.g. that no calibrant could be identified.

## All options

| Option | Default | Meaning |
|---|---|---|
| `samples …` | `*.mpr` | sample files, folders or wildcards |
| `-c, --calibrant-file` | auto-detect | the calibrant measurement |
| `-k, --calibrant` | MassFerence P1 | calibrant name, or masses in kDa (`"86,172,258,344"`) |
| `--calibration` | – | reuse a saved `calibration.json` instead of a calibrant file |
| `-o, --out` | results | output folder |
| `--no-reports` | off | skip PDF/PNG reports |
| `-q, --quiet` | off | no console output |
| `--mass-range MIN MAX` | 40 1500 | kDa window for peak fitting |
| `--bin-width` | 5 | histogram bin width (kDa) |
| `--min-fraction` | 0.03 | ignore peaks with a smaller share of events |
| `--min-counts` | 20 | ignore peaks with fewer events |
| `--min-prominence` | 0.05 | peak detection threshold (fraction of the highest bin) |
| `--sigma-max` | 40 | maximum peak width σ (kDa) |
| `--max-fit-error` | – | drop particles with a larger AcquireMP PSF fit error |
| `--background` | off | fit a broad background under the peaks |
| `--plot-max` | auto | right edge of the plots (kDa) |
| `--roi LO HI K` | – | manual ROI: fit K Gaussians in LO–HI kDa (repeat the option for several ROIs) |
| `--bootstrap N` | 0 | bootstrap refits per ROI |
| `--no-roi-background` | off | no flat background in the ROIs |
| `--version` | | print the version |

The full `--help` text is in the [[API Reference]].

## Batch scripts

For a routine analysis, put the command in a `.bat` file (Windows) next to the data:
```bat
call conda activate mpr
mpr-analyze *.mpr -o results
pause
```
