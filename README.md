# Warming erodes the value of waste heat for decarbonizing urban heating

**Authors:** Hongdi Fu & Haoran Zhang (Peking University)  
**Version:** 1.0.0

This repository provides the modelling, optimization, climate-experiment and figure-generation code for the study *"Warming erodes the value of waste heat for decarbonizing urban heating"*.

---

## Overview

The modelling framework links 27,481 geolocated power, heavy industrial and municipal wastewater facilities with 64,653 dense urban heating areas at 100 m resolution across daily observed (GSWP3-ERA5, 1946–2025) and projected (five ISIMIP3b CMIP6 climate models under SSP1-2.6, SSP2-4.5 and SSP3-7.0, 2026–2100) weather sequences.

```text
.
├── code/
│   ├── common/       # Physical/economic parameters (constant 2025 USD), climate windows & paths
│   ├── sources/      # 2025 global facility waste heat inventory & statistical validation
│   ├── sinks/        # GHSL R2023A 100 m urban heating areas, demand calibration & tariffs
│   ├── climate/      # Daily BAIT simulation (1946–2100) & monthly additive bias alignment
│   ├── matching/     # National HiGHS LP technical potential, priority-queue screening & MILP benchmark
│   ├── scenarios/    # Global historical, SSP projection, warming-level, transition & sensitivity runner
│   └── figures/      # Figure 1–5, Extended Data Fig. 1–4, Supplementary Fig. 1–8 & Excel builders
├── tests/            # Unit tests and built-in 360-state matching demo
├── requirements.txt  # Python scientific and HiGHS solver dependencies
└── LICENSE           # MIT License
```

---

## System Requirements

- **Operating systems:** Linux, macOS or Windows (tested on **Ubuntu 24.04.1 LTS**, Linux x86_64).
- **Software dependencies:** Python >= 3.11 (tested on **Python 3.13.11**) and the open-source [HiGHS](https://highs.dev/) optimization solver (`highspy >= 1.8`, tested on `1.15.1`), together with the Python packages listed in `requirements.txt` (tested on `numpy 2.5.4`, `pandas 3.1.0`, `scipy 1.18.1`, `geopandas 1.2.0`, `shapely 2.2.0`, `pyproj 3.8.0`, `rasterio 1.5.2`, `pyogrio 0.13.0`, `pyshp 3.1.6`, `affine 3.0.1`, `xarray 2026.9.0`, `netCDF4 1.7.5.1`, `zarr 3.4.1`, `dask 2026.8.0`, `pyarrow 26.0.0`, `cftime 1.6.6.1`, `scikit-learn 1.9.1`, `matplotlib 3.11.2`, `openpyxl 3.1.5`, `requests 2.34.2`, `cdsapi 0.7.7`, `tqdm 4.70.1`, `psutil 7.2.2` and `pytest 9.1.1`). If rerunning upstream PDF benchmark parsing (`validate_sources_2025.py`), install `poppler-utils` (`pdftotext`) on the system `PATH`.
- **Non-standard hardware:** None required for installation, running the built-in demo tests or reproducing manuscript figures and Excel workbooks from the processed Zenodo archive (a standard desktop computer with 8–16 GB RAM is sufficient). Rerunning the full upstream daily global climate pipeline and all 202 global scenarios from primary raw inputs is recommended on a multi-core Linux workstation or HPC node (no GPU required).

---

## Installation

Typical install time on a normal desktop computer: **2–5 minutes** (depending on network speed).

```bash
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
```

---

## Demo

A self-contained synthetic 3-zone / 1-source 360-state shared-source matching demo (comparing the HiGHS linear programming upper bound against the priority-queue solver) and analytical equation verification suite are built into `tests/test_core_equations.py` and run without downloading the Zenodo archive:

```bash
pytest -v
```

- **Expected output:**
  - Without extracting the Zenodo data archive: `3 passed, 2 skipped` (verifies repository paths, the capital recovery factor and seasonal pit-storage cost identity, and 360-state shared-source conservation on the built-in synthetic demo).
  - After extracting the Zenodo data archive into the repository root: `5 passed` (additionally verifies energy-tariff non-inversion across all 183 regions and exact zero-residual additive decomposition identities).
- **Expected run time on a normal desktop computer:** **under 15 seconds** (measured 0.3–2.6 s test execution, ~10 s including interpreter startup on Ubuntu 24.04.1 LTS).

---

## Data Setup & Reproduction

1. Download the companion processed data archive from Zenodo (https://doi.org/10.5281/zenodo.24492004; concept DOI https://doi.org/10.5281/zenodo.24492003) and extract `data/` and `figures/source_data/` into the repository root (or set `WASTE_HEAT_ROOT` to the extracted directory).
2. Run the full automated verification suite:
   ```bash
   pytest -v
   ```
3. Reproduce manuscript figures, Extended Data figures, Supplementary figures and Excel workbooks (`manuscript/Source_Data.xlsx` and `manuscript/Supplementary_Data_1.xlsx`) directly from the processed datasets:
   ```bash
   python code/figures/build_figure1_framework.py
   python code/figures/build_main_figures.py
   python code/figures/build_extended_figures.py
   python code/figures/build_si_figures_and_tables.py
   ```
   Without GADM v4.1, these four scripts immediately generate all non-map figures (Figs. 1, 2, 4, 5; Extended Data Figs. 1–3; Supplementary Figs. 2–7) and both Excel workbooks while skipping the four global map figures (Fig. 3, Extended Data Fig. 4, Supplementary Figs. 1 and 8) with a clear notice. To render all global map basemaps and rerun upstream municipal aggregation, download GADM v4.1 (`gadm_410-levels.gpkg`, not redistributed per GADM licence terms) directly from https://gadm.org/ (or via `python -m code.climate.fetch_supplementary_inputs`) to `data/raw/supplements_2025/gadm41/gadm_410-levels.gpkg`; `load_world_basemap()` generates the simplified basemap cache automatically on first run.
4. To rerun the upstream data preparation and all 202 global scenario simulations from primary inputs in dependency order:
   ```bash
   python -m code.climate.fetch_supplementary_inputs
   python -m code.climate.complete_bait_and_alignment
   python -m code.sources.build_sources_2025
   python -m code.sources.validate_sources_2025
   python -m code.sinks.aggregate_ghsl_to_climate_cells
   python -m code.sinks.calibrate_demand_and_prices
   python -m code.sinks.build_urban_heat_zones
   python -m code.sinks.build_urban_heat_zones --ghsl-epoch 2020
   python -m code.sinks.calibrate_demand_and_prices --fast-update
   python -m code.scenarios.run_global_scenarios
   python -m code.scenarios.run_counterfactuals_and_planning
   python -m code.scenarios.validate_matching_benchmarks
   python -m code.matching.validate_milp_3countries
   ```

---

## License

This codebase is released under the **MIT License** (see `LICENSE`). The vendored `demand_ninja` heating-demand kernel (`code/climate/vendor/demand_ninja/`) retains its original **BSD-3-Clause License**.
