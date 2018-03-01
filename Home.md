**Welcome to the epydemiology wiki!**

The epydemiology package is a library of Python functions that has been written to simplify some commonly-encountered data wrangling and analysis requirements in our research group [(SAVSNET – the Small Animal Veterinary Surveillance Network)](http://www.savsnet.co.uk). The functions make extensive use of Pandas dataframes as the option of choice for handling data. If the functions are useful, please feel free to use them.

The following functions are available:

**[1. To load data from a named cell range in an Excel workbook](https://github.com/lvphj/epydemiology/wiki/Load-data-from-a-named-cell-range-in-an-Excel-workbook)**

```python
myDF = epy.phjReadDataFromExcelNamedCellRange()
```

**[2. To load data from a MySQL or SQL SERVER database](https://github.com/lvphj/epydemiology/wiki/Load-data-from-a-MySQL-or-SQL-SERVER-database)**

```python
myDF = epy.phjGetDataFromDatabase()
```

**[3. To load text from a text file (e.g. a SQL query or regular expression) into a Python string variable](https://github.com/lvphj/epydemiology/wiki/Load-text-from-a-text-file-(e.g.-a-SQL-query-or-regular-expression)-into-a-Python-string-variable)**

```python
myString = epy.phjReadTextFromFile()
```

**[4. To convert columns of binary data to a square matrix containing co-occurrences](https://github.com/lvphj/epydemiology/wiki/Convert-columns-of-binary-data-to-a-square-matrix-containing-co-occurrences)**

```python
myArr = epy.phjBinaryVarsToSquareMatrix()
```

**[5. To identify the maximum level of taxonomic detail in a classification](https://github.com/lvphj/epydemiology/wiki/To-identify-the-maximum-level-of-taxonomic-detail-in-a-categorisation)**

```python
myDF = epy.phjMaxLevelOfTaxonomicDetail()
```

**[6. To clean UK postcodes](https://github.com/lvphj/epydemiology/wiki/Clean-UK-postcodes)**

```python
myDF = epy.phjCleanUKPostcodeVariable()
```

**[7. To generate a matched or unmatched case-control dataset](https://github.com/lvphj/epydemiology/wiki/Generate-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjGenerateCaseControlDataset()
```

**[8. To select matched or unmatched case-control data](https://github.com/lvphj/epydemiology/wiki/Generate-a-matched-or-unmatched-case-control-dataset)**

```python
myDF = epy.phjSelectCaseControlDataset()
```
**[9. To calculate and plot a series of binomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateBinomialProportions()
```
**[10. To calculate and plot multinomial proportions](https://github.com/lvphj/epydemiology/wiki/Calculate-and-plot-proportions)**

```python
myDF = epy.phjCalculateMultinomialProportions()
```

**[11. To calculate odds and odds ratios for case-control studies](https://github.com/lvphj/epydemiology/wiki/Calculate-odds-and-odds-ratios-for-case-control-studies)**

```python
myDF = epy.phjOddsRatio()
```

**[12. To calculate relative risks for cross-sectional or longitudinal studies](https://github.com/lvphj/epydemiology/wiki/Calculate-relative-risks-for-cross-sectional-or-longitudinal-studies)**

```python
myDF = epy.phjRelativeRisk()
```

**[13. To categorise a continuous variable using predefined breaks, quantiles or optimised break positions](https://github.com/lvphj/epydemiology/wiki/Categorise-a-continuous-variable-using-predefined-breaks,-quantiles-or-optimised-break-positions)**

```python
myDF = epy.phjCategoriseContinuousVariable()
```
or, if phjReturnBreaks is set to True:
```python
myDF,myBreaks = epy.phjCategoriseContinuousVariable()
```

**[14. To view a plot of log odds against mid-points of categories of a continuous variable](https://github.com/lvphj/epydemiology/wiki/View-a-plot-of-log-odds-against-mid-points-of-categories-of-a-continuous-variable)**

```python
myOddsRatioTable = epy.phjViewLogOdds()
```