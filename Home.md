# Welcome to the ePydemiology wiki!

The ePydemiology package is a library of Python functions that was originally written to simplify some commonly-encountered data wrangling and analysis requirements of [SAVSNET](http://www.savsnet.co.uk) (the Small Animal Veterinary Surveillance Network) or to accompany teaching of basic epidemiology for veterinary undergraduate research projects, ensuring that the output of the functions matched the teaching materials. The functions make extensive use of Pandas dataframes as the option of choice for handling data. If the functions are useful, please feel free to use them.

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

**[12. Update LUT to latest values](https://github.com/lvphj/epydemiology/wiki/Update-LUT-to-latest-values)**

```python
myDF = epy.phjUpdateLUTToLatestValues()
```


## Matrix functions

**[13. Convert columns of binary data to a square matrix containing co-occurrences](https://github.com/lvphj/epydemiology/wiki/Convert-columns-of-binary-data-to-a-square-matrix-containing-co-occurrences)**

```python
myArr = epy.phjBinaryVarsToSquareMatrix()
```

**[14. Convert a long dataframe to wide format containing binary variables](https://github.com/lvphj/epydemiology/wiki/Convert-long-dataframe-to-wide-format-containing-binary-variables)**

```python
myDF = epy.phjLongToWideBinary()
```

## Plotting proportions

**[15. Calculate and plot a series of binomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateBinomialProportions()
```

**[16. Calculate and plot multinomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateMultinomialProportions()
```

**[17. Calculate binomial confidence intervals in summary table](https://github.com/lvphj/epydemiology/wiki/Calculate-binomial-confidence-intervals-in-summary-table)**

```python
myDF = epy.phjCalculateBinomialConfInts()
```

**[18. Convert a disease summary table to a dataframe of binary outcomes](https://github.com/lvphj/epydemiology/wiki/Convert-a-disease-summary-table-to-a-dataframe-of-binary-outcomes)**

```python
myDF = epy.phjSummaryTableToBinaryOutcomes()
```

**[19. Plot annual disease trend](https://github.com/lvphj/epydemiology/wiki/Plot-annual-disease-trend)**

```python
myDF = epy.phjAnnualDiseaseTrend()
```

## Postcode-related functions

**[20. Clean UK postcodes](https://github.com/lvphj/epydemiology/wiki/Clean-UK-postcodes)**

```python
myDF = epy.phjCleanUKPostcodeVariable()
```

**[21. Add a postcode variable formatted to 7 characters](https://github.com/lvphj/epydemiology/wiki/Add-a-postcode-variable-formatted-to-7-characters)**

```python
myDF = epy.phjPostcodeFormat7()
```

**[22. Extract Ordnance Survey grid reference from column of free-text and convert to latitude and longitude](https://github.com/lvphj/epydemiology/wiki/Extract-Ordnance-Survey-grid-reference-and-convert-to-longitude-and-latitude)**

```python
myDF = epy.phjConvertOSGridRefToLatLong)
```

**[23. Convert placename conjunctions to lowercase](https://github.com/lvphj/epydemiology/wiki/Convert-placename-conjunctions-to-lowercase)**

```python
myDF = epy.phjSetPlacenameConjunctionsToLower)
```

## Select data

**[24. Generate a matched or unmatched case-control dataset](https://github.com/lvphj/epydemiology/wiki/Generate-or-select-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjGenerateCaseControlDataset()
```

**[25. Select matched or unmatched case-control data](https://github.com/lvphj/epydemiology/wiki/Generate-or-select-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjSelectCaseControlDataset()
```

**[26. Collapse a dataframe based on patient ID variable](https://github.com/lvphj/epydemiology/wiki/Collpase-on-patient-ID)**

```python
myDF = epy.phjCollapseOnPatientID()
```

## Clean data

**[27. Parse date variables](https://github.com/lvphj/epydemiology/wiki/Parse-date-variables)**

```python
myDF = epy.phjParseDateVar()
```

**[28. Convert a UK (day first) date string to consistent format](https://github.com/lvphj/epydemiology/wiki/Convert-UK-date-to-standard-format)**

```python
myDF = epy.phjUKDateStrToDatetime()
```

**[29. Strip white space from strings in object columns of Pandas dataframe](https://github.com/lvphj/epydemiology/wiki/Strip-whitespace-from-object-columns-of-dateframe)**

```python
myDF = epy.phjStripWhiteSpc()
```

**[30. Extracts minimum repeating string from string variable](https://github.com/lvphj/epydemiology/wiki/Extracts-minimum-repeating-string-from-string-variable)**

```python
myDF = epy.phjAddColumnOfMinRepeatingString()
```

**[31. Aggregate duplicate columns and rows in Pandas dataframe](https://github.com/lvphj/epydemiology/wiki/Aggregate-duplicate-columns-and-rows-in-Pandas-dataframe)**

```python
myDF = epy.phjAggDupColsAndRows()
```

**[32. Convert Pandas dataframe from wide to long format](https://github.com/lvphj/epydemiology/wiki/Convert-Pandas-dataframe-from-wide-to-long-format)**

```python
myDF = epy.phjWide2Long()
```

## Explore data

**[33. View a plot of log odds against mid-points of categories of a continuous variable](https://github.com/lvphj/epydemiology/wiki/View-a-plot-of-log-odds-against-mid-points-of-categories-of-a-continuous-variable)**

```python
myOddsRatioTable = epy.phjViewLogOdds()
```

**[34. Categorise a continuous variable using predefined breaks, quantiles or optimised break positions](https://github.com/lvphj/epydemiology/wiki/Categorise-a-continuous-variable-using-predefined-breaks,-quantiles-or-optimised-break-positions)**

```python
myDF = epy.phjCategoriseContinuousVariable()
```
or, if ```phjReturnBreaks``` is set to ```True```:

```python
myDF,myBreaks = epy.phjCategoriseContinuousVariable()
```

## Epidemiology-related functions

**[35. Calculate odds and odds ratios for case-control studies](https://github.com/lvphj/epydemiology/wiki/Calculate-odds-and-odds-ratios-for-case-control-studies)**

```python
myDF = epy.phjOddsRatio()
```

**[36. Calculate relative risks for cross-sectional or longitudinal studies](https://github.com/lvphj/epydemiology/wiki/Calculate-relative-risks-for-cross-sectional-or-longitudinal-studies)**

```python
myDF = epy.phjRelativeRisk()
```
