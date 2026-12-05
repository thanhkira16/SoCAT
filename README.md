# SoCATS

SoCATS links four weeks of Southeast Asian music chart history to next-week score and exit outcomes at two levels: a song and its printed artist credit. A credited artist can remain on a chart through titles that were absent at the forecast origin.

## Data documentation

- [Field dictionary](data/feature_dictionary.csv) — definitions for the 58 song-level and 77 credited-artist fields.
- [Core panel schema](data/schema.csv) — data types, roles and nullability for chart history and outcome fields.
- [Visual and channel metadata](data/visual_schema.md) — thumbnail measurement, pooling, timing and missingness.

The feature dictionary contains one entry per field. Chart observations, entity mappings, channel records, images and embeddings are withheld. Section 11 of the [Official Southeast Asia Charts terms of use](https://www.officialseacharts.com/privacypolicy) restricts reproduction and redistribution of site content.

## Reproduce the aggregate checks

Use Python 3.12 and run these commands from the repository root.

```sh
python -m pip install -r requirements.txt
python src/verify_results.py
python src/verify_intervals.py
python src/synthetic_demo.py
```

The first check recomputes 64 MAE and Brier scores from weekly error totals. The second recomputes paired moving-block bootstrap intervals for test MAE. The synthetic example generates fictional songs, credits and features in a temporary directory and executes the score and exit pipelines at both levels.

The source includes panel construction, model settings, PCA, chronological evaluation and the chart-plus-score exit baseline. The results directory contains aggregate metrics and weekly sums. Average precision requires individual outcomes and predictions to recompute. Refitting the empirical models requires the restricted inputs.
