# File Setup

The program works based off of the following directory setup:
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
  Histograms
    ENCM
    ENCV
    ENEL
    ENMC
    ENPR
    ONAE
  Missing Data
    ENCM Missing Data.txt
    ENCV Missing Data.txt
    ENEL Missing Data.txt
    ENMC Missing Data.txt
    ENPR Missing Data.txt
    ONAE Missing Data.txt
```
* The `CI_ReportGen` folder is the actual project located here on GitHub
* The `Grades` folder contains sub-directories by discipline that the program searches when finding grades to plot on a histogram (save for the `Core`, `Co-op` and `ECE` directories, which behave as backup search directories if the program does not find the required grades in the respective discipline directory)
* The `Indicators` folder contains all of the indicators information that the program needs to auto-generate a histogram. The indicator spreadsheets inside must be kept up to date for accurate generation
* The program will save histograms to the `Histograms` folder by the discipline it was parsing at the time
* The program will auto-detect any missing data, including missing grades or missing bin ranges, and output what it is missing to the files in the 'Missing Data' directory