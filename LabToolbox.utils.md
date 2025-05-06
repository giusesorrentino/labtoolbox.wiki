This module provides utility functions for statistical calculations, data formatting, and visualization support within the `LabToolbox` package. It includes custom implementations of mean, covariance, and variance, as well as tools for formatting results and generating LaTeX tables.

## `LabToolbox.utils.PrintResult`

**Description**:  
Prints a formatted string in the "mean ± sigma" format, with sigma rounded to two significant figures and mean rounded consistently.

**Parameters**:  
- `value` (*float*): Value of the variable.  
- `err` (*float*): Uncertainty of the variable.  
- `name` (*str, optional*): Name of the variable to display before the value. Defaults to an empty string.  
- `unit` (*str, optional*): Unit of measurement to display after the value. Defaults to an empty string.

**Returns**:  
- (*None*): Prints the formatted string directly.

---

## `LabToolbox.utils.to_latex_table`

**Description**:  
Writes a LaTeX-formatted table to a file with a caption, label, and predefined styling.

**Parameters**:  
- `data` (*list of list of str or float*): The content of the table, organized as a list of rows.  
- `header` (*list of str*): List of column names to appear in the header of the table.  
- `filename` (*str*): Path to the output `.tex` file (e.g., `'table.tex'`).  
- `caption` (*str*): Caption text of the table.  
- `label` (*str*): Label used for referencing the table in LaTeX.

---

## `LabToolbox.utils.noise`

**Description**:  
Generates an array of random noise samples from a normal distribution.

**Parameters**:  
- `n` (*int*): Number of samples to generate.  
- `std` (*float*): Standard deviation of the normal distribution.

**Returns**:  
- (*numpy.ndarray*): Array of `n` random samples with mean 0 and standard deviation `std`.

---

## `LabToolbox.utils.staralt`

**Description**:  
Plot the altitude (elevation) of a celestial object over the course of a night, with optional plotting of the Moon's altitude and illumination. The function uses `astropy` to compute the altitude of the target object and the Moon (if enabled) for a specified location and date, generating a visualization of their elevation as a function of time.

> **Note**: Coming in future updates!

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

**Example**:  
```python
>>> staralt("Vega", (11.0, 43.0, 500, 2), "2025-06-15", moon=True, time_range=("18:00", "06:00"), loctitle="My Observatory")
```
---

## `LabToolbox.utils.convert`

**Description**:  

> **Note**: Coming in future updates!

**Parameters**: 

**Returns**:

**Example**: 
```python
>>> convert(22.3, "GeV g", "TeV kg")
Input:  22.3 [GeV g]
Output: 2.23e-05 [TeV kg]
np.float64(2.23e-05)
```
---

This documentation will be updated as additional modules and functions are added to the `LabToolbox` package. For contributions or issues, please refer to the GitHub repository.