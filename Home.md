# Welcome to the ePydemiology wiki!

The ePydemiology package is a library of Python functions that was originally written to simplify some commonly-encountered data wrangling and analysis requirements of [SAVSNET](http://www.savsnet.co.uk) (the Small Animal Veterinary Surveillance Network) or to accompany teaching of basic epidemiology for veterinary undergraduate research projects. The functions make extensive use of Pandas dataframes as the option of choice for handling data. If the functions are useful, please feel free to use them.

The following functions are available:

## Loading and retrieving data

**[1. Load data from a named cell range in an Excel workbook](https://github.com/lvphj/epydemiology/wiki/Load-data-from-a-named-cell-range-in-an-Excel-workbook)**

```python
myDF = epy.phjReadDataFromExcelNamedCellRange()
```

**[2. Connect to databases](https://github.com/lvphj/epydemiology/wiki/Connect-to-databases)**

```python
myConn = epy.phjConnectToDatabase()
```

**[3. Load data from a MySQL or SQL SERVER database](https://github.com/lvphj/epydemiology/wiki/Load-data-from-a-MySQL-or-SQL-SERVER-database)**

```python
myDF = epy.phjGetDataFromDatabase()
```

## Miscellaneous functions

**[4. Load text from a text file or argument into a Python string variable](https://github.com/lvphj/epydemiology/wiki/Load-text-from-a-text-file-or-argument-into-a-Python-string-variable)**

```python
myString = epy.phjGetStrFromArgOrFile()
```

**[5. Load text from a text file (e.g. a SQL query or regular expression) into a Python string variable](https://github.com/lvphj/epydemiology/wiki/Load-text-from-a-text-file-into-a-Python-string-variable)**

```python
myString = epy.phjReadTextFromFile()
```

**[6. Create a named group regex from individual regexes](https://github.com/lvphj/epydemiology/wiki/Create-a-named-group-regex-from-individual-regexes)**

```python
myRegexStr = epy.phjCreateNamedGroupRegex()
```
or, if ```phjRegexPreCompile``` is set to ```True```:

```python
myCompiledRegexObj = epy.phjCreateNamedGroupRegex()
```

**[7. Find regular expression named-group matches in a dataframe column](https://github.com/lvphj/epydemiology/wiki/Find-regular-expression-named-group-matches)**

```python
myDF = epy.phjFindRegexNamedGroups()
```

**[8. Identify the maximum level of taxonomic detail in a classification](https://github.com/lvphj/epydemiology/wiki/Identify-the-maximum-level-of-taxonomic-detail-in-a-categorisation)**

```python
myDF = epy.phjMaxLevelOfTaxonomicDetail()
```

**[9. Reverse map a categorical variable based on dictionary values](https://github.com/lvphj/epydemiology/wiki/Reverse-map-a-categorical-variable-based-on-dictionary-values)**

```python
myDF = epy.phjReverseMap()
```

**[10. Retrieve unique values from dataframes](https://github.com/lvphj/epydemiology/wiki/Retrieve-unique-values-from-dataframes)**

```python
myDF = epy.phjRetrieveUniqueFromMultiDataFrames()
```

**[11. Update dataframe with new values](https://github.com/lvphj/epydemiology/wiki/Update-dataframe-with-new-values)**

```python
myDF = epy.phjUpdateLUT()
```

## Matrix functions

**[12. To convert columns of binary data to a square matrix containing co-occurrences](https://github.com/lvphj/epydemiology/wiki/Convert-columns-of-binary-data-to-a-square-matrix-containing-co-occurrences)**

```python
myArr = epy.phjBinaryVarsToSquareMatrix()
```

**[13. To convert a long dataframe to wide format containing binary variables](https://github.com/lvphj/epydemiology/wiki/Convert-long-dataframe-to-wide-format-containing-binary-variables)**

```python
myDF = epy.phjLongToWideBinary()
```

## Plotting proportions

**[14. To calculate and plot a series of binomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateBinomialProportions()
```

**[15. To calculate and plot multinomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateMultinomialProportions()
```

**[16. To calculate binomial confidence intervals in summary table](https://github.com/lvphj/epydemiology/wiki/Calculate-binomial-confidence-intervals-in-summary-table)**

```python
myDF = epy.phjCalculateBinomialConfInts()
```

**[17. To convert a disease summary table to a dataframe of binary outcomes](https://github.com/lvphj/epydemiology/wiki/Convert-a-disease-summary-table-to-a-dataframe-of-binary-outcomes)**

```python
myDF = epy.phjSummaryTableToBinaryOutcomes()
```

**[18. To plot annual disease trend](https://github.com/lvphj/epydemiology/wiki/Plot-annual-disease-trend)**

```python
myDF = epy.phjAnnualDiseaseTrend()
```

## Postcode-related functions

**[19. To clean UK postcodes](https://github.com/lvphj/epydemiology/wiki/Clean-UK-postcodes)**

```python
myDF = epy.phjCleanUKPostcodeVariable()
```

**[20. To add a postcode variable formatted to 7 characters](https://github.com/lvphj/epydemiology/wiki/Add-a-postcode-variable-formatted-to-7-characters)**

```python
myDF = epy.phjPostcodeFormat7()
```

## Generating case-control datasets

**[21. To generate a matched or unmatched case-control dataset](https://github.com/lvphj/epydemiology/wiki/Generate-or-select-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjGenerateCaseControlDataset()
```

**[22. To select matched or unmatched case-control data](https://github.com/lvphj/epydemiology/wiki/Generate-or-select-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjSelectCaseControlDataset()
```

**[23. To collapse a dataframe based on patient ID variable](https://github.com/lvphj/epydemiology/wiki/Collpase-on-patient-ID)**

```python
myDF = epy.phjCollapseOnPatientID()
```

## Clean data

**[24. To parse data variables](https://github.com/lvphj/epydemiology/wiki/Parse-data-variables)**

```python
myDF = spy.phjParseDateVar()
```

## Explore data

**[25. To view a plot of log odds against mid-points of categories of a continuous variable](https://github.com/lvphj/epydemiology/wiki/View-a-plot-of-log-odds-against-mid-points-of-categories-of-a-continuous-variable)**

```python
myOddsRatioTable = epy.phjViewLogOdds()
```

**[26. To categorise a continuous variable using predefined breaks, quantiles or optimised break positions](https://github.com/lvphj/epydemiology/wiki/Categorise-a-continuous-variable-using-predefined-breaks,-quantiles-or-optimised-break-positions)**

```python
myDF = epy.phjCategoriseContinuousVariable()
```
or, if ```phjReturnBreaks``` is set to ```True```:

```python
myDF,myBreaks = epy.phjCategoriseContinuousVariable()
```

## Epidemiology-related functions

**[27. To calculate odds and odds ratios for case-control studies](https://github.com/lvphj/epydemiology/wiki/Calculate-odds-and-odds-ratios-for-case-control-studies)**

```python
myDF = epy.phjOddsRatio()
```

**[28. To calculate relative risks for cross-sectional or longitudinal studies](https://github.com/lvphj/epydemiology/wiki/Calculate-relative-risks-for-cross-sectional-or-longitudinal-studies)**

```python
myDF = epy.phjRelativeRisk()
```

## Select data

**[29. Select case-control dataset](https://github.com/lvphj/epydemiology/wiki/Select-case-control-dataset)**

```python
func
```

**[30. Generate case-control dataset](https://github.com/lvphj/epydemiology/wiki/Generate-case-control-dataset)**

```python
func
```

**[31. Collapse on patient ID](https://github.com/lvphj/epydemiology/wiki/Collapse-on-patient-ID)**

```python
func
```
