# Data Engineering Labs

This is a growing collection of hands-on data engineering labs. More labs will be added as the course progresses.

## Current labs

Lab 3 focuses on importing and cleaning retail records from multiple sources. Lab 4 uses the same 20-order e-commerce dataset across three notebooks so you can compare how different libraries visualize the same data.

| Lab | Notebook | What you'll practice |
| --- | --- | --- |
| 3 | [Data acquisition and wrangling](Data%20Acquisition%20Lab3/Data_Acquisition_and_Exploratory_Visualization_Lab-v2.ipynb) | Read CSV, JSON, and XML with pandas, preserve leading zeros in ZIP codes, and handle malformed order records. |
| 4 | [Matplotlib](Ploting%20LAB%204/Matplotlib_Visualization_Lab-v2.ipynb) | Plot order amounts and profit margins over time, arrange subplots, and style lines. |
| 4 | [Plotly](Ploting%20LAB%204/Plotly_Visualization_Lab.ipynb) | Build interactive charts and compare order metrics side by side. |
| 4 | [Seaborn](Ploting%20LAB%204/Seaborn_Visualization_Lab.ipynb) | Explore patterns in orders with statistical plots and apply a consistent chart theme. |

## Run the labs

From the project root in Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab lxml
.\.venv\Scripts\python.exe -m jupyterlab
```

In JupyterLab, open a notebook from its lab folder and run the cells from top to bottom. Keep the datasets beside the notebooks: the examples load them by filename. Complete each `TODO` before running its self-check.
