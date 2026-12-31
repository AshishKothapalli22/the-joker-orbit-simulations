# Recovering Keplerian orbital periods from radial velocity data

*Ashish Kothapalli · Research with Dr. De Lee*

I simulated Keplerian orbits to study how the observing baseline, number of observations and orbital parameters affect period recovery from noisy radial velocity (RV) data. I used [The Joker](https://github.com/adrn/thejoker) to estimate orbital periods and trained five classifiers to predict when those estimates would be reliable.

[Full orbit study (32 pages)](./Radial_Velocity_Keplerian_Orbits_Study.pdf) · [Machine learning results](./Machine%20Learning%20with%20The%20Joker.pdf) · [Repository guide](#repository-guide)

## Simulation design

I tested **144 combinations of orbital parameters** across three baselines and seven epoch counts. I ran 100 trials per configuration, holding the observing times fixed and adding fresh Gaussian noise in each trial. That gave me **302,400 trials across 3,024 configurations**.

| Parameter | Values tested |
|:---|:---|
| Orbital period (P) | 2, 5, 10, 20, 50, 100 days |
| Eccentricity (e) | 0, 0.1, 0.2, 0.5, 0.7, 0.9 |
| RV semi-amplitude (K) | 100, 200, 500, 1,000 m/s |
| Observing baseline (time span) | 30, 100, 365 days |
| RV epochs (number of measurements) | 8, 10, 12, 15, 20, 25, 30 |

I used a logarithmic cadence, randomized the observation time within each night and assumed an RV uncertainty of 30 m/s. I fixed the inclination at 90°, the argument of periastron at 180° and the initial mean anomaly at 0°.

## Period recovery

For each trial that returned samples, I calculated the absolute percent error between the posterior median period and the true period.

I defined **stable recovery** as a median error below 1% at a given epoch count and every higher count tested. Each heatmap cell gives the minimum number of RV epochs that met this criterion for one combination of P, e and K. **>30** means no tested count qualified.

| 30-day baseline | 100-day baseline | 365-day baseline |
|:---:|:---:|:---:|
| [![Minimum epochs at 30 days](./Stable_MinimumEpochs_30days_1Percent.png)](./Stable_MinimumEpochs_30days_1Percent.png) | [![Minimum epochs at 100 days](./Stable_MinimumEpochs_100days_1Percent.png)](./Stable_MinimumEpochs_100days_1Percent.png) | [![Minimum epochs at 365 days](./Stable_MinimumEpochs_365days_1Percent.png)](./Stable_MinimumEpochs_365days_1Percent.png) |
| **66 of 144** (45.8%) | **93 of 144** (64.6%) | **112 of 144** (77.8%) |

*The counts below each heatmap show how many orbital parameter combinations met the criterion. Select a figure to enlarge it.*

At the 365-day baseline, **all 24 circular orbits** met the criterion, compared with **none of the 24 orbits at e = 0.9**.

## Machine learning

A low median error can hide large errors in individual trials. To measure consistency, I labeled a configuration **reliable** if at least **90 of its 100 trials** had less than 1% period error.

I used P, e, K, baseline and epoch count as inputs. I split the 3,024 configurations into 60% training, 20% validation and 20% testing.

| Classifier | Validation accuracy |
|:---|---:|
| **Random forest** | **93%** |
| Support vector classifier | 88% |
| K-nearest neighbors | 85% |
| Logistic regression | 81% |
| Gaussian naive Bayes | 80% |

Always predicting the more common validation class would score 62.5% (378 of 605). The random forest ranked first on validation and correctly classified **90.25% of the held-out test configurations**.

### Feature removal

I retrained the random forest with one input removed at a time. For this separate comparison, I used six-fold grouped cross-validation, keeping all schedules for the same P, e and K in one fold.

![Mean accuracy dropped from 91.07% to 72.16% when I removed the true orbital period.](./Feature_Removal_Accuracy.png)

Removing the true period caused the largest drop in mean accuracy, **18.91 percentage points**. Removing eccentricity had the second-largest effect.

## Conclusions and limitations

Longer baselines improved recovery across the grid, but highly eccentric orbits remained difficult. The 100 trials per configuration measure sensitivity to noise under a fixed schedule. Different cadences, orbital geometries or RV uncertainties could change the thresholds.

The classifier relied most on the true period, which I knew because I simulated the orbits. That limits its use to comparing schedules for assumed orbital parameters. For a star with an unknown period, I’d want to test how well I could predict recovery using only the observation times, measured RVs and their uncertainties.

## Repository guide

### Reports

**[Radial_Velocity_Keplerian_Orbits_Study.pdf](./Radial_Velocity_Keplerian_Orbits_Study.pdf)** is the full 32-page simulation study. It covers all 12 combinations of observing baseline and RV semi-amplitude.

| Pages | What to look for |
|:---|:---|
| 1–7 | Simulation setup and 12 sets of heatmaps showing how median period error changes with P, e and epoch count at fixed baseline and K. |
| 7–8 | Minimum epoch counts for stable recovery across the three baselines. These are the figures summarized above. |
| 9–32 | Paired plots of median error and median error with standard deviation. These show where a small typical error coincides with substantial variation across trials. |

**[Machine Learning with The Joker.pdf](./Machine%20Learning%20with%20The%20Joker.pdf)** is a one-page summary of the classification study. It includes precision, recall and F1 scores for both classes, the random forest feature rankings and the feature removal experiment.

### Notebooks, data and figures

| File | What it contains |
|:---|:---|
| [01_orbit_simulations.ipynb](./01_orbit_simulations.ipynb) | Keplerian RV simulation, observation times, noise generation, posterior sampling and trial summaries. |
| [02_graph_analysis.ipynb](./02_graph_analysis.ipynb) | Calculation of the stable recovery threshold and the code behind the heatmaps and error plots. |
| [03_random_forest_classifier.ipynb](./03_random_forest_classifier.ipynb) | Classifier comparison and random forest analysis. |
| Summary CSVs · [30 days](./Eccentricity_LogCadence_summary_30days.csv) · [100 days](./Eccentricity_LogCadence_summary_100days.csv) · [365 days](./Eccentricity_LogCadence_summary_365days.csv) | One row per configuration with median period error, standard deviation, 90th percentile and interquartile range. |
| Heatmaps · [30 days](./Stable_MinimumEpochs_30days_1Percent.png) · [100 days](./Stable_MinimumEpochs_100days_1Percent.png) · [365 days](./Stable_MinimumEpochs_365days_1Percent.png) | Full-resolution minimum epoch counts by P, e and K. |
| [Feature_Removal_Accuracy.png](./Feature_Removal_Accuracy.png) | Grouped cross-validation accuracy with all five inputs and with each input removed. |

**Data note.** The summary column `Successful_Trials` counts trials where The Joker returned samples. Reconstructing the reliability labels requires the individual trial errors, which the simulation notebook writes to separate CSVs.

**Method reference.** Price-Whelan et al. (2017), [The Joker: A Custom Monte Carlo Sampler for Binary-star and Exoplanet Radial Velocity Data](https://doi.org/10.3847/1538-4357/aa5e50), *The Astrophysical Journal*, 837, 20.
