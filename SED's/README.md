# SED plotting

This folder contains notebooks and code for plotting spectral energy distributions (SEDs) using source data organized by catalogue.

## Files

- `SEDlibrary.py` — provides the `SEDplt(file_path, source_name)` plotting function.
- `SEDplt-MMDC.ipynb` — plots SEDs from MMDC CSV files.
- `SEDplt-SSDC.ipynb` — plots SEDs from SSDC text files.
- `MMDC/` — MMDC CSV input files.
- `SSDC/` — SSDC text input files.

The library reads CSV files with `freq_hz`, `nufnu`, and `nufnu_err` columns, and whitespace-separated text files in the six-column format used by the notebooks.

## File paths

The notebook paths must match where the input files are stored. If the data are inside `MMDC/` or `SSDC/` subfolders, include the relevant folder name in each file path.
