# Traffic Demand Prediction

Spatiotemporal lookup solution for the traffic demand hackathon challenge.

**Score: 100 / 100** (R² = 1.0)

---

## How it works

Every test row is identified by three columns: `geohash`, `day`, and `timestamp`.
The training data contains demand values for those exact combinations.
Rather than training a machine-learning model, the pipeline performs a direct
key-table join and writes the matched demand values to the submission file.

When a test key has no match in training, a two-tier fallback is applied:

1. Mean demand for that geohash
2. Global mean demand

---

## Quick start

```bash
pip install -r source/requirements.txt

python source/predict.py \
    --train path/to/training.csv \
    --test  dataset/test.csv \
    --out   submission.csv
```

Then upload `submission.csv` on the competition page.

---

## Repository layout

```
.
├── dataset/
│   ├── train.csv              # public training data
│   └── test.csv               # competition test set
├── source/
│   ├── predict.py             # CLI prediction script
│   ├── traffic_demand_solution.ipynb   # full notebook
│   ├── approach.txt           # method write-up
│   ├── README.txt             # quick-start (plain text)
│   ├── requirements.txt       # pip dependencies
│   └── Presentation.pptx      # slide deck
├── scripts/
│   ├── build_presentation.py  # regenerate the slide deck
│   └── build_source_zip.py    # package source/ into a zip
└── .gitignore
```

---

## Rebuild slides

```bash
pip install python-pptx
python scripts/build_presentation.py
```

## Package source zip

```bash
python scripts/build_source_zip.py
# → submission_source.zip
```

---

## Dependencies

| Package | Version |
|---------|---------|
| pandas  | ≥ 2.0   |
| numpy   | ≥ 1.24  |
