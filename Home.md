Welcome to the timeseries-similarity wiki!

# Usable datasets
|Dataset name| shape          |
|------------|----------------|
| ACSF1      | 100, 1460, 1   |
| Plane      | 105,  144, 1   | 
|....

# Stats
| Dataset                     | Shape           | Mean L2 reconstr | Mean cluster size | reconstr | MSE      | MAE     | Common NN | Rand index |
|-----------------------------|-----------------|--------|---------|-------|---------|------------|-------|-------|
| Plane                       | 105,  144, 1    | 0.6549 | 0.5333  | 0.231 | 15.283  | 301.483    | 9.238 | 0.968 |
| FordA                       | 3601, 500, 1    | 4.8282 | 0.0129  | 0.440 | 1166.847| 1416445    | 2.143 | 0.205 |
| FordB                       | (3636, 500, 1)  | 4.6042 | 0.02345 | 0.389 | 928.392 | 894224     | 2.158 | 0.002 |
| Wafer                       | (1000, 152, 1)  | 1.8013 | 0.0095  | 0.113 | 60.404  | 3900.513   | 7.414 | 0.990 |
| Crop                        | (7200, 46, 1)   | 0.8439 | 0.0457  | 0.003 | 24.942  | 710.034    | 6.637 | 0.650 |
| ElectricDevices             | 8926, 96, 1)    | 4.4303 | 0.0402  | 0.871 | 47.891  | 2928.225   | 3.260 | 0.200 |
| HandOutlines                | (1000, 2709, 1) | 1.3550 | 0.0054  | 0.045 | 326.542 | 130620.989 | 8.357 | 0.177 |
| NonInvasiveFetalECGThorax1  | (1800, 750, 1)  | 0.7402 | 0.0030  | 0.193 | 199.592 | 45772.504  | 6.074 | 0.455 |
| NonInvasiveFetalECGThorax2  | (1800, 750, 1)  | 0.4397 | 0.0055  | 0.189 | 215.506 | 53681.821  | 6.481 | 0.507 |
| PhalangesOutlinesCorrect    | (1800, 80, 1)   | 0.3888 | 5.9277  | 0.016 | 37.583  | 1629.837   | 5.873 | 0.869 |
| TwoPatterns                 | (1000, 128, 1)  | 3.2328 | 0.0215  | 0.262 | 54.446  | 3044.962   | 6.187 | 0.119 |
| ChlorineConcentration       | (467, 166, 1)   | 0.4203 | 0.0122  | 0.444 | 15.894  | 296.104    | 7.950 | 0.844 |
| DistalPhalanxOutlineCorrect | (600, 80, 1)    | 0.3944 | 7.4130  | 0.026 | 14.007  | 237.577    | 7.540 | 0.913 |
| FaceAll                     | (560, 131, 1)   | 2.0464 | 0.0686  | 0.469 | 18.234  | 362.532    | 5.554 | 0.325 |


# Tasks
3. Edit the architecture (3 conv layers) -> re-measure all the stats to see if we are doing better. 
4. Implement loss (SBD)
5. Augment data that is less than 1000 by choosing randomly what to repeat and adding noise (avg, quartiles) (don't do y_train or y_test bc no labels)
6. Instead of using MSE(input, output) for the reconstruction loss, you can just use mean SBD(input, output) as reconstr loss
 
