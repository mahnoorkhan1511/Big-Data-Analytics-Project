# Big-Data-Analytics-Project
# Scalable Recommendation on Apache Spark: Collaborative Filtering vs. Association Rules

BDA course project. We build movie recommenders on MovieLens 25M with Apache Spark (local mode, Kaggle) and compare item-based collaborative filtering (CF), FP-Growth association rules, ALS, and two CF + rules hybrids.

**Research question:** Does combining Spark-based collaborative filtering with FP-Growth association rules improve top-10 recommendation quality for users with little history, and how do both methods scale with data size and cores?

## Main findings

- Item-based CF is the best method at every data size (1M, 5M, 25M) and for every amount of user history. It clearly beats the "most popular" baseline.
- FP-Growth rules beat the baseline only for users with about 1 to 3 known ratings, and the gain shrinks as data grows.
- Implicit ALS sits between CF and rules. Explicit ALS is unsuitable for top-10 ranking.
- Neither hybrid (switch by history length, fill-in) improved on plain CF at any size.
- Scaling with cores is weak on one machine. With default partitioning FP-Growth showed no speedup; with 8 partitions (5M side test) 4 cores were about 2x faster than 1 core but the job was slower overall.

## Files

| File | What it is |
|---|---|
| `phase1_setup_etl_kaggle.ipynb` | Download, checks, Parquet, time split, baskets, 1M/5M/25M samples |
| `phase2_fpgrowth_kaggle_v3_2.ipynb` | FP-Growth support sweep, rules to recommendations, evaluation, Apriori vs. FP-Growth |
| `phase3_itemcf_kaggle.ipynb` | Item-based CF on Spark, evaluation, RMSE |
| Phase 4 ALS notebook | Implicit and explicit ALS reference (add the file name here) |
| `phase5_hybrid_kaggle.ipynb` | Switch and fill-in hybrids against plain CF |
| `BDA_experiment_tracker.xlsx` | All run results, timings, decisions and issues |
| Final report | Full write-up with results and analysis |

## How to run (Kaggle only)

1. Run Phase 1 once and save its output as a Kaggle Dataset (the processed data). Attach this Dataset to every later notebook.
2. For each later notebook: Internet **On**, accelerator **None**, then *Save Version > Save & Run All (Commit)*.
3. Set `SIZE` to `"1M"`, `"5M"` or `"25M"` at the top of the notebook. Use 4 cores for quality runs.
4. For speed tests, change the whole `CORES = ...` line to 1, 2 or 4 (and set `TIMING_RUNS = 3` where available for a median).
5. Each run writes a summary JSON, an eval CSV and a PNG. Send or copy the JSON into the tracker.

Notebooks stop with an error if Spark is not **4.0.0**, so speed results stay comparable.

## Setup

- Platform: Kaggle, 4 cores, about 16 GB memory, driver memory 10g, no GPU (Spark MLlib is CPU-only).
- Software: Spark 4.0.0, Python 3.13, PySpark, pandas, NumPy, matplotlib. Phase 1 was run on Spark 3.5.3; counts and quality do not depend on the Spark version, only speed does.

## Data and evaluation

- MovieLens 25M: 25,000,095 ratings, 162,541 users. Time split at 25 June 2016 (train 20,000,076, test 5,000,019).
- Cold start is simulated: brand-new test users get their first k ratings (k = 1, 2, 3, 5, 10) revealed, and are scored on the rest (relevant = rating 4.0 or more). Warm users have 6 or more training ratings.
- Metrics: Precision, Recall and NDCG at 10, with 95% bootstrap intervals. 3,000 users per group, the same for every method.

## Limitations

- Baskets for FP-Growth are "ratings on the same day", an artificial stand-in for "bought together".
- Cold start is simulated (only 43 real test users have 1 to 4 training ratings).
- CF caps each user at 200 ratings (approximation).
- Most timings are single runs on a shared machine, compared only within Kaggle.
- Paper 1 (Trinh et al., 2025) was verified from its abstract only.
