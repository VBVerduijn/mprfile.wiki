# The `.mpr` file format

Reverse-engineered from AcquireMP 2025.1.2 files (file format version 4, movie format version 20). Other versions may differ slightly. mprfile handles all of this for you; this page is for the curious and for anyone writing their own reader.

## It's HDF5

A `.mpr` file is an ordinary **HDF5** file. Any HDF5 tool can open it (`h5py`, HDFView), provided the **Zstandard filter** is available (`import hdf5plugin` in Python).

```
/
├── format_version_number
├── movie/                    raw acquisition
│   ├── frame                 (n_frames, ny, nx) uint16 — compressed, TIME_DIFFERENCE-encoded
│   ├── keyframe              every 100th frame, fully decoded (attribute: indices)
│   ├── timeStack             (n_frames, frame_binning) timestamps in ns
│   ├── systemTimeStack, frameId
│   ├── configuration/        acq_camera (frame_rate, frame_binning, pixel_binning, exposure_time,
│   │                         image_size_name…), af_camera, af_settings, aods, scatter_interference_destructive
│   ├── measurement_info/     sample, buffer, bufferpH, operatorName, dilution factors…
│   ├── device_serials/       InstrumentName, AcqCam, …
│   ├── autofocus/, autofocus_image
│   ├── comments, timestamp, is_calibrant, calibrant_info
│   └── app_info/             software name and version
├── analysis/                 AcquireMP's automatic particle analysis
│   ├── analysis_params/      n_avg, thresholds, PSF (peak_model) parameters
│   ├── events/events_fitted/ contrasts, x_coords, y_coords, frame_indices, fit_errors,
│   │                         residual_errors, nearest_neighbour_distances, good_flags,
│   │                         selections, calibrated_values, ids, …
│   └── scores/               per-frame brightness, sharpness, saturation, motion…
└── display/                  GUI state: histogram settings, Gaussian fits (overlaysState/GAUSSIAN_FIT)
```

## The movie encoding

- **Compression:** HDF5 filter 32015 (Zstandard) after byte shuffling, one chunk per frame.
- **`encoding = "TIME_DIFFERENCE"`:** frame 0 is stored as is. Every later frame is stored as `frame[i] − frame[i−1]`, modulo 2¹⁶ (uint16 wrap-around). Decoding is a cumulative sum in uint16:
  ```python
  movie = np.cumsum(f["movie/frame"][:], axis=0, dtype=np.uint16)
  ```
- **Keyframes:** every 100th frame is also stored decoded. That allows random access (decode from the nearest keyframe) and a check: `MPRFile.verify()` compares the decoded movie with every keyframe.
- Each stored frame is the **sum of `frame_binning` camera exposures** (e.g. 10). The effective frame rate is `frame_rate / frame_binning`.

## `None` and lists

AcquireMP writes Python objects into HDF5 with two conventions:
- `name__is_none__`: a dataset whose presence means `name = None`;
- a group containing `__is_list__` is a list, with children named `0`, `1`, … (and `1__is_none__` for a `None` element).

`MPRFile.metadata()` converts both back.

## Sign conventions

On instruments with `scatter_interference_destructive = False`, a landing particle makes the raw pixels **brighter**, yet AcquireMP reports binding as **negative contrast**. `MPRFile.ratiometric()` follows AcquireMP's sign by default (`acquiremp_sign=True`) and indexes frames so that `r[i]` matches `events()["frame"]`. At the fitted positions the ratiometric pixel values correlate with AcquireMP's contrasts at r ≈ 0.99. They are about 20% smaller, because AcquireMP fits the whole PSF instead of reading one pixel.

## Calibration in the file

`analysis/events/events_fitted/calibrated_values` holds masses only when a calibration was applied in the software; otherwise it contains NaN. mprfile never relies on it and calibrates independently ([[Calibration]]).

## Privacy note

Files contain the **operator's name**, instrument **serial numbers**, sample names and comments. Don't commit `.mpr` files or notebook outputs to a public repository. The repository's `.gitignore` and `nbstripout` setup prevent this ([[Contributing]]).
