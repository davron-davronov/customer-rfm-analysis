# Customer retention · RFM

[Download ZIP](https://github.com/davron-davronov/customer-rfm-analysis/archive/refs/heads/main.zip) · [Dataset](data/Global_Superstore2.csv) · [Source](data/SOURCE.md)

[Русский](README.md) · [Python](analysis.py) · [Notebook](analysis.ipynb) · [Report in Russian](reports/analysis.pdf)

234 of 1,590 customer IDs account for 24.04% of sales and exceed 36 days since purchase with at least median spend. Validate IDs before testing reminders.

![Overview](reports/chart1.png)

## Run

Extract the ZIP first. The source CSV is included. On Windows with Python 3.10, double-click run.bat. It creates a virtual environment, installs dependencies and runs the analysis and tests. Internet access is required for package installation. Alternatively, from the project directory in a Python 3.10 virtual environment:

```sh
python -m pip install -r requirements.txt
python run.py
```

Results are in reports/. PDF and Excel files are snapshots. To use the optional notebook, install JupyterLab separately.
