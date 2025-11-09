# Data Preprocessing — python class

Short repository for data preprocessing utilities and exercises used in the python class.

## Contents
- scripts/ or notebooks/ — preprocessing scripts and example notebooks
- data/ — raw and processed sample data (do not commit large raw data)
- requirements.txt — Python dependencies (if present)
- tests/ — unit tests for preprocessing functions

## Requirements
- Python 3.8+
- (optional) Git
- Recommended: use a virtual environment

## Setup (Windows PowerShell)
1. Create and activate virtual environment:
   powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1

2. Install dependencies (if requirements.txt exists):
   powershell
   pip install -r requirements.txt

## Typical usage
- Run preprocessing script:
  powershell
  python scripts/preprocess.py --input data/raw.csv --output data/processed.csv

- Or open notebook examples in notebooks/ and run cells.

## Development
- Run tests:
  powershell
  pytest

- Linting / formatting:
  - black .
  - flake8

## Notes
- Keep raw data out of the repository (use .gitignore to exclude large datasets).
- Add dataset provenance and column descriptions in data/README.md if needed.

## TODO
- Add descriptions for each script in scripts/
- Add example commands for the actual scripts used in this repo
- Add requirements.txt if dependencies are required

## Contact
Repository maintainer: [Your Name] — replace with actual contact info.