# Dataset setup

1. Open the [course dataset](https://drive.google.com/file/d/1Jq0fPb-tq76Ee_RtM58fT0_M3o-JDBwe/view?usp=sharing) and download/extract the archive.
2. Find **`2024_fb_posts_president_scored_anon.csv`** (the 2024 election Facebook Posts CSV, not the Facebook Ads file).
3. Place it in `data/` locally; do **not** commit that source CSV.
4. From the repository root, run:

```cmd
python scripts\prepare_sample.py data\2024_fb_posts_president_scored_anon.csv --out data\working_sample.csv
python scripts\ground_truth.py data\working_sample.csv --out results\ground_truth.json
```

The Python sampler uses seed `2026`, takes the 180 selected indices from source rows where `Post Created Date` begins with `2024`, and preserves original ordering. For exact replication, use the original course CSV without re-sorting or editing it. The source file may be named slightly differently after downloading; use its actual name in the command if needed.

### Why data is excluded

The professor explicitly requires a source URL and download instructions instead of including raw data. The selected local 180-row sample is also excluded from the repository to avoid inadvertently redistributing records.
