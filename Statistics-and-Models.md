# Statistics kit

Describe data, run tests, plan studies, and work the numbers of epidemiology, resampling, and Bayesian updating, with the steps shown so you can follow them.
The kit is new in Beta, so check its answers against your own work while you learn it.

![The Statistics kit describing a column of data, with its summary table](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-statistics-dark.png)

*Light theme: [kit-statistics-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-statistics-light.png)*

## Open the kit

- Open the command palette and type Statistics, or the name of a tool, such as ANOVA, power, or bootstrap. Each tool has its own command.
- The kit is one window with a tab for each tool. The arrow keys move between the tabs, and each tab keeps what you typed.
- Every tool ends with Insert into page: the answer line, the equation, the results table, the worked steps, the plot as a picture, or a live calculation block that reopens the tool with the same inputs. Each table also has its own Insert table button.

## The tools

### Describing data

- **Describe data**: summary statistics with skewness and kurtosis, trimmed and other means, outlier screens (including Grubbs' test), stem-and-leaf displays, frequency tables, grouped data, and category counts.

### Tests

- **ANOVA**: compare the means of groups. It runs one-way ANOVA with Welch's test, checks the assumptions, and compares pairs by Tukey or Games-Howell. It also does two-way, repeated-measures, and mixed designs, and effect sizes with exact intervals.
- **Rank tests**: Mann-Whitney, Wilcoxon signed-rank, the sign test, Kruskal-Wallis with Dunn's tests, Friedman with Conover's and Nemenyi's tests, the Hodges-Lehmann shift, and the two-sample Kolmogorov-Smirnov test, exact for small samples.
- **Tables**: chi-square and G tests with expected counts and residuals, Fisher's exact test, McNemar's test, Cochran's Q, measures of association, the trend test, and the skill scores of a 2 × 2 forecast table.
- **Correlation**: Pearson, Spearman, and Kendall correlations with tests and intervals, correlation matrices with adjusted p-values, partial correlations, and tests that compare 2 correlations.
- **Many tests**: adjusted p-values and q-values, combined p-values, fixed- and random-effects meta-analysis with forest and funnel plots, volcano and Manhattan plots, and printed tables of critical values.

### Epidemiology

- **Epidemiology**: risk and odds ratios with intervals, numbers needed to treat, Mantel-Haenszel strata, diagnostic accuracy and post-test probabilities, incidence rates, and direct and indirect standardization. The US 2000 standard population comes from the National Center for Health Statistics (public domain), and the tool names it under the results.

### Planning and simulation

- **Power**: find the sample size a study needs, or its power. It covers t tests, ANOVA, chi-square, regression, correlations, proportions, and time to event. A curve shows how power grows with the sample size.
- **Resampling**: bootstrap intervals, permutation tests, a sampling-distribution lab, and coin, dice, urn, and random-walk simulations.
- **Bayes**: conjugate updates with credible and highest-density intervals, Bayes factors, grid posteriors from a likelihood you type, a Metropolis sampler, and Bayes tables. Its Bayesian network model solves up to 8 true-or-false nodes: type each node with its parents and P(true) for each parent combination, then the evidence.
- **Design**: random assignment lists, Latin and Williams squares, factorial layouts, samples drawn from a list, stratified estimates, design effects, and margins of error.

## Data

- Most tools take numbers typed or pasted one list to a line. A line may start with a name and a colon, such as `Control: 4, 5, 6`.
- Correlation and two-way ANOVA read a table: paste it, open a CSV or TSV file, or pick a table on the open page, then choose the columns.

## Repeatable random results

- Every random result shows its seed. The same seed gives the same list, sample, or interval on any computer. New seed draws a fresh one.

## Statistical models

Fit models to data and see each answer worked out, step by step. These tools are new in Beta, so check the answers against your own work while you learn them.

![The Statistical models kit fitting a linear regression, with its fit statistics and coefficients](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-stat-models-dark.png)

*Light theme: [kit-stat-models-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-stat-models-light.png)*

### Open the tools

- Open the command palette (Ctrl+K) and type the tool's name, such as "Time series and forecasting", or type "Statistical models" to open the window on its first tab.
- The window has a tab for each tool. Use the arrow keys to move between tabs.
- Paste a table into Data, with the column names on the first line, or open a CSV or TSV file. Then pick the columns each role uses. Every tool has ready-made examples under Example.
- Results, worked steps, assumptions, and pictures update as you type. Insert adds the answer line, the equation, a result table, the steps, the result in words, or a picture to the page you last clicked in. Live calculation block adds a block that keeps the answer and key results, and its Open in tool reopens the tool with the data you typed.
- Tools that use random numbers have a seed, so the same inputs always give the same answer.

### Regression

- **Linear regression** fits a formula such as `y ~ x1 * group + log(z)`, with categorical predictors, interactions, robust or clustered standard errors, diagnostics, intervals for new cases, nested-model F tests, moderation with Johnson-Neyman values, bootstrapped mediation, and a random intercept.
- **Logistic and Poisson regression** fit 0/1, grouped, and count outcomes with odds or rate ratios, likelihood-ratio tests, the ROC curve, and each IRLS step.

### Econometrics and causal inference

- **Panel fixed effects** remove each entity's mean (or each entity's and each period's, or take first differences) and give the within slope with classical or clustered errors.
- **Instrumental variables** run two-stage least squares with the first-stage F, the weak-instrument rule of thumb, and the Durbin-Wu-Hausman test.
- **Difference-in-differences** shows the 2 × 2 table of means and the same effect as a regression interaction, with clustered errors.
- **Event study** gives a coefficient for every period relative to the one before treatment began, with entity and period effects, the group gaps they come from, and a plot with the confidence band to check pre-trends.
- **Regression discontinuity** fits a weighted line on each side of the cutoff, with a triangular or uniform kernel, a binned scatter, and the estimate at other bandwidths.
- **Propensity scores** come from a logistic model and give weighted ATE and ATT, caliper matching, and a balance table of standardized mean differences.
- **Causal diagrams** take arrows such as `Z -> X`, list every minimal back-door adjustment set, flag mediators and descendants that must not be adjusted for, and check a set you type.

### Survival analysis

- **Survival analysis** draws Kaplan-Meier curves with the log-rank or Peto-Peto test, fits Cox proportional hazards models, and builds actuarial life tables.

### Time series

- **Explore** a series with log, difference, seasonal-difference, or moving-average transformations, the ACF and PACF with 95% bands, the Ljung-Box test, and a raw periodogram with its peak cycle length.
- **Decompose** it into trend, season, and remainder, additively or multiplicatively.
- **Exponential smoothing** forecasts by simple, Holt, or Holt-Winters smoothing. Leave a parameter blank to choose it by least squares, and hold out the last values to score the forecasts by MAE, RMSE, MAPE, and MASE.
- **AR and ARIMA** models are fitted by conditional sum of squares, Yule-Walker, or least squares, with forecast intervals from the model's ψ weights.
- **Trend tests** give Mann-Kendall with Sen's slope, and the augmented Dickey-Fuller statistic compared with quantiles simulated from seeded random walks.

### PCA, factors, and clusters

- **Principal components** of the covariance or correlation matrix, with a scree plot, loadings, scores, and a biplot.
- **Exploratory factor analysis** by principal axis factoring with varimax or promax rotation, and parallel analysis to choose how many factors to keep.
- **K-means** clustering from seeded k-means++ starts, with an elbow plot and silhouette widths.
- **Gaussian mixture** fits soft clusters by expectation-maximization from seeded k-means starts, with each row's chance of its cluster, the log-likelihood by round, and BIC to compare numbers of components.
- **Hierarchical clustering** with Ward, average, complete, or single linkage on Euclidean, Manhattan, or correlation distance, drawn as a dendrogram.
- **Clustered heat map** draws the data as shaded cells with the rows and the columns each in their tree's order, so alike rows and alike columns sit together; each cell shows its value too.
- **Multidimensional scaling** draws a map from a table of distances.

### Machine learning lab

- Learn from seeded toy sets (moons, blobs, circles, spirals, or separable groups) or from your own columns, with a seeded train-test split and k-fold cross-validation.
- Models: nearest neighbors, decision trees, naive Bayes, logistic regression, the perceptron, and a small neural network for classes; least squares, ridge, and the lasso for numbers.
- See the confusion matrix, precision, recall, F1, the ROC and precision-recall areas, decision-curve net benefit, decision regions for 2 features, the training loss, tree importances, and coefficient paths.

### Spatial statistics

- **Point patterns** give the mean center, the standard distance, the Clark-Evans ratio with its test, quadrat counts, and Ripley's L with an envelope from random patterns.
- **Spatial autocorrelation** gives Moran's I and Geary's C with normal and permutation tests, and local Moran clusters, using rook, queen, distance-band, nearest-neighbor, inverse-distance, or typed neighbor weights.
- **Interpolation** fits a spherical, exponential, or Gaussian semivariogram and predicts new places by ordinary kriging, with the kriging variance, and by inverse-distance weighting. For the exponential and Gaussian models the reported range is the practical range: the distance where the model reaches 95% of the sill. A textbook range parameter, as in exp(-h/a), is a third of it for the exponential model and the practical range over the square root of 3 for the Gaussian model.
- **Contour maps** show the kriged values, their spread, and the inverse-distance values over a grid around the points.
