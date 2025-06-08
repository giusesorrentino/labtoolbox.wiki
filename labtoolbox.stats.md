This module contains functions for statistical analysis, including histogram plotting with Gaussianity tests, residual analysis, data sampling, outlier removal, Bayesian parameter estimation, model comparison, mean calculations, linear fitting, and general-purpose model fitting. It integrates with libraries such as `numpy`, `scipy`, `statsmodels`, `emcee`, and `matplotlib` for robust statistical computations and visualizations.

## `labtoolbox.stats.hist`

**Description**:  
Plots the histogram of a dataset and assesses its Gaussianity using statistical indicators and a Shapiro-Wilk test. The function visualizes the empirical distribution, overlays a Gaussian curve, and reports skewness, kurtosis, and the p-value from the normality test.

**Parameters**:  
- `data` (*array-like*): Numerical data representing the variable of interest.  
- `data_err` (*scalar or array-like or None*): Array of uncertainties associated with each element of `data`. If `None`, uncertainties are not included in the computation of the effective standard deviation.  
- `scale` (*int, optional*): Scaling exponent for `data` and `data_err` (default is `0`). For example, `scale = -2` rescales the inputs by 1e2.  
- `bins` (*int or str, optional*): Number of bins or binning strategy passed to `matplotlib.pyplot.hist`. Defaults to `"auto"`.  
- `label` (*str, optional*): Label for the x-axis, typically the name of the variable.  
- `unit` (*str, optional*): Unit of measurement for the x-axis variable (e.g., "cm"). If provided, it will be displayed in the axis label and summary output.  
- `verbose` (*bool, optional*): If `True`, prints a formatted table of statistical results. Default is `True`.

**Returns**:  
- `mean` (*float*): Arithmetic mean of the scaled data.  
- `sigma` (*float*): Effective standard deviation of the distribution, accounting for both the empirical spread and uncertainties (if provided).  
- `skewness` (*float*): Skewness of the distribution.  
- `kurtosis` (*float*): Kurtosis of the distribution.  
- `p_value` (*float*): p-value from the Shapiro-Wilk test for normality.

> **Notes**:  
> - The effective standard deviation is computed as `np.sqrt(data.std()**2 + np.sum(data_err**2)/len(data_err))` if `data_err` is provided.  
> - The function rescales both `data` and `data_err` by `10**scale` for display purposes, but all statistics are computed on the scaled data.  

---

## `labtoolbox.stats.analyze_residuals`

**Description**:  
This function is deprecated and will be removed in a future release. Use `labtoolbox.stats.residuals` instead.

**Parameters**:  
- `*args`: Variable positional arguments (see `residuals` documentation).  
- `**kwargs`: Variable keyword arguments (see `residuals` documentation).

**Returns**:  
- See `labtoolbox.stats.residuals` for return values.

> **Notes**:  
> - Emits a `DeprecationWarning` and redirects to `labtoolbox.stats.residuals`.

---

## `labtoolbox.stats.residuals`

**Description**:  
Analyzes and visualizes the residuals of the quantity of interest, including histogram, Gaussianity test, and autocorrelation test (Durbin-Watson statistic).

**Parameters**:  
- `data` (*array-like*): Measured data points.  
- `expected_data` (*array-like*): Expected values to compare with `data` (e.g., from a model, theoretical prediction, or fit).  
- `data_err` (*array-like*): Uncertainties associated with each data point in `data`.  
- `scale` (*int, optional*): Scaling exponent applied to all quantities (e.g., `scale = -2` scales meters to centimeters). Default is `0`.  
- `unit` (*str, optional*): Unit of measurement of the data (e.g., `"cm"` or `"s"`). Used for labeling axes. Default is an empty string.  
- `bins` (*int or str, optional*): Number of bins or binning strategy passed to `matplotlib.pyplot.hist`. Default is `"auto"`.  
- `confidence` (*float, optional*): Confidence factor for visualizing bounds (e.g., `confidence = 2` draws ±2σ bounds). Default is `2`.  
- `norm` (*bool, optional*): If `True`, residuals will be normalized. Default is `False`.  
- `verbose` (*bool, optional*): If `True`, prints a formatted table of statistical results. Default is `True`.

**Returns**:  
- `mean` (*float*): Mean value of the residuals, after applying the specified scale.  
- `sigma` (*float*): Estimated standard deviation of the residuals, weighted by `data_err`.  
- `skewness` (*float*): Skewness (third standardized moment) of the residual distribution.  
- `kurtosis` (*float*): Excess kurtosis (fourth standardized moment minus 3) of the residual distribution.  
- `p_value` (*float*): p-value from the Shapiro–Wilk normality test.  
- `dw` (*float*): Durbin–Watson statistic for testing autocorrelation in the residuals.

> **Notes**:  
> - The residuals are computed as `resid = data - expected_data`, and scaled by `10**scale`.  
> - The Shapiro–Wilk test assesses normality: `p_value >= 0.05` indicates consistency with a normal distribution.  
> - The Durbin–Watson statistic detects autocorrelation: values ≈ 2 suggest no autocorrelation, < 1.5 suggest positive autocorrelation, and > 2.5 suggest negative autocorrelation.

---

## `labtoolbox.stats.samples`

**Description**:  
Generates synthetic data from common probability distributions. This function is deprecated; consider using `scipy.stats` instead.

**Parameters**:  
- `n` (*int*): Number of data points to generate.  
- `distribution` (*{'normal', 'uniform', 'exponential', 'poisson', 'binomial', 'gamma', 'beta', 'lognormal', 'weibull', 'chi2', 't'}, optional*): Type of distribution to sample from. Default is `'normal'`.  
- `**params` (*dict*): Distribution-specific parameters (e.g., `mu` and `sigma` for `'normal'`).

**Returns**:  
- `data` (*ndarray*): Array of length `n` with samples drawn from the specified distribution.

> **Notes**:  
> - Emits a `DeprecationWarning` and suggests using `scipy.stats`.  
> - Specific parameters are required based on the chosen distribution (e.g., `mu` and `sigma` for `'normal'`).

---

## `labtoolbox.stats.remove_outliers`

**Description**:  
Removes outliers from a data array according to the specified method.

**Parameters**:  
- `data` (*array-like*): Observed data.  
- `data_err` (*array-like, optional*): Uncertainties on the data. Necessary if comparing with `'expected'`.  
- `expected` (*array-like, optional*): Expected values for the data. If provided, the `'zscore'` method is automatically used.  
- `method` (*str, optional*): Method to use (`"zscore"`, `"mad"`, or `"iqr"`). Default: `"zscore"`.  
- `threshold` (*float, optional*): Threshold value to identify outliers. Default: `3.0`.

**Returns**:  
- `data_clean` (*ndarray*): Data without outliers.

---

## `labtoolbox.stats.posterior`

**Description**:  
Performs a Bayesian parameter estimation using MCMC for a user-defined model function.

**Parameters**:  
- `x` (*array-like*): Independent variable data points.  
- `y` (*array-like*): Dependent variable data points to be fitted.  
- `y_err` (*array-like*): Uncertainties of the dependent data `y`. Used for computing chi-squared and log-likelihood in the MCMC sampling. Can be `None`.  
- `f` (*callable*): The model function to fit, in the form `f(x, *params)`.  
- `p0` (*list or array-like*): Initial guess for the M free parameters of the model. Used both for `curve_fit` and to initialize the MCMC walkers. Can be `None`.  
- `burn` (*int, optional*): Number of burn-in steps to discard. Default is `1000`.  
- `steps` (*int, optional*): Total number of MCMC steps for each walker. Default is `5000`.  
- `thin` (*int, optional*): Subsampling factor to reduce autocorrelation. Default is `10`.  
- `maxfev` (*int, optional*): Maximum number of function evaluations for `curve_fit`. Default is `5000`.  
- `verbose` (*bool, optional*): If `True`, prints a formatted table of results. Default is `True`.  
- `names` (*list of str, optional*): Parameter names for the `corner` plot and output. Defaults to `['p0', 'p1', ..., 'pN']`.  
- `prior_bounds` (*list of tuple, optional*): Prior bounds on the parameters as `(min, max)` tuples. Defaults to uninformative priors rejecting non-positive values.  
- `plot_dataset` (*bool, optional*): Draw individual data points. Default is `False`.  
- `plot_density` (*bool, optional*): Draw the density colormap. Default is `False`.  
- `color` (*str, optional*): A `matplotlib` style color for histograms. Default is `'k'`.  
- `**kwargs`: Additional keyword arguments passed to `corner.corner`.

**Returns**:  
- `mle_params` (*ndarray, shape (M,)*): The parameter vector corresponding to the sample with the highest log-probability.  
- `flat_samples` (*ndarray, shape (n_samples, M)*): Flattened MCMC sample chain after burn-in and thinning.

> **Notes**:  
> - Assumes a uniform prior over all parameters, constrained to be strictly positive.  
> - Performance depends on priors, model structure, and sampler convergence.

---

## `labtoolbox.stats.propagate`

**Description**:  
Propagates uncertainty from input arrays to a generic function using the `uncertainty_class` library.

**Parameters**:  
- `func` (*callable*): The base function, in the form `f(x, a)` where `x` is a vector of variables and `a` is a vector of parameters (optional).  
- `x_val` (*list of numpy.array*): List containing the input variable arrays `[x1, x2, ..., xn]`.  
- `x_err` (*list or numpy.array*): List of uncertainties for each variable or a full covariance matrix.  
- `params` (*list or numpy.array, optional*): List or array of constant parameters `[a1, a2, ..., am]`.  
- `method` (*str, optional*): Uncertainty propagation method ('Delta' or 'Monte_Carlo').  
- `MC_sample_size` (*int, optional*): Sample size for the Monte Carlo method.

**Returns**:  
- `f_values` (*numpy.ndarray*): Values of the function calculated at each point `j`.  
- `f_err` (*numpy.ndarray*): Propagated uncertainties on the output function for each point `j`.  
- `confidence_bands` (*tuple of numpy.ndarray*): Lower and upper confidence bands for each point `j`.

---

## `labtoolbox.stats.model_comparison`

**Description**:  
Compares two models using the Bayesian Information Criterion (BIC) to determine the preferred model.

**Parameters**:  
- `x` (*array-like*): Independent variable data points.  
- `y` (*array-like*): Dependent variable data points.  
- `y_err` (*array-like*): Uncertainties on the dependent variable.  
- `f1` (*callable*): First model function to fit.  
- `p0_1` (*array-like*): Initial guess for the parameters of `f1`.  
- `f2` (*callable*): Second model function to fit.  
- `p0_2` (*array-like*): Initial guess for the parameters of `f2`.  
- `burn` (*int, optional*): Number of burn-in steps to discard. Default is `1000`.  
- `steps` (*int, optional*): Total number of MCMC steps. Default is `5000`.  
- `thin` (*int, optional*): Subsampling factor. Default is `10`.  
- `maxfev` (*int, optional*): Maximum number of function evaluations. Default is `5000`.  
- `prior_bounds1` (*list of tuple, optional*): Prior bounds for `f1` parameters.  
- `prior_bounds2` (*list of tuple, optional*): Prior bounds for `f2` parameters.  
- `verbose` (*bool, optional*): If `True`, prints a formatted comparison table. Default is `True`.

**Returns**:  
- `lnB12` (*float*): Natural logarithm of the Bayes factor.  
- `BIC1` (*float*): BIC value for model 1.  
- `BIC2` (*float*): BIC value for model 2.

> **Notes**:  
> - The BIC approximation requires a sample size much larger than the number of parameters.  

---

## `labtoolbox.stats.mean`

**Description**:  
Computes the mean of an input scalar or numpy array, with the specified type of mean.

**Parameters**:  
- `x` (*scalar or array-like*): Input data. Can be a scalar or a numpy array.  
- `kind` (*str or float, optional*): Type of mean to compute (e.g., `'arithmetic'`, `'geometric'`, `'rms'`, or a float for generalized mean). Default is `'arithmetic'`.

**Returns**:  
- `result` (*float*): The computed mean of `x` according to the specified type.

---

## `labtoolbox.stats.lin_fit`

**Description**:  
Performs a linear fit (Weighted Least Squares or Ordinary Least Squares) and displays experimental data along with the regression line and uncertainty band.

**Parameters**:  
- `x` (*array-like*): Values of the independent variable.  
- `y` (*array-like*): Values of the dependent variable.  
- `y_err` (*array-like*): Uncertainties associated with `y` values.  
- `x_err` (*array-like, optional*): Uncertainties associated with `x` values.  
- `fitmodel` (*str, optional*): Fitting model, either `"wls"` or `"ols"`. Default is `"wls"`.  
- `xlabel` (*str, optional*): Label for the x-axis, including units in square brackets. Defaults to `"x [ux]"`.  
- `ylabel` (*str, optional*): Label for the y-axis, including units in square brackets. Defaults to `"y [uy]"`.  
- `xlim` (*tuple, optional*): Limits for the x-axis.  
- `ylim` (*tuple, optional*): Limits for the y-axis.  
- `showlegend` (*bool, optional*): If `True`, displays a legend. Default is `True`.  
- `legendloc` (*str, optional*): Location of the legend. Default is `None`.  
- `log` (*str, optional*): Logarithmic scale option (`'x'`, `'y'`, or `'xy'`). Default is `None`.  
- `xscale` (*int, optional*): Scaling factor for the x-axis. Default is `0`.  
- `yscale` (*int, optional*): Scaling factor for the y-axis. Default is `0`.  
- `mscale` (*int, optional*): Scaling factor for the slope `m`. Default is `0`.  
- `cscale` (*int, optional*): Scaling factor for the intercept `c`. Default is `0`.  
- `m_units` (*str, optional*): Unit for `m`. Default is `""`.  
- `c_units` (*str, optional*): Unit for `c`. Default is `""`.  
- `confidence` (*int, optional*): Residual confidence interval. Default is `2`.  
- `confidencerange` (*bool, optional*): If `True`, shows the 1σ uncertainty band. Default is `True`.  
- `residuals` (*bool, optional*): If `True`, adds a residuals panel. Default is `True`.  
- `norm` (*bool, optional*): If `True`, normalizes residuals. Default is `True`.  
- `verbose` (*bool, optional*): If `True`, prints fit output. Default is `False`.  
- `summary` (*bool, optional*): If `True`, prints a summary report. Default is `True`.

**Returns**:  
- `m` (*float*): Slope of the regression line.  
- `c` (*float*): Intercept of the regression line.  
- `sigma_m` (*float*): Uncertainty on the slope.  
- `sigma_c` (*float*): Uncertainty on the intercept.  
- `chi2_red` (*float*): Reduced chi-square value.  
- `p_value` (*float*): Fit p-value.

> **Notes**:  
> - `xscale` and `yscale` affect only axis scaling, not the fit computation.  
> - LaTeX formatting is embedded in unit strings.

---

## `labtoolbox.stats.model_fit`

**Description**:  
General-purpose fit of multi-parameter functions, with an option to display residuals.

**Parameters**:  
- `x` (*array-like*): Measured values of the independent variable.  
- `y` (*array-like*): Measured values of the dependent variable.  
- `f` (*function*): Function of one variable with `N` free parameters.  
- `x_err` (*array-like, optional*): Uncertainties associated with the independent variable. Default is `None`.  
- `y_err` (*array-like, optional*): Uncertainties associated with the dependent variable. Default is `None`.  
- `p0` (*list, optional*): Initial guess for the model parameters. Default is `None`.  
- `xlabel` (*str, optional*): Label for the x-axis. Defaults to `"x [ux]"`.  
- `ylabel` (*str, optional*): Label for the y-axis. Defaults to `"y [uy]"`.  
- `xlim` (*tuple, optional*): Limits for the x-axis.  
- `ylim` (*tuple, optional*): Limits for the y-axis.  
- `showlegend` (*bool, optional*): If `True`, displays a legend. Default is `True`.  
- `legendloc` (*str, optional*): Location of the legend. Default is `None`.  
- `bounds` (*2-tuple of array-like, optional*): Parameter bounds. Default is `None`.  
- `confidencerange` (*bool, optional*): If `True`, displays the 1σ uncertainty band. Default is `True`.  
- `log` (*str, optional*): Logarithmic scale option (`'x'`, `'y'`, or `'xy'`). Default is `None`.  
- `maxfev` (*int, optional*): Maximum iterations for `curve_fit`. Default is `5000`.  
- `xscale` (*int, optional*): Scaling factor for the x-axis. Default is `0`.  
- `yscale` (*int, optional*): Scaling factor for the y-axis. Default is `0`.  
- `confidence` (*int, optional*): Residual confidence interval. Default is `2`.  
- `residuals` (*bool, optional*): If `True`, adds a residuals panel. Default is `True`.  
- `norm` (*bool, optional*): If `True`, normalizes residuals. Default is `True`.  
- `verbose` (*bool, optional*): If `True`, prints fit details. Default is `True`.

**Returns**:  
- `popt` (*array-like*): Optimal parameters estimated from the fit.  
- `perr` (*array-like*): Uncertainties on the optimal parameters (if `y_err` provided).  
- `chi2_red` (*float*): Reduced chi-square value.  
- `p_value` (*float*): Fit p-value.

> **Notes**:  
> - `xscale` and `yscale` affect only axis scaling, not the fit computation.

---

This documentation will be updated as additional functions are added to the `labtoolbox.stats` module. For contributions or issues, please refer to the relevant GitHub repository.