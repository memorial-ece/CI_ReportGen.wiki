# Install Python 3

The project was built on Python 3. The most recent version of Python can be found at [https://www.python.org/downloads/]

# Dependencies

The project uses the following dependencies:
* Orca (see [https://github.com/plotly/orca])
* Plotly (`pip install plotly`)
* NumPy (`pip install numpy`)
* Pandas (`pip install pandas`)

# Obtain external resources from Alfresco
The project stores indicator data and grades separate from this project. Currently, everything needed to run the project is on the Continuous Improvement Alfresco page. Download the folder called "CI_ReportGen Resources" and replace the CI_ReportGen empty folder with this project. Your directory should look like so:
```
(Main folder, name it whatever you like)
  CI_ReportGen
    ...
  Grades
    Core
      ...
    Co-op
      ...
    ECE
      ...
    ENCM
      ...
    ENCV
      ...
    ENEL
      ...
    ENMC
      ...
    ENPR
      ...
    ONAE
      ...
  Indicators
    ENCV Indicators.xlsx
    ENCM Indicators.xlsx
    ENEL Indicators.xlsx
    ENMC Indicators.xlsx
    ENPR Indicators.xlsx
    ONAE Indicators.xlsx
```
The program will create output directories as required.

