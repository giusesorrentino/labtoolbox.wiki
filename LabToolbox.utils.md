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