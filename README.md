# Part 2 — RFM Segmentation & Retention Strategy

## Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook
```

Open `rfm_segmentation.ipynb` and run all cells top to bottom.

## Outputs

- `outputs/segments.csv` — customer_id, segment_name, and key features
- `outputs/chart1_segment_distribution.png`
- `outputs/chart2_segment_value_churn.png`
- `retention_strategy.md` — retention actions per segment with budget plan
- `manual_review_cases.md` — 10 ambiguous customer cases with decisions

## Segments Created

| Segment | Count |
|---|---|
| Loyal Customers | 478 |
| Dormant | 432 |
| Champions | 401 |
| At-Risk | 390 |
| Discount Sensitive | 318 |
| Occasional Buyers | 306 |
| New Customers | 75 |