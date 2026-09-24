# mprfile

**Read and analyse Refeyn mass photometry `.mpr` files in Python, without the vendor software.**

`mprfile` opens the raw files written by Refeyn **AcquireMP**, calibrates contrast to mass with a calibrant measurement, finds and fits the mass peaks of your samples, and writes publication-ready reports. It also comes with an interactive tool to choose peaks yourself, with **statistics that warn you when you overfit**.

[[/images/sample_report.png|alt=Sample report: mass histogram with fitted peaks, peak table, quality control]]

*All figures in this wiki come from simulated demo data (`mprfile.demo`), not from real measurements.*

## Where to start

| I want to… | Go to |
|---|---|
| install it | [[Installation]] |
| get masses for my samples, no coding | [[Quick Start]] |
| understand contrast, ratiometric imaging and calibration | [[Mass Photometry Basics]] |
| check or reuse a calibration | [[Calibration]] |
| understand the results and change the analysis | [[Analysing Samples]] |
| choose the number of peaks myself, safely | [[Manual ROIs and Overfitting]] and [[Interactive ROI Tool]] |
| run everything from a terminal | [[Command Line]] |
| use the functions in my own scripts | [[API Reference]] |
| know what's inside an `.mpr` file | [[The MPR File Format]] |
| fix a problem | [[FAQ and Troubleshooting]] |
| contribute | [[Contributing]] |

## Features at a glance

- **Reads everything** in an `.mpr` file: the raw movie (decoded and checked against the stored keyframes), the ratiometric movie, AcquireMP's fitted particles, frame-quality scores, instrument settings and sample metadata.
- **Automatic calibration** with MassFerence P1 (or any calibrant masses). Peaks are matched automatically, and the calibration checks itself: residuals, linearity, extra ladder peaks as an independent test, and a warning for a wrong calibrant.
- **Sample analysis**: mass histograms, Gaussian peak fits, per-peak notes (outside the calibrated range, too broad, cut off), QC checks (instrument, settings and measurement day must match the calibrant), PDF/PNG reports and CSV tables.
- **Manual regions of interest (ROIs)**: maximum-likelihood mixture fits on the individual particle masses, with a **BIC model comparison, resolution checks and bootstrap stability**, so you know when an extra peak is real.
- **Three ways to use it**: a no-code notebook (*Run All*), a command (`mpr-analyze`), and a documented Python API.
- **Reproducible**: every manual choice is saved (`rois.json`) and can be re-run with one line.

> **Disclaimer:** mprfile is an independent, unofficial project. It is not affiliated with, endorsed by or supported by Refeyn Ltd. "Refeyn", "AcquireMP", "DiscoverMP" and "MassFerence" are trademarks of their respective owners. It contains no Refeyn code; the file reader was written by inspecting output files with standard HDF5 tools, for interoperability. Check important results against the official software.
