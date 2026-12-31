 Recovering Keplerian orbits from radial velocities

*Ashish Kothapalli · Research with Dr. De Lee*

If I have a limited number of nights to observe a star, how much does it matter when I use them?

I explored that question by simulating radial velocity measurements for orbits with known periods. I used **The Joker** to estimate each period from noisy observations, then trained five classifiers to predict which combinations of orbits and observing schedules would give consistent results.

One case stood out to me. For a circular orbit with a 50-day period and a radial velocity semi-amplitude of 500 m/s, **8 observations spread over a year were enough** to keep the median period error below 1% at every observation count I tested. With only a month to observe the same orbit, even 30 observations fell short.

[Orbit study (PDF)](./Radial_Velocity_Keplerian_Orbits_Study.pdf) · [Machine learning results (PDF)](./Machine%20Learning%20with%20The%20Joker.pdf)

## Visualizations

### How many observations were enough?

Each cell shows the smallest number of observations that brought the median period error below 1% and kept it there at every higher count I tested. **>30** means none of the tested counts met that condition. Click either figure to zoom in.

| 30-day observing window | 365-day observing window |
|:---|:---|
| [![30-day heatmap. No 50-day or 100-day orbit met the threshold.](./Stable_MinimumEpochs_30days_1Percent.png)](./Stable_MinimumEpochs_30days_1Percent.png) | [![365-day heatmap. Many circular orbits met the threshold with eight observations.](./Stable_MinimumEpochs_365days_1Percent.png)](./Stable_MinimumEpochs_365days_1Percent.png) |

To find the 50-day example, look at the **bottom-left panel** in each figure, then follow the top row to the column marked 50. Now look down that column in the year-long study. At an eccentricity of 0.7, even 30 observations fell short.

[View the 100-day heatmap](./Stable_MinimumEpochs_100days_1Percent.png)

### Which inputs mattered most to the random forest?

![Removing the true period reduced grouped cross-validation accuracy from 91.07% to 72.16%, the largest drop of any input.](./Feature_Removal_Accuracy.png)

I retrained the random forest five times, leaving out one input at a time. Removing the true orbital period caused the largest drop in accuracy, **18.91 percentage points**. I used six-fold grouped cross-validation so that observing schedules for the same combination of period, eccentricity and semi-amplitude stayed together.

## How I tested period recovery

I simulated **3,024 configurations** with 100 noise realizations each, for **302,400 trials** across three observing windows. Within each configuration, I kept the observing times fixed and added fresh Gaussian noise to the velocities in each trial.

| Parameter | Values tested |
|:---|:---|
| Observing window | 30, 100, 365 days |
| Observations per orbit simulation | 8, 10, 12, 15, 20, 25, 30 |
| True period | 2, 5, 10, 20, 50, 100 days |
| Radial velocity semi-amplitude (K) | 100, 200, 500, 1,000 m/s |
| Eccentricity (e) | 0, 0.1, 0.2, 0.5, 0.7, 0.9 |

I used a logarithmic observing schedule with randomized times within each night and an uncertainty of 30 m/s per measurement. I fixed the inclination at 90°, the argument of periastron at 180° and the initial mean anomaly at 0°.

For each trial, I took the median period from The Joker's posterior samples and calculated its absolute percent error relative to the known period.

## Can a model predict reliable recovery?

A low median error can hide a lot of missed periods. For the machine learning part, I used a stricter rule. I labeled a configuration **reliable** only if at least **90 of 100 trials** recovered the period with less than 1% error.

I split the configurations into 60% training, 20% validation and 20% testing. The random forest had the highest validation accuracy and scored **90.25% on the held-out test set**. The feature-removal plot above uses a separate cross-validation experiment.

| Classifier | Validation accuracy |
|:---|---:|
| **Random forest** | **93%** |
| Support vector classifier | 88% |
| K-nearest neighbors | 85% |
| Logistic regression | 81% |
| Gaussian naive Bayes | 80% |

The biggest limitation is that I already knew the true period in the simulations. That makes the classifier useful for comparing observing plans for a hypothetical orbit. For a newly observed star, I'd want to test how much I could predict from the observation times, velocities and uncertainties alone.

## Working with the notebooks

1. [Simulate the orbits](./01_orbit_simiulations.ipynb). Set `baseline` to 30, 100 or 365 days and run once for each value. Each run writes a trial CSV and a summary CSV, replacing any existing files for that baseline.
2. [Recreate the figures](./02_graph_analysis.ipynb). To skip the simulations, start here with all three `Eccentricity_LogCadence_summary_*days.csv` files in the notebook directory.
3. [Explore the classifiers](./03_random_forest_classifier.ipynb). To reconstruct the reliability labels, count trials with `Percent_Error < 1` for each configuration. The simulation's `Successful_Trials` column only counts trials where The Joker returned samples.
