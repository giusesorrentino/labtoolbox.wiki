This module provides utility functions for statistical calculations, data formatting, and visualization support within the `LabToolbox` package. It includes custom implementations of mean, covariance, and variance, as well as tools for formatting results and generating LaTeX tables.

### `LabToolbox.utils.my_mean`

**Description**:  
Calculates the weighted mean of an array using provided weights.

**Parameters**:  
- `x` (*array-like*): Input array of values.  
- `w` (*array-like*): Array of weights corresponding to each value in `x`.

**Returns**:  
- (*float*): Weighted mean of the input array.

---

### `LabToolbox.utils.my_cov`

**Description**:  
Computes the weighted covariance between two arrays.

**Parameters**:  
- `x` (*array-like*): First input array.  
- `y` (*array-like*): Second input array.  
- `w` (*array-like*): Array of weights corresponding to each pair of values in `x` and `y`.

**Returns**:  
- (*float*): Weighted covariance between `x` and `y`.

---

### `LabToolbox.utils.my_var`

**Description**:  
Computes the weighted variance of an array.

**Parameters**:  
- `x` (*array-like*): Input array of values.  
- `w` (*array-like*): Array of weights corresponding to each value in `x`.

**Returns**:  
- (*float*): Weighted variance of the input array.

---

### `LabToolbox.utils.my_line`

**Description**:  
Generates a linear function $y = mx + c$ for given $x$ values.

**Parameters**:  
- `x` (*array-like*): Input array of independent variable values.  
- `m` (*float, optional*): Slope of the line. Defaults to `1`.  
- `c` (*float, optional*): Intercept of the line. Defaults to `0`.

**Returns**:  
- (*numpy.ndarray*): Array of `y` values computed as $mx + c$.

---

### `LabToolbox.utils.y_estrapolato`

**Description**:  
Computes the extrapolated `y` values and their uncertainties for a linear model, accounting for covariance between slope and intercept.

**Parameters**:  
- `x` (*array-like*): Input array of independent variable values.  
- `m` (*float*): Slope of the linear model.  
- `c` (*float*): Intercept of the linear model.  
- `sigma_m` (*float*): Uncertainty on the slope.  
- `sigma_c` (*float*): Uncertainty on the intercept.  
- `cov_mc` (*float*): Covariance between slope and intercept.

**Returns**:  
- (*tuple*): Tuple `(y, uy)` where:  
  - `y` (*numpy.ndarray*): Extrapolated `y` values.  
  - `uy` (*numpy.ndarray*): Uncertainties on the extrapolated `y` values.

---

### `LabToolbox.utils.format_result`

**Description**:  
Rounds a value and its uncertainty to consistent significant figures based on the uncertainty's order of magnitude.

**Parameters**:  
- `data` (*float*): Central value to be rounded.  
- `data_err` (*float*): Uncertainty to be rounded.

**Returns**:  
- (*tuple*): Tuple `(rounded_mean, rounded_sigma)` containing the rounded value and uncertainty.

**Notes**:  
- Raises `ValueError` if `data_err` is zero.

---

### `LabToolbox.utils.format_value_auto`

**Description**:  
Automatically formats a value and its uncertainty into a LaTeX-compatible string, applying scientific notation or fixed precision based on the uncertainty's magnitude.

**Parameters**:  
- `val` (*float*): Central value to format.  
- `err` (*float*): Uncertainty to format.  
- `unit` (*str, optional*): Unit of measurement to append. Defaults to `None`.  
- `scale` (*int, optional*): Scaling factor (e.g., `10**scale`). Defaults to `0`.

**Returns**:  
- (*str*): Formatted string in LaTeX syntax (e.g., `(1.23 \pm 0.04) m`).

**Notes**:  
- Handles cases where `err` is zero, `NaN`, or infinite by returning the value alone.  
- Applies scientific notation for large or small values.

---

### `LabToolbox.utils.PrintResult`

**Description**:  
Prints a formatted string in the "mean ± sigma" format, with sigma rounded to two significant figures and mean rounded consistently.

**Parameters**:  
- `value` (*float*): Value of the variable.  
- `err` (*float*): Uncertainty of the variable.  
- `name` (*str, optional*): Name of the variable to display before the value. Defaults to an empty string.  
- `unit` (*str, optional*): Unit of measurement to display after the value. Defaults to an empty string.

**Returns**:  
- (*None*): Prints the formatted string directly.

**Notes**:  
- Raises `ValueError` if `err` is zero.  
- Includes a relative uncertainty percentage if the value is non-zero.

---

### `LabToolbox.utils.to_latex_table`

**Description**:  
Writes a LaTeX-formatted table to a file with a caption, label, and predefined styling.

**Parameters**:  
- `data` (*list of list of str or float*): The content of the table, organized as a list of rows.  
- `header` (*list of str*): List of column names to appear in the header of the table.  
- `filename` (*str*): Path to the output `.tex` file (e.g., `'table.tex'`).  
- `caption` (*str*): Caption text of the table.  
- `label` (*str*): Label used for referencing the table in LaTeX.

**Notes**:  
- Assumes all elements of `data` and `header` are convertible to strings.  
- Does not escape LaTeX special characters; input should be LaTeX-safe.

---

### `LabToolbox.utils.noise`

**Description**:  
Generates an array of random noise samples from a normal distribution.

**Parameters**:  
- `n` (*int*): Number of samples to generate.  
- `std` (*float*): Standard deviation of the normal distribution.

**Returns**:  
- (*numpy.ndarray*): Array of `n` random samples with mean 0 and standard deviation `std`.

### `LabToolbox.utils.staralt`

**Description**:  
Plot the altitude (elevation) of a celestial object over the course of a night, with optional plotting of the Moon's altitude and illumination. The function uses `astropy` to compute the altitude of the target object and the Moon (if enabled) for a specified location and date, generating a visualization of their elevation as a function of time.

**Parameters**:  
- `obj` (*str*): Name or IAU identifier of the target object (resolvable via `astropy`).  
- `location_coords` (*tuple*): Tuple of (longitude, latitude, elevation [m], UTC offset in hours).  
- `date` (*str*): Date in 'YYYY-MM-DD' format.  
- `moon` (*bool, optional*): Whether to plot the Moon's altitude. Default is `True`.  
- `time_range` (*tuple of str, optional*): Start and end time (UTC) in 'HH:MM' format. If `None`, uses sunset to sunrise. Default is `None`.  
- `loctitle` (*str, optional*): Title of the location to be displayed in the plot. If `None`, the coordinates will be used. Default is `None`.  
- `notshow` (*tuple of str, optional*): Tuple of strings specifying which information to exclude from the title. If `"all"` is provided, the title is not shown at all. Possible values include `"location"` and `"date"`. Default is `None` (all information included).

**Returns**:  
- (*None*): The function generates a plot of the altitude (in degrees) of the specified celestial object (and optionally the Moon) as a function of time (UTC).

**Notes**:   
If the target object is never above the horizon during the specified time range, a warning is issued.  

**Example**:  
```python
>>> starlat("Vega", (11.0, 43.0, 500, 2), "2025-06-15", moon=True, time_range=("18:00", "06:00"), loctitle="My Observatory")
```
---

This documentation will be updated as additional modules and functions are added to the `LabToolbox` package. For contributions or issues, please refer to the GitHub repository.