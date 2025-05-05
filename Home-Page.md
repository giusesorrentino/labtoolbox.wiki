# LabToolbox Wiki

Welcome to the **LabToolbox Wiki**, the official documentation for the `LabToolbox` Python package. This package is designed to streamline data analysis and visualization tasks, with a particular focus on experimental physics and related scientific fields. It provides a comprehensive suite of tools for curve fitting, uncertainty propagation, signal processing, statistical analysis, and plotting, making it an invaluable resource for researchers, students, and professionals.

## Overview

`LabToolbox` is built to simplify complex data analysis workflows by offering robust, user-friendly functions that integrate seamlessly with popular scientific Python libraries such as `numpy`, `scipy`, `matplotlib`, `statsmodels`, `emcee`, and `lmfit`. The package emphasizes precision and flexibility, supporting tasks such as:

- **Curve Fitting**: Perform weighted least squares (WLS) and ordinary least squares (OLS) regression, as well as general-purpose model fitting and bootstrap analysis.
- **Uncertainty Propagation**: Compute uncertainties using numerical derivatives, Monte Carlo simulations, or advanced methods via the `uncertainty_class` library.
- **Signal Processing**: Analyze signals with power spectrum computation, Fourier series approximations, and harmonic decomposition.
- **Statistical Analysis**: Generate histograms, assess Gaussianity, analyze residuals, remove outliers, and perform Bayesian parameter estimation with MCMC.
- **Data Formatting and Visualization**: Create LaTeX-compatible tables, format results with proper significant figures, and produce publication-quality plots.

Whether you're fitting experimental data, propagating uncertainties, or analyzing periodic signals, `LabToolbox` provides the tools you need to achieve accurate and reproducible results.

## Modules

The `LabToolbox` package is organized into several modules, each tailored to specific analysis tasks:

- **`fit.py`**: Tools for linear and non-linear curve fitting, including WLS, OLS, and bootstrap methods.  
- **`uncertainty.py`**: Functions for uncertainty propagation using numerical derivatives, Monte Carlo simulations, and external libraries.  
- **`utils.py`**: Utility functions for statistical calculations, data formatting, and LaTeX table generation.  
- **`signals.py`**: Signal processing tools for power spectrum analysis, Fourier series approximations, and harmonic decomposition.  
- **`stats.py`**: Statistical analysis functions for histogram generation, residual analysis, synthetic data generation, outlier removal, and Bayesian inference.

Each module is documented in detail, with descriptions of functions, parameters, return values, and usage notes. Navigate to the respective module pages for comprehensive information.

## Getting Started

To begin using `LabToolbox`, ensure you have Python installed along with the required dependencies (`numpy`, `scipy`, `matplotlib`, etc.). You can install `LabToolbox` via pip (if available) or by cloning the repository from GitHub.

```bash
pip install LabToolbox
```

## Contributing

`LabToolbox` is an open-source project, and contributions are welcome! If you encounter issues, have suggestions for new features, or want to contribute code, please visit the [GitHub repository](https://github.com/giusesorrentino/LabToolbox).

## Contact

For questions, bug reports, or feature requests, please open an issue on the GitHub repository or contact the maintainers at [sorrentinogiuse@icloud.com](mailto:sorrentinogiuse@icloud.com).

---

This wiki is continuously updated to reflect the latest features and improvements in `LabToolbox`. Explore the module documentation to discover the full capabilities of the package, and happy analyzing!