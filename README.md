# Project 10: customer segmentation

**Data:** UCI Machine Learning Repository, "Online Retail" (Daqing Chen, 2015), licensed CC BY 4.0: https://archive.ics.uci.edu/dataset/352/online+retail. It holds 541,909 transaction lines from a UK online gift retailer, 1 December 2010 to 9 December 2011. The notebook reads online-retail.csv from this folder if it is there. Otherwise it downloads an unmodified CSV copy of the same file from GitHub (the Databricks "Spark: The Definitive Guide" repository). It checks that the row count matches UCI's 541,909, and needs an internet connection.

**Reference date ("today"):** 10 December 2011, the day after the last invoice. Recency and tenure are counted in days to that date.

**Seeds:** random_state 42 for every K-means fit (k-means++, n_init 10) and for the random generator that draws the bootstrap resamples and builds the two structureless baselines (shuffled columns, uniform noise). Ward clustering has no randomness.

**To run:** install numpy, pandas, matplotlib and scikit-learn, then run segmentation.ipynb from top to bottom. It takes about 30 seconds after the download.

**Files:**
- segmentation.ipynb covers cleaning, features, choosing k, K-means against Ward, profiles, robustness re-runs and an external check (the optional stretch).
- recommendation.md has the segment names, actions and plain-language recommendation.
