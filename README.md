# Used Car Price Prediction

Baseline project to predict used car prices from tabular data (brand, model, year, mileage, etc.).

## Structure
```
.
├── notebooks/           # your notebooks (e.g., project.ipynb)
├── src/                 # optional Python modules (feature eng., utils)
├── data/
│   ├── raw/             # put original files here (e.g., cars.csv) [ignored by git]
│   └── processed/       # clean/feature-engineered datasets [ignored by git]
├── models/              # trained pipelines/artifacts [ignored by git]
└── reports/
    └── figures/         # charts and exported plots
```

## Getting started
1. Create and activate a virtual env (optional but recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Put your dataset at `data/raw/cars.csv`. In your notebook set `CSV_PATH = "data/raw/cars.csv"`.
4. Run your notebook (e.g., `notebooks/project.ipynb`).

### Recommended
- Keep large data out of git (already ignored in `.gitignore`).
- Use `nbstripout` to keep notebook diffs small:
  ```bash
  pip install nbstripout && nbstripout --install
  ```

## Reproducibility
- Fix random seeds where applicable.
- Log the versions of Python and key libraries (see `requirements.txt`).

## License
MIT (adjust if needed).
