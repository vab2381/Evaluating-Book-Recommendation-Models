# Which Book Recommender Works Best?

[Русская версия](README_RU.md) · [**Full analysis in Russian**](book_recommender_benchmark_RU.ipynb) · [English notebook overview](book_recommender_benchmark_EN.ipynb)

## Business objective

The project produces a personalized list of ten books the user has not previously encountered. Popularity ranking, content similarity, and collaborative filtering are compared on a common evaluation sample. The targets are **NDCG@10 above 0.20** and improvement over the popularity baseline.

## Results

**Item-based collaborative filtering reached NDCG@10 of 0.2208** across **354 users**, about 4.77 times the popularity baseline. It also led Precision@10, Recall@10, and MAP@10. The content-based method covered the most catalog items but ranked relevant books lower.

| Method | Test NDCG@10 |
| --- | ---: |
| Popularity | 0.0463 |
| Content-based similarity | 0.0394 |
| ALS | 0.1859 |
| Item-based collaborative filtering | **0.2208** |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

## Data and evaluation design

Interactions are split at chronological quantiles **0.70 and 0.85**. Before filtering, there are 18,347 training events, 3,931 validation events, and 3,932 test events. The **500-book** catalog and history for **1,343 users** come from training data alone. Evaluation requires a known user and a previously unseen relevant test book in the training catalog. The four ranking metrics are calculated per reader and averaged with equal weights. Coverage is the share of the catalog appearing at least once in the recommendations.

## Experiments

1. **Popularity baseline.** The global number of training ratings orders candidate books and gives a common reference point.
2. **Content similarity.** Categories, text, and publication year describe books the reader liked. This method spreads recommendations across more of the catalog but did not beat popularity on accuracy in this dataset.
3. **Collaborative methods.** Item-based CF relates books through shared positive audiences. ALS learns latent user and item factors. Both use the same known-book exclusions and recommendation-list length.

## Interpretation

The evaluation concerns readers with history and books in the training catalog. It does not cover cold-start users or items. Higher NDCG@10 also does not establish increased reading or retention. An operational choice would balance relevance at the top of the list against catalog coverage. Source interactions are excluded.

**Tools.** Python, pandas, NumPy, SciPy, scikit-learn, and implicit.

## Project materials

- [English notebook overview](book_recommender_benchmark_EN.ipynb)


Place the input files in the local `data/` directory before rerunning.
