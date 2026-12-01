# Reflection — research plan and verified observations

## What was accomplished

I reused reproducible data-processing techniques from earlier tasks to prepare a small, explicitly defined 2024 Facebook Posts sample and calculate independently checkable ground-truth statistics. The approach separates factual lookup questions from operationally defined derived metrics and advisory questions. The automatic pipeline includes missing-value handling, per-type aggregation, an explicit 90th percentile definition, a fixture test, and a scalar-answer validation helper.

## Methodological lessons so far

1. A mean is sensitive to extreme engagement values and may mischaracterize a typical post; inspecting the median is important.
2. A percentile question is underspecified unless a method (here nearest-rank), denominator, and treatment of ties are defined.
3. Missing interaction values must not silently become zero.
4. Different post types may have different distributions, but descriptive associations alone cannot identify cause.
5. Numerical agreement with ground truth can be checked automatically; whether an advisory answer follows logically requires human assessment.

## LLM evaluation not yet performed

This report does not claim that an LLM succeeded or failed. The model/version, exact responses, prompt iterations, code execution behavior, and observed accuracy are **pending actual tests**. Once performed, append a short account of what improved or failed, citing concrete log entries. Avoid generalizing from a single small sample.
