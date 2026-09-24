# Interactive ROI tool

`ROIFitter` is a point-and-click front end for [[Manual ROIs and Overfitting]]: draw regions on the mass histogram, choose the number of Gaussians, and see the fits, residuals, model comparison and warnings update immediately.

[[/images/roi_fitter_full.png|alt=The ROI tool: histogram with two ROIs, residual panel and controls]]

## Starting it

It's the last section of `analyze_measurements.ipynb`. In your own notebook:
```python
%matplotlib widget
from mprfile import analyze
from mprfile.interactive import ROIFitter

results = analyze(out="results")      # or analyze_sample(...) for one file
fitter = ROIFitter(results)           # dropdown to switch between samples
fitter
```
`%matplotlib widget` makes the plot interactive. It needs **ipympl** (in the conda env), and **JupyterLab must be restarted** after ipympl is installed. Without it, the tool still works: type the ROI limits instead of drawing them. See [[FAQ and Troubleshooting]].

## Using it

1. **Drag horizontally across the histogram** to draw an ROI. The *Gaussians* dropdown next to *Add ROI* decides how many are fitted: **BIC best** (recommended) or a number. You can also type *from*/*to* and click **Add ROI**.
2. Each ROI appears as a row:
   - **Gaussians:** change the number and it refits in under a second, because the model comparison is reused.
   - **use BIC best (k=…)** jumps to the statistically preferred number.
   - **✕** removes the ROI.
3. The plot shows the ROI (shaded), each component (grey), the background (dotted) and the total fit (orange). Its label gives the risk: **low risk** in green, **HIGH RISK** in orange.
4. The **residual panel** shows (data − fit)/√fit per bin. Bars beyond ±2σ are orange. A block of orange bars means a species the model misses (underfitting).
5. Below the controls, each ROI has a panel with the fitted components, a collapsible **model comparison** (log L, AIC, BIC, ΔBIC, evidence) and the **checks**:

[[/images/roi_fitter_stats.png|alt=Statistics panel: low-risk ROI and a HIGH-RISK ROI with overfitting warnings]]

6. **Bootstrap check (100×)** refits 100 resampled data sets per ROI (10–30 s) and adds the bootstrap SD to the table. Unstable components get a warning.
7. **Save** writes the ROI analysis like the automatic one: `report.pdf/.png`, `peaks.csv`, `rois.json`, `roi_model_comparison.csv`, `warnings.txt`. It also replaces this sample's rows in `summary.csv`.
8. The line under the tool reproduces your choice:
   ```
   AnalysisSettings(rois=[(100.0, 200.0, 1), (230.0, 560.0, 2)])
   mpr-analyze --roi 100 200 1 --roi 230 560 2
   ```

## Scripting the same actions

Everything the buttons do is available as methods, which is handy for checking someone else's choice or for automation:
```python
fitter.add_roi(230, 560)          # k=None -> BIC-preferred
fitter.add_roi(100, 200, k=1)
fitter.set_k(1, 4)                # ROIs are sorted by mass: index 1 = 230–560 kDa
fitter.bootstrap(100)
fitter.settings()                 # AnalysisSettings with these ROIs, for analyze()
fitter.result()                   # a SampleResult with the ROI analysis
fitter.save("results")
```
All methods: [[API Reference]] → `ROIFitter`.

## Tips

- Draw the ROI generously: include the peak tails and some baseline on both sides.
- Close peaks belong in **one** ROI with k = 2, not in two neighbouring ROIs.
- If the risk label turns orange, read the checks before deciding. A physical reason can justify a model BIC doesn't prefer, but then report the ΔBIC.
