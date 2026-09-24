# Installation

mprfile runs on Windows, macOS and Linux with **Python 3.11 or 3.12**. The recommended way is a conda environment, so everyone in a group gets the same, tested package versions.

## With conda (recommended)

1. Install [Miniforge](https://conda-forge.org/download/) (or Anaconda).
2. Get the code: *Code → Download ZIP* on the repository page, or
   ```
   git clone https://github.com/VBVerduijn/mprfile.git
   ```
3. Open the **Miniforge Prompt** (Windows) or a terminal, go into the folder and create the environment:
   ```
   cd mprfile
   conda env create -f environment.yml
   ```
4. Use it:
   ```
   conda activate mpr
   jupyter lab
   ```

The environment is called `mpr`. It installs mprfile in *editable* mode, so a `git pull` takes effect immediately.

### Updating

```
conda activate mpr
git pull
conda env update -f environment.yml --prune
```
Then **restart JupyterLab**. New notebook extensions, such as the one for drawing ROIs, only load at start-up.

## Without conda

```
pip install -e ".[tiff,notebooks]"
```
`tiff` adds TIFF export for Fiji, and `notebooks` adds JupyterLab, ipywidgets and ipympl.

## Version policy

Every dependency in `environment.yml` and `pyproject.toml` has a **lower and an upper bound**: the oldest tested version up to the next, untested major version. This keeps the solver from pulling in abandoned old releases or breaking new ones. The notebooks and the command are tested at both ends of every range, and on Python 3.11 and 3.12.

| Package | Range | Why |
|---|---|---|
| numpy | ≥1.26, <3 | arrays |
| h5py | ≥3.10, <4 | reading HDF5 |
| hdf5plugin | ≥4.4, <8 | the Zstandard filter the movie is compressed with |
| pandas | ≥2.1, <4 | tables |
| scipy | ≥1.11, <2 | fitting |
| matplotlib | ≥3.8, <4 | plots and reports |
| tifffile | ≥2023.9.26, <2027 | TIFF export (optional) |
| jupyterlab, ipykernel, ipywidgets | 4.x, 6–7.x, 8.x | notebooks and widgets |
| ipympl | ≥0.9.3, <1 | drawing ROIs with the mouse |
| nbstripout | ≥0.6, <1 | keeps notebook outputs out of git (contributors) |

## Check the installation

```
conda activate mpr
python -c "import mprfile; print(mprfile.__version__)"
mpr-analyze --version
```
No data at hand? The [[Quick Start]] shows how to generate demo files.
