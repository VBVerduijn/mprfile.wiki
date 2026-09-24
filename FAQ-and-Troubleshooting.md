# FAQ and troubleshooting

### `RuntimeError: 'widget' is not a recognised backend name`
`ipympl` isn't installed in the environment the notebook runs in. Run:
```
conda activate mpr
conda install -c conda-forge "ipympl>=0.9.3,<1"
```
Then close JupyterLab completely and start it again; restarting only the kernel isn't enough. Current notebooks catch this error and fall back to typed ROI limits.

### The plot of the ROI tool doesn't react to dragging
The same cause: the plot is a static image instead of an interactive canvas. Make sure `%matplotlib widget` ran without error, and that the notebook's kernel is the `mpr` environment (top right in JupyterLab).

### `Could not tell which file is the calibrant`
No file name or sample name contained *ladder*, *calib*, *massference*, *mpf* or *standard*, or more than one did. Name it explicitly: `CALIBRANT_FILE = "my_calibrant.mpr"` in the notebook, or `-c my_calibrant.mpr` on the command line.

### `Could not match the calibrant peaks to … masses`
The masses don't fit the peaks found. Check the calibrant name and masses, and look at the calibrant histogram (`calibration_report.png`). If the calibrant had few events, measure longer.

### The calibration warns *strong peak(s) … are not assigned*
The masses you gave leave real peaks unexplained: probably the wrong calibrant. See [[Calibration]].

### *Calibrant and sample differ in …* / *measured N days from the sample*
The calibration was made with other settings or on another day. Masses can be off by a few percent. Calibrate on the same day with the same settings.

### A peak is marked *width hit the limit* or *much broader than one species*
It's a heterogeneous population, not one complex. Report it as such, or fit it as an ROI with a background ([[Manual ROIs and Overfitting]]).

### The percentages don't add up to 100%
They're shares of *all* binding events in the fitted range. Events between peaks, and in populations too small to count as a peak, belong to no peak. The report states how many belong to fitted peaks.

### My numbers differ slightly from DiscoverMP
Expected at the level of a few kDa. mprfile uses AcquireMP's particles, but its own calibration fit, peak detection and Gaussian fits (on the events, with background in ROI mode). DiscoverMP's exact algorithms aren't public. Differences beyond the peak's ± fit or the calibration residuals are worth a closer look.

### Can I use files from other AcquireMP versions?
The reader was built from AcquireMP 2025.1.2 files. If a newer file fails, `MPRFile(path).h5` still gives low-level access through h5py. Please open an issue with the error message; attach the file only if you're allowed to share it.

### `conda env create` is very slow or fails
Use Miniforge (conda-forge only). The environment file sets `nodefaults` to avoid mixing channels. `conda env update -f environment.yml --prune` fixes an existing env.

### Where are my results?
In the output folder: `results` next to the data by default, or the `-o` / `OUTPUT_FOLDER` you chose. See [[Quick Start]] for the layout.
