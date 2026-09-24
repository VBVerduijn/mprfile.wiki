# Manual ROIs and overfitting

The automatic analysis decides by itself how many peaks there are. Sometimes you know better: a shoulder that is a real complex, or two species you expect to be close together. You can then define **regions of interest (ROIs)** and choose how many Gaussians to fit in each.

The catch: **more Gaussians always fit the data better**, even when the extra ones only describe noise. That's overfitting, and it produces species that don't exist. mprfile therefore tests every manual choice statistically and tells you how much the data support it.

## Defining ROIs

Each ROI is `(lo, hi, k)`: fit *k* Gaussians to the binding events between *lo* and *hi* kDa.

```python
from mprfile import analyze_sample, AnalysisSettings
r = analyze_sample("sample.mpr", cal, AnalysisSettings(rois=[(100, 200, 1), (230, 560, 2)], bootstrap=100))
r.peaks                  # same table as the automatic mode, plus roi, roi_k, roi_bic_best_k, roi_risk
r.rois[1].models         # the model comparison
r.rois[1].warnings       # the checks
```
```
mpr-analyze --roi 100 200 1 --roi 230 560 2 --bootstrap 100
```
Or draw them with the mouse: [[Interactive ROI Tool]].

[[/images/sample_report_roi.png|alt=Report in ROI mode with shaded ROIs, component fits and a model check per ROI]]

## How an ROI is fitted

- **Maximum likelihood on the individual masses**, not on histogram bins, so the result doesn't depend on the bin width.
- The model is a mixture of *k* Gaussians **truncated to the ROI**: events outside it are neither used nor expected.
- A **flat background** is included by default (`roi_background=True`). Mass photometry data always have events between peaks: aggregates, noise, unresolved species. Without a background term, the statistics would reward an extra broad "peak" that really is that continuum.
- Widths are bounded: at least ~0.3× the instrument resolution (a peak can't be sharper than the instrument), and at most half the ROI (anything broader is indistinguishable from the background).
- The fit uses several starting points and exact gradients. Each ROI fits in 1–3 s.

## The model comparison

The same ROI is fitted with **1, 2, 3 and 4 Gaussians** (`roi_k_max`), and they're compared with the **Bayesian information criterion**:

  BIC = p · ln(n) − 2 · ln(L)

with *L* the maximised likelihood, *p* the number of parameters (3 per Gaussian − 1, + 1 for the background) and *n* the number of events. Lower is better. The *p·ln(n)* term penalises every extra parameter, which is what protects against overfitting.

**ΔBIC** = BIC of a model − the lowest BIC. Interpretation after Kass & Raftery (1995):

| ΔBIC | Evidence *against* the model with the higher BIC |
|---|---|
| 0–2 | not worth more than a mention |
| 2–6 | positive |
| 6–10 | strong |
| > 10 | very strong |

[[/images/bic_vs_k.png|alt=ΔBIC and ΔAIC versus the number of Gaussians]]

AIC (2p − 2 ln L) is shown for reference. It penalises extra parameters less and tends to prefer more components; the verdict uses BIC.

## What over- and underfitting look like

The same ROI (230–560 kDa, demo sample with true species at 300 and 450 kDa) fitted with 1, 2 and 4 Gaussians:

[[/images/roi_k_comparison.png|alt=The same ROI with k = 1, 2 and 4]]

With **k = 1** the 450 kDa species is missed: ΔBIC is very large, so the fit is flagged as UNDERFITTING. **k = 2** is what BIC prefers, and it's the truth. **k = 4 looks just as good by eye**: the extra components split the 450 kDa peak and absorb background. The statistics catch it anyway (ΔBIC +23.5, components not resolved, poorly determined positions).

## All checks

| Check | Flagged when | Why it matters |
|---|---|---|
| **OVERFITTING risk** | BIC prefers fewer Gaussians and your choice has ΔBIC > 2 | the extra peak isn't supported by the data |
| **UNDERFITTING** | BIC prefers more Gaussians with ΔBIC > 6 | a species is being missed (also visible in the residuals) |
| *statistically indistinguishable* | another k is within ΔBIC ≤ 2 | the data can't decide; report both or use prior knowledge |
| *not resolved (Ashman's D < 2)* | two neighbouring components overlap too much | their positions and shares are unreliable, whatever BIC says |
| *narrower than the instrument resolution* | σ < 0.5 × calibrant peak width | a real species can't be sharper than the instrument: this is noise |
| *width collapsed / reached its upper limit* | a width sits at its bound | the component is fitting noise or background |
| *much broader than one species* | σ > 3 × calibrant peak width | a heterogeneous population, not one complex |
| *only N events* / *only x % of the ROI* | < 20 events or < 5 % | too little support |
| *Few events per fitted parameter* | < 20 events per parameter | the whole fit is under-determined |
| *lies within 1σ of the ROI edge* | a peak is cut by the ROI | widen the ROI |
| *position poorly determined / cannot be determined* | large or undefined ± fit | the component isn't pinned down |
| *unstable under bootstrap* | the position SD across resampled data > σ/2, or the share varies > 50 % | noise peaks move around between resamples; real peaks don't |

**Ashman's D** measures how well two Gaussians are separated, in units of their widths: D = √2 · |μ₁ − μ₂| / √(σ₁² + σ₂²). Below 2, the two don't form separate humps:

[[/images/ashman_d.png|alt=Two Gaussians with D = 1.5, 2.8 and 4.5]]

**Bootstrap:** the ROI's events are resampled with replacement (e.g. 100×) and refitted. The spread of each component's mass and share across the refits is an empirical uncertainty, independent of any model assumptions.

## Risk label

Every ROI gets one label, shown in the tool, the report (*Model check*) and `peaks.csv` (`roi_risk`):
- **low:** no warnings.
- **moderate:** warnings about individual components (e.g. an edge, a broad population), but the number of Gaussians is supported.
- **HIGH:** over- or underfitting according to BIC.

## Good practice

1. Start with the **BIC-preferred** number of Gaussians (the tool's default).
2. Only deviate with a **physical reason** (e.g. a known binding partner), and then report the ΔBIC.
3. Keep ROIs **wide enough** to include the peak tails and some baseline on both sides.
4. Run the **bootstrap** before trusting a minor component.
5. Report each peak's **mass ± σ, its events or %, and `rois.json`**. The latter lets anyone reproduce your choice exactly.
