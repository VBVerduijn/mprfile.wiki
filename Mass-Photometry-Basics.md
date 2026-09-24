# Mass photometry basics

This page explains the physics behind the numbers mprfile reports, just enough to interpret results and choose settings.

## Contrast is proportional to mass

A mass photometer is an interferometric scattering (iSCAT) microscope. Light scattered by a single molecule landing on the glass interferes with light reflected at the glass–water interface. The resulting change in intensity, the **contrast**, is proportional to the particle's polarisability. For proteins that is proportional to their **mass**, because most proteins have a similar refractive index and density. So

  mass = slope × contrast + intercept

and one calibrant measurement with known masses fixes *slope* and *intercept* (see [[Calibration]]). The contrast of a single protein is tiny, typically 0.1–2% of the background.

## Ratiometric imaging: making single molecules visible

In the raw frames a landing protein is invisible under the static background (glass roughness, illumination). The trick is to divide consecutive averages:

  r_i = mean(F[i : i+n]) / mean(F[i−n : i]) − 1

Everything static cancels. What remains is what *changed* at frame *i*: a particle that just landed shows up as a spot.

[[/images/raw_vs_ratiometric.png|alt=Raw frame versus ratiometric frame]]

A landing event rises and falls in the ratiometric movie over about 2·*n* frames, peaking at the landing frame:

[[/images/landing_event.png|alt=One landing event in consecutive ratiometric frames]]

mprfile computes this movie with `MPRFile.ratiometric()`, indexed so that `r[i]` lines up with the frame index AcquireMP stores for each event. *n* defaults to the value AcquireMP used (`n_avg`, usually 5).

## Binding and unbinding

Particles don't only land: some leave the surface again. **Binding** (landing) events have negative contrast in AcquireMP's convention and positive mass. **Unbinding** events have the opposite sign. mprfile's reports draw binding upwards and unbinding mirrored downwards, and compute masses and percentages from **binding events only**. An unbinding peak at the same mass as a binding peak is normal.

## The point-spread function

Each particle appears as an interferometric spot: a central core and a ring of opposite sign. AcquireMP fits this shape (its *PSF model*) to every spot to get its contrast and position. mprfile uses these fitted particles (`MPRFile.events()`). Their `fit_error` column can be used to drop poorly fitted particles (`max_fit_error`).

## Resolution, peak width and detection limit

- Even a perfectly pure protein gives a peak with a **width**, set by the shot noise of the measurement. The calibrant's peak widths measure it; mprfile reports it as `Calibration.resolution_kDa` (σ, typically 10–15 kDa on a TwoMP). A fitted peak much narrower than that is noise; much broader means a heterogeneous population.
- Two species closer than about 2σ can't be separated reliably (see *Ashman's D* in [[Manual ROIs and Overfitting]]).
- Small particles approach the **detection limit** (roughly 30–50 kDa, depending on the instrument). The default analysis starts at 40 kDa and flags peaks that are cut off there.

## Calibration range

A calibration is only verified between the calibrant peaks it contains. Masses outside that range are extrapolated along the same straight line. That usually works, because mass photometry is linear, but it isn't verified. mprfile marks such peaks. With MassFerence P1, the ladder's higher oligomers extend the checked range (see [[Calibration]]).
