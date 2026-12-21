# Statistics and Data Visualization Laboratory

Lab programs for the III semester course **Statistical Data Analysis & Visualization Lab (1BAIL307A)**. There are eight programs, written as Jupyter notebooks in Python, and two small web applications. All notebooks are saved with their outputs, so the results and graphs can be read directly on GitHub.

The full lab report is in [`Report/SDAV_Lab_Report.pdf`](Report/SDAV_Lab_Report.pdf) (an editable [Word copy](Report/SDAV_Lab_Report.docx) is also there).

## Programs

| No. | Program | File |
|---|---|---|
| 1 | Probability, conditional probability and Bayes' theorem | [LabProgram1.ipynb](LabProgram/LabProgram1.ipynb) |
| 2 | Discrete distributions: Binomial, Poisson and Geometric | [LabProgram2.ipynb](LabProgram/LabProgram2.ipynb), [app.py](LabApplication/app.py) |
| 3 | Continuous distributions: Normal, Exponential and the Central Limit Theorem | [Labprogram3.ipynb](LabProgram/Labprogram3.ipynb), [application.html](LabApplication/application.html) |
| 4 | Curve fitting by the method of least squares | [LabProgram4.ipynb](LabProgram/LabProgram4.ipynb) |
| 5 | Correlation analysis and regression | [LabProgram5.ipynb](LabProgram/LabProgram5.ipynb) |
| 6 | Sampling distributions, Z-test and confidence intervals | [LabProgram6.ipynb](LabProgram/LabProgram6.ipynb) |
| 7 | Student's t-test and Chi-square test | [LabProgram7.ipynb](LabProgram/LabProgram7.ipynb) |
| 8 | Time series: decomposition, smoothing and ARMA modelling | [LabProgram8.ipynb](LabProgram/LabProgram8.ipynb) |

## Running the programs

The notebooks were last run with Python 3.13, NumPy 2.5.5, SciPy 1.18.1, Pandas 3.1.2, Matplotlib 3.11.2, Seaborn 0.13.2, statsmodels 0.15.0 and scikit-learn 1.10.0.

```
git clone https://github.com/suprithdotenv/Statisctics-and-DataVisulaization-Laboratory.git
cd Statisctics-and-DataVisulaization-Laboratory
pip install numpy scipy pandas matplotlib seaborn statsmodels scikit-learn jupyter
jupyter notebook
```

Open a notebook from `LabProgram/` and choose *Run All*. Random numbers use a fixed seed, so the results should match the saved ones. No dataset has to be downloaded.

- **Program 3 web application:** open `LabApplication/application.html` in a browser. It needs an internet connection because Chart.js and Tailwind CSS are loaded from a CDN.
- **Program 2 application:** `pip install streamlit altair`, then `streamlit run LabApplication/app.py`.

## What each program does

### 1. Probability and Bayes' theorem

Lists sample spaces for coins, dice and cards, verifies the addition and multiplication rules, and shows the law of large numbers with 10,000 coin tosses. Bayes' theorem is applied to a medical test.

**Exercise answers**

| Q | Question | Answer |
|---|---|---|
| 1 | Three tosses: exactly 3 heads / exactly 2 heads / at least 1 head | 0.125 / 0.375 / 0.875 |
| 2 | One die: even / odd / more than 4 / 3 or less | 0.5 / 0.5 / 0.3333 / 0.5 |
| 3 | Two dice: sum 7 / sum above 8 / same number / at least one 6 | 0.1667 / 0.2778 / 0.1667 / 0.3056 |
| 4 | Addition rule, A = even, B = more than 3 | 0.5 + 0.5 − 0.3333 = 0.6667, same as the direct count |
| 5 | Law of large numbers, 10,000 tosses | P(H) = 0.4924 at the end, plotted on a log axis |
| 6 | P(A\|B) for the same events | 2/3 = 0.6667 |
| 7 | Disease 2%, sensitivity 95%, false positives 4% | P(Disease\|Positive) = 32.65% |
| 8 | Spam 20%, "offer" in 80% of spam and 10% of other mail | P(Spam\|offer) = 66.67% |

### 2. Discrete distributions

Computes the PMF, CDF, mean, variance, second moment and skewness, compares simulated and theoretical means, and fits each distribution to data. The Poisson fit uses the real horse-kick data of Bortkiewicz.

```
Estimated λ = 0.6100,  sample variance = 0.6110
Chi-square = 0.0628, df = 1, p-value = 0.8021
```

The p-value is large, so the Poisson model is consistent with the data. The notebook ends with one machine learning example for each distribution.

### 3. Continuous distributions

The notebook checks the 68-95-99.7 rule, the memoryless property of the Exponential distribution, moments, and the Central Limit Theorem for three populations. The web application has three modules with live inputs, formulas, a graph and an interpretation:

| Module | Default inputs | Result |
|---|---|---|
| Normal: shaft diameter | μ = 10 mm, σ = 0.05 mm, limits 9.90 to 10.10 mm | 95.45% accepted, 4.55% defective |
| Exponential: cloud requests | 12 requests per minute, t = 5 s | P(T ≤ 5 s) = 63.21% |
| CLT: warehouse time | μ = 15, σ = 5, n = 30, target 16.5 min | P(mean ≤ 16.5) = 94.98% |

The exponential module assumes Poisson arrivals at a constant rate. It describes the time between requests, not the server response time.

### 4. Curve fitting

Fits linear, quadratic, exponential and power curves by least squares. The curves are tried first on generated data and then on real data: yearly CO₂ at Mauna Loa and the orbits of the planets. The quadratic fits CO₂ best (R² = 0.9983), and the power fit gives an exponent of 1.4997, which is Kepler's third law.

**Exercise answers**

| No. | Change | Observation |
|---|---|---|
| 1 | Linear noise 1.5 to 5 | R² falls from 0.9667 to 0.5344 |
| 2 | Linear noise 1.5 to 0 | Perfect fit, R² = 1 |
| 3 | Degree 2 to 1 | Underfitting, R² falls from 0.9812 to 0.4289 |
| 4 | Degree 2 to 15 | Training R² rises to 0.9930, but the curve wiggles (overfitting) |
| 5 | Exponential coefficient 0.8 to −0.8 | Decay curve, R² = 0.9869 |
| 6 | Power exponent 2.3 to 1 | Nearly linear, power and linear R² are 0.9584 and 0.9579 |
| 7 | Training and testing data | Test R²: −0.2814 (degree 1), 0.9158 (degree 2), 0.7745 (degree 15) |

### 5. Correlation and regression

Computes Pearson's r and Spearman's ρ by formula and with SciPy, and finds both regression lines for study hours and marks (r = 0.9988).

**Exercise: predicting EV range from battery charge**

| Task | Answer |
|---|---|
| Pearson r, Spearman ρ | 0.9996, 1.0000 |
| Interpretation | Almost perfect positive linear relation |
| Regression equation | Range = 3.0224 × Charge − 0.9333 |
| Range at 75% charge | 225.75 km |
| MSE, R² | 6.5952 km², 0.9991 (on the training data) |

### 6. Sampling distributions, Z-test and confidence intervals

Compares the simulated standard error with σ/√n, builds 90%, 95% and 99% confidence intervals, and runs two Z-tests.

| Test | Z | p-value | Decision at 5% |
|---|---|---|---|
| Mean, H₀: μ = 50 | 0.4579 | 0.6470 | Fail to reject H₀ |
| Proportion, H₀: p = 0.40 | 1.4434 | 0.1489 | Fail to reject H₀ |

### 7. t-test and Chi-square test

| Test | Statistic | p-value | Decision at 5% |
|---|---|---|---|
| One-sample t, H₀: μ = 70 | 2.1009 (df 11) | 0.0595 | Fail to reject H₀ |
| Two-sample t, H₀: equal means | 2.8649 (df 18) | 0.0103 | Reject H₀ |
| Paired t, blood pressure, one-tailed | −22.5780 (df 9) | 1.55e-09 | Reject H₀ |
| Chi-square, fair die | 5.1600 (df 5) | 0.3967 | Fail to reject H₀ |
| Chi-square, vaccination and infection | 20.2800 (df 1) | 6.69e-06 | Reject H₀ |

The notebook also checks the assumptions of the t-tests.

### 8. Time series analysis

Uses the monthly CO₂ record at Mauna Loa from 1958 to 2001. The steps are decomposition, smoothing (moving average, simple exponential, Holt-Winters), ADF and KPSS tests, choosing an ARMA model by AIC, and a 24-month forecast compared with values that were kept aside.

| Method | MAE (ppm) | RMSE (ppm) |
|---|---|---|
| Seasonal naive | 1.882 | 2.066 |
| Holt-Winters | 0.236 | 0.307 |
| Seasonal ARIMA(1,1,1)(0,1,1)₁₂ | 0.355 | 0.429 |

## Data sources

- **CO₂:** C. D. Keeling and T. P. Whorf, Scripps Institution of Oceanography, included in `statsmodels`.
- **Horse-kick deaths:** L. von Bortkiewicz, *Das Gesetz der kleinen Zahlen*, 1898.
- **Planets:** NASA Planetary Fact Sheet.
- All other data is either given in the lab sheets or simulated in the notebooks.
