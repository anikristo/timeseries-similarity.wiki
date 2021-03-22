Welcome to the timeseries-similarity wiki!

# Usable datasets
|Dataset name| shape          |
|------------|----------------|
| ACSF1      | 100, 1460, 1   |
| Plane      | 105,  144, 1   | 
|....

# Stats
| Dataset name | Mean L2 reconstruction | Mean cluster size | reconstr | distance MSE | distance MAE | Common NN | Rand index |
|--------------|------------------------|-------------------|----------|--------------|--------------|-----------|------------|
| Plane        | 0.65492                | 0.5333333         | 0.231    | 15.283       | 301.483      | 9.238     | 0.968      |
|.....


# Tasks
1. Figure out which datasets to use
2. Gather stats from evaluate.py (after saving model from the Jupyter notebook)
3. Edit the architecture (3 conv layers) -> re-measure all the stats to see if we are doing better. 
4. Implement loss (SBD)
5. Augment data that is less than 1000 by choosing randomly what to repeat and adding noise (avg, quartiles) (don't do y_train or y_test bc no labels)
6. Instead of using MSE(input, output) for the reconstruction loss, you can just use mean SBD(input, output) as reconstr loss
 
