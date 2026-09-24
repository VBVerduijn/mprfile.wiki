# Calibration

A calibration converts contrast into mass: **mass = slope × contrast + intercept**. It comes from a measurement of a calibrant with known masses, recorded on the same instrument, with the same settings and on the same day as your samples.

[[/images/calibration_report.png|alt=Calibration report: calibrant histogram with matched peaks, calibration line, residual table]]

## Automatic calibration

```python
from mprfile import calibrate
cal = calibrate("002_Ladder.mpr", "MassFerence P1")
print(cal.report())
masses = cal(contrasts)          # apply to any contrast values
```

What `calibrate()` does:
1. It takes the **binding events** (negative contrast) of the calibrant file.
2. It finds the peaks in their contrast histogram and fits them all at once as Gaussians on a broad background.
3. It **matches** the peaks to the known masses. Because contrast ∝ mass, it tries every peak/mass pair as an anchor and keeps the assignment that explains the most known masses. So you don't have to say which peak is which, and missing or extra peaks don't confuse it.
4. It fits the straight line through the matched (contrast, mass) pairs.
5. It checks the result (below).

### Built-in calibrants

| Name (aliases) | Certified masses | Notes |
|---|---|---|
| `MassFerence P1` (`mpf1`, `p1`, `massference`) | 86, 172, 258, 344 kDa | oligomer ladder of an 86 kDa unit (Refeyn datasheet); higher oligomers are used as a check |

Any other calibrant works by giving its masses: `calibrate(file, [66, 132, 480])`, or on the command line `mpr-analyze -k "66,132,480"`. To add a named calibrant permanently, edit `CALIBRANTS` in `mprfile/calibration.py` and add `unit_mass` if it's a ladder.

## Self-checks

The calibration report and `cal.warnings` flag:

| Warning | Meaning |
|---|---|
| *Calibrant peaks not found* | a certified peak is missing; the fit uses fewer points |
| *Only N calibrant peaks matched; ≥3 recommended* | two points always fit a line perfectly, so the fit can't be checked |
| *peak(s) … have <100 counts* | the peak position is uncertain; measure longer or at higher concentration |
| *Linearity R² < 0.999* / *largest residual > 5 %* | the peaks don't lie on a straight line |
| *N strong peak(s) between the calibration peaks are not assigned* | **probably the wrong calibrant or masses**: real peaks are left unexplained |
| *Peak assignment is ambiguous* | another set of peaks fits the masses equally well, e.g. two masses in a 1:2 ratio on a ladder. Give more masses |
| *Extra ladder peak(s) deviate > 5 %* | the calibration isn't linear up to the highest ladder peaks |

## The independent ladder check

For a ladder calibrant (with `unit_mass`), peaks beyond the certified ones, such as P1's 5-, 6- and 7-mers, are **not used in the fit**. They're predicted from the calibration and compared with n × 86 kDa. They appear in orange in the report and in `cal.validation` / `ladder_check.csv`. If they land within a few percent, the calibration is verified up to those masses, and `cal.mass_range` extends accordingly (e.g. 86–602 kDa instead of 86–344 kDa).

## Resolution

`cal.resolution_kDa` is the median width (σ) of the calibrant peaks: the width a single, pure species has on this instrument. The ROI checks use it to flag components that are implausibly narrow (noise) or broad (not one species).

## Saving and reusing

Every analysis saves `results/calibration/calibration.json`. Reuse it for samples measured later **with the same settings**:
```python
from mprfile import Calibration, analyze
cal = Calibration.load("results/calibration/calibration.json")
analyze("new_samples/*.mpr", calibration=cal, out="results_new")
```
```
mpr-analyze new_samples\*.mpr --calibration results\calibration\calibration.json
```
The sample analysis still compares instrument, camera settings and measurement date with the calibrant, and warns when they differ.

## Doing it by hand

`Calibration.fit(contrasts, masses)` fits a line through any (contrast, mass) pairs, for example peak positions you determined yourself. The tutorial notebook (section 6b–6c) fits the ladder step by step and compares it with `calibrate()`.
