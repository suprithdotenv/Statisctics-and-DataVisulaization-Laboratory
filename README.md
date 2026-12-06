# Statistics and Data Visualization Laboratory

Laboratory programs for the Probability and Statistics for Machine Learning course, written in Python (Jupyter notebooks) with one web application.

## Repository layout

```
LabProgram/
    LabProgram1.ipynb      Probability, conditional probability and Bayes' theorem
    LabProgram2.ipynb      Discrete distributions: Binomial, Poisson and Geometric
    Labprogram3.ipynb      Continuous distributions: Normal, Exponential and CLT
    LabProgram4.ipynb      Curve fitting by the method of least squares
    LabProgram5.ipynb      Correlation analysis and lines of regression (with EV range exercise)
    LabProgram6.ipynb      Sampling distributions, Z-test and confidence intervals
LabApplication/
    application.html       Program 3 web application (open in a browser)
    app.py                 Streamlit app for the discrete distributions of Program 2
```

## Experiments

| No. | Title | File |
|-----|-------|------|
| 1 | Probability computation, conditional probability and Bayes' theorem | `LabProgram/LabProgram1.ipynb` |
| 2 | Discrete probability distributions: Binomial, Poisson and Geometric | `LabProgram/LabProgram2.ipynb` |
| 3 | Continuous probability distributions: industry applications (web application) | `LabApplication/application.html`, `LabProgram/Labprogram3.ipynb` |
| 4 | Curve fitting by the method of least squares | `LabProgram/LabProgram4.ipynb` |
| 5 | Correlation analysis and lines of regression | `LabProgram/LabProgram5.ipynb` |
| 6 | Sampling distributions, Z-test and confidence intervals | `LabProgram/LabProgram6.ipynb` |

### Program 1 - Probability, Conditional Probability and Bayes' Theorem
Simulate and visualize probability experiments, verify the addition rule, compute conditional probabilities and apply Bayes' theorem.
Exercises: three coin tosses, a single die, two dice, the addition rule with dice, the law of large numbers (10,000 tosses, log x-axis), P(A|B) for a die, a medical test and spam classification.

### Program 2 - Discrete Probability Distributions
Binomial, Poisson and Geometric distributions: mean, variance, moments, PMF and CDF values, simulation and PMF plots.

### Program 3 - Continuous Probability Distributions: Industry Applications
An interactive web application with three modules: Normal distribution (manufacturing quality control), Exponential distribution (cloud request inter-arrival time) and the Central Limit Theorem (warehouse processing time). Each module has input parameters, formulas, live calculations, a chart and an interpretation. The exponential module takes the arrival rate in requests per minute and the times in seconds, and also computes P(T > t2 | T > t1) to show the memoryless property.
`Labprogram3.ipynb` contains the supporting Python simulations.

### Program 4 - Curve Fitting by the Method of Least Squares
Linear, quadratic, exponential and power curves fitted to data and compared using R². The exercise changes one setting at a time (noise level, polynomial degree, sign of the exponent, power exponent) and adds a training/testing split to check generalization.

### Program 5 - Correlation Analysis and Lines of Regression
Pearson and Spearman correlation and the two regression lines, with a residual plot. The exercise predicts the driving range of an electric vehicle from its battery charge: correlation, simple linear regression, prediction at 75% charge, and evaluation with MSE and R².

### Program 6 - Sampling Distributions, Z-Test and Confidence Intervals
Standard error and the sampling distribution of the mean, confidence intervals at 90%, 95% and 99%, a one-sample Z-test for a mean and a Z-test for a proportion.

## Running the programs

Python 3 with the following packages:

```
pip install numpy scipy matplotlib pandas seaborn statsmodels scikit-learn jupyter
```

Open any notebook with `jupyter notebook` and run all cells. The Streamlit app additionally needs `streamlit` and `altair`:

```
streamlit run LabApplication/app.py
```

`LabApplication/application.html` needs no installation; open it in a browser (it loads Chart.js from a CDN, so an internet connection is required).
