# Research Tasks 4 & 5 — Descriptive Statistics and Large Language Models

**Assignment framing:** The uploaded professor document is titled **Research Task 5** and specifies **Phase A** (ground truth + baseline factual Q&A) and **Phase B** (derived metrics + judgment + prompt engineering). This repository organizes those two phases together for the requested Tasks 4/5 workflow; it does **not** assume separate Task 4 requirements that weren't provided.

## Research question

Can an LLM accurately answer factual questions and transparent, derived-metric questions about a small, real-world dataset, and what changes when calculations and metric definitions are made explicit?

## Dataset

Source: [2024 Election Social Media Data (course Google Drive)](https://drive.google.com/file/d/1Jq0fPb-tq76Ee_RtM58fT0_M3o-JDBwe/view?usp=sharing). The research sample is drawn from **Facebook Posts only**, using records dated in calendar year 2024. The original source is not redistributed here. See `DATASET_SETUP.md`.

Sample size: **180 rows**. Sample generated deterministically with `random.Random(2026)` from the original CSV's 2024 records, keeping the original row order before sampling. This sampling choice does not imply representativeness.

## Files

- `scripts/prepare_sample.py` — generate local 180-row sample from source CSV (standard library)
- `scripts/ground_truth.py` — trusted statistics, group comparisons, derived anomaly threshold
- `scripts/check_model_answers.py` — compare recorded scalar model answers with code-computed truth
- `scripts/test_pipeline.py` — verify behavior on a synthetic edge-case fixture
- `results/ground_truth.json` — *real, code-generated results* for the selected sample
- `GROUND_TRUTH.md` — readable verified numbers, limits, and derived metric
- `logs/model_experiment.json` — exact suggested prompts with blanks for genuine model responses
- `PROMPT_LOG.md` — procedure and honest experiment status
- `REFLECTION.md` — methodological findings and limitations
- `DATASET_SETUP.md` — exact download and preparation instructions

## Reproduce (Python 3.10+, standard library only)

From the repository root, download and extract the course dataset and put `2024_fb_posts_president_scored_anon.csv` under `data/`. On Windows CMD:

```cmd
python scripts\prepare_sample.py data\2024_fb_posts_president_scored_anon.csv --out data\working_sample.csv
python scripts\ground_truth.py data\working_sample.csv --out results\ground_truth.json
python scripts\test_pipeline.py
python scripts\check_model_answers.py
```

The last command reports `NOT_TESTED` for prompts until actual responses are entered. The generated working CSV is excluded from GitHub by `.gitignore`.

## Status and honest disclosure

- **Complete:** dataset preparation, ground-truth statistics, percentile metric, tests, research questions, prompt templates, source documentation.
- **Not yet complete:** independent LLM prompts and exact response transcripts, prompt iteration, empirical model accuracy, and verification of advisory conclusions. These should not be fabricated or treated as finished.

## Ethics and limitations

The dataset concerns public political social-media material but this project is descriptive and method-focused; it does not recommend any electoral persuasion strategy. No raw dataset is uploaded. Observational correlations are not causal, and a 180-row sample cannot establish properties of the whole collection.

## Submission

The assignment says to submit one **public repository named `Task_05_Descriptive_Stats`** covering both phases to `jrstrome@syr.edu`, alongside required bi-monthly Qualtrics reporting. Confirm with the professor whether they expect a separately named Task 4 repository: the supplied document specifies only Task 5 and its two phases.
