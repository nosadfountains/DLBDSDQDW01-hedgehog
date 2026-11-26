# DLBDSDQDW01 – Tidy Up Your Data: Hedgehog records in Germany

Written Assignment, Task 3. Research question: to what extent does systematic tidying and cleansing of aggregated citizen-science occurrence data change the apparent seasonal pattern of West European hedgehog (*Erinaceus europaeus*) records in Germany?

**Data:** GBIF.org (24 November 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.9jzvpk

## Folder structure

```
DLBDSDQDW01-hedgehog/
├── data/
│   ├── raw/          GBIF zip, never changed
│   └── processed/    cleaned data written by the notebooks
├── figures/          charts for the paper
├── notebooks/        one notebook per step (01, 02, ...)
├── requirements.txt  Python packages
└── .venv/            virtual environment (created on your Mac, not shared)
```

## Setup (once)

Run these commands in the VS Code terminal (Terminal → New Terminal), inside this folder:

```bash
python3 --version                  # should be 3.10 or newer
python3 -m venv .venv              # creates the environment
source .venv/bin/activate          # activates it, the prompt now starts with (.venv)
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Then open `notebooks/01_load_and_first_look.ipynb`, click "Select Kernel" (top right) → "Python Environments" → `.venv`.

## Every new session

Open this folder in VS Code (File → Open Folder). The notebook remembers the `.venv` kernel. For the terminal, run `source .venv/bin/activate` again if the prompt does not show `(.venv)`.

## Privacy

The raw data contains exact coordinates and observer names. Only aggregated results go into the paper and the appendix.
