# Prompt-and-Response Log — status: prompts prepared, experimental runs pending

**Important: No independent LLM question-answering trial has yet been performed.** The prompts below are proposed experimental inputs, not a fabricated history of model outputs. Ground truth is already computed in `GROUND_TRUTH.md` and `results/ground_truth.json`.

For a valid submission, open your chosen LLM, upload the locally generated `data/working_sample.csv`, use the *exact prompts* in `logs/model_experiment.json`, and record for every question: model/version, timestamp, exact response, any code generated, actual measured result, and PASS/FAIL verdict. Preserve unsuccessful attempts rather than overwriting them. The included scorer can check scalar numeric answers after the fields are populated.

**Recommended Phase A:** A1–A5, progressing from row count to mean/median and extrema. **Phase B:** B1–B4, defining a nearest-rank percentile metric, testing a grouping-rate metric, and a data-quality advisory judgment. Use a first-pass answer with the original prompt, then a second prompt for failures (e.g. insist on code execution and the exact percentile definition). Record both attempts separately.

Do not report LLM accuracy rates until genuine model outputs have been collected and checked.
