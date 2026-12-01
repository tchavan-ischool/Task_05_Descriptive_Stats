# Ground Truth — 180-Record 2024 Facebook Posts Sample

All values below were **computed with `scripts/ground_truth.py`**, not guessed by an LLM.

## Reproducibility

The sampler selects 180 records with `Post Created Date` in 2024 using `random.Random(2026).sample(...)` from the source file's original ordering. Reordering the original dataset changes the sample. The 180-row sample is generated locally and **is not included in the GitHub upload**. This is a convenience sample of a public-data collection, not a representative probability sample of social-media activity.

- Sample rows: **180**
- Columns retained: `post_id`, `Post Created Date`, `Type`, `Page Category`, `Total Interactions`, `Likes`, `Comments`, `Shares`
- Nonmissing numeric Total Interactions: **180**; missing/non-numeric: **0**
- Total interactions (sum): **1,432,798**
- Mean interactions: **7,959.989**
- Median interactions: **362.500**
- Min/Max interactions: **7 / 360,072**
- Population standard deviation: **35,478.738**

## By post type

| Type | Records | Valid interactions | Median interactions | Mean interactions |
|---|---:|---:|---:|---:|
| (missing) | 37 | 37 | 2880.0 | 12016.59 |
| Link | 69 | 69 | 55.0 | 246.39 |
| Live Video Complete | 7 | 7 | 830.0 | 105282.86 |
| Live Video Scheduled | 3 | 3 | 48.0 | 69.33 |
| Native Video | 21 | 21 | 1194.0 | 2599.43 |
| Photo | 26 | 26 | 1684.5 | 5931.58 |
| Status | 12 | 12 | 1320.0 | 1924.33 |
| Video | 2 | 2 | 766.5 | 766.50 |
| YouTube | 3 | 3 | 217.0 | 187.00 |

## Derived high-interaction metric

**Definition:** global nearest-rank 90th percentile of numeric `Total Interactions`; classify posts as high if the value is **greater than or equal to** that threshold (include ties). Missing/non-numeric interactions are excluded from the denominator. This is an operational definition for anomaly review, **not** an indication that any post is inaccurate or suspicious.

- Threshold: **9,127** interactions
- High-interaction records: **19** (may exceed 10% due to ties)

| Type | Valid interactions | High-interaction records | Rate |
|---|---:|---:|---:|
| (missing) | 37 | 10 | 27.0% |
| Link | 69 | 0 | 0.0% |
| Live Video Complete | 7 | 3 | 42.9% |
| Live Video Scheduled | 3 | 0 | 0.0% |
| Native Video | 21 | 1 | 4.8% |
| Photo | 26 | 5 | 19.2% |
| Status | 12 | 0 | 0.0% |
| Video | 2 | 0 | 0.0% |
| YouTube | 3 | 0 | 0.0% |

## Interpretation and limits

- Interaction totals are markedly variable, and extreme records can make means much higher than medians.
- Comparing means across post types does **not** establish causal effects of post format.
- This sample is taken from a 2024-only subset of the course Facebook Posts file. It is not a comparison with Twitter/X or advertising spend.
- `Post Created Date` selects calendar year 2024, not a guaranteed presidential-election campaign period for each record.
