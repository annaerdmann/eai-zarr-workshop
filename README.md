# eai-zarr-workshop
Materials for he E-AI Spring Workshop 2026 zarr Hands-On Session 

## Environment setup

This workshop uses a Conda environment defined in [environment-intro.yml](environment-intro.yml).

### 1) Create the environment

Using `mamba` (recommended):

```bash
mamba env create -f environment-intro.yml
```

Or using `conda`:

```bash
conda env create -f environment-intro.yml
```

### 2) Activate the environment

```bash
conda activate intro
```

### 3) Open the notebook

```bash
jupyter lab
```

Then open [Introduction-to-Zarr.ipynb](Introduction-to-Zarr.ipynb).

### 4) Update the environment later (optional)

```bash
conda env update -f environment-intro.yml --prune
```
