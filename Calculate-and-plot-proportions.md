Python functions to calculate binomial and multinomial proportions using data stored in a Pandas dataframe.

## phjCalculateBinomialProportions()
```python
df = epy.phjCalculateBinomialProportions(phjDF,
                                         phjColumnsList,
                                         phjSuccess = 'yes',
                                         phjGroupVarName = None,
                                         phjMissingValue = 'missing',
                                         phjBinomialConfIntMethod = 'normal',
                                         phjAlpha = 0.05,
                                         phjPlotProportions = True,
                                         phjGroupsToPlotList = None,
                                         phjSortProportions = False,
                                         phjGraphTitle = None,
                                         phjPrintResults = False)
```

## phjCalculateMultinomialProportions()
```python
df = epy.phjCalculateMultinomialProportions(phjDF,
                                            phjCategoryVarName,
                                            phjGroupVarName = None,
                                            phjMissingValue = 'missing',
                                            phjMultinomialConfIntMethod = 'goodman',
                                            phjAlpha = 0.05,
                                            phjPlotRelFreq = True,
                                            phjCategoriesToPlotList = 'all',
                                            phjGroupsToPlotList = None,   # Currently not implemented
                                            phjGraphTitle = None,
                                            phjPrintResults = False)

```

### Description

The above two functions – ``` phjCalculateBinomialProportions() and phjCalculateMultinomialProportions() ``` – are closely related and will be discussed and described together.

The functions can be used to rapidly summarise and visualise two common-encountered (at least, in my research) types of data. The first summarises data which consists of rows of records (representing individuals) and a series of binomial (dummy-esque) variables indicating whether a characteristic is present or absent (see below). These are not true dummy variables because categories are not necessarily mutually exclusive and each variable is considered as an individual characteristic. The confidence intervals for each category are calculated as individual binomial intervals (using StatsModels functions).

The second data structure consists of rows of data (representing individuals) and a single variable which contains numerous categories. In this case, all the categories are mutually exclusive. The proportions (or relative frequencies) are calculated for each category level and the confidence intervals are calculated as multinomial intervals (using StatsModels functions).

The series of binomial data might take the form shown on the left whilst the multinomial dataset might take the form shown on the right below:

```
Binomial data structure                                   Multinomial data structure
------------------------------------------------          ------------------------------
| id |    group  |       A |       B |       C |          | id |    group  |  category |
|----|-----------|---------|---------|---------|          |----|-----------|-----------|
|  1 |     case  |     yes |      no |     yes |          |  1 |     case  |    np.nan |
|  2 |     case  |     yes |  np.nan |     yes |          |  2 |     case  |   spaniel |
|  3 |  control  |      no | missing |     yes |          |  3 |     case  |   missing |
|  4 |     case  |      no |     yes |  np.nan |          |  4 |  control  |   terrier |
|  5 |  control  |      no |     yes |      no |          |  5 |  control  |    collie |
|  6 |  control  |      no |     yes |     yes |          |  6 |     case  |  labrador |
|  7 |     case  |      no |     yes |     yes |          |  7 |     case  |  labrador |
|  8 |     case  |     yes |      no |     yes |          |  8 |     case  |    collie |
|  9 |  control  | missing |      no |      no |          |  9 |  control  |   spaniel |
| 10 |     case  |     yes |      no |      no |          | 10 |  control  |   spaniel |
------------------------------------------------          | 11 |  control  |  labrador |
                                                          | 12 |  control  |    collie |
                                                          | 13 |     case  |   terrier |
                                                          | 14 |     case  |   terrier |
                                                          | 15 |     case  |   terrier |
                                                          | 16 |  control  |    collie |
                                                          | 17 |  control  |  labrador |
                                                          | 18 |  control  |  labrador |
                                                          | 19 |  control  |  labrador |
                                                          | 20 |     case  |   spaniel |
                                                          | 21 |     case  |   spaniel |
                                                          | 22 |     case  |    collie |
                                                          | 23 |     case  |    collie |
                                                          | 24 |     case  |    collie |
                                                          | 25 |   np.nan  |   terrier |
                                                          | 26 |   np.nan  |   spaniel |
                                                          ------------------------------

```

In both datasets, missing values can be entered either as np.nan or as a missing value string such as 'missing' which is then defined when the function is called.

These example datasets can be produced using the following Python code:

```python
import numpy as np
import pandas as pd

binomDataDF = pd.DataFrame({'id':[1,2,3,4,5,6,7,8,9,10],
                            'group':['case','case','control','case','control','control','case','case','control','case'],
                            'A':['yes','yes','no','no','no','no','no','yes','missing','yes'],
                            'B':['no',np.nan,'missing','yes','yes','yes','yes','no','no','no'],
                            'C':['yes','yes','yes',np.nan,'no','yes','yes','yes','no','no']})

multinomDataDF = pd.DataFrame({'id':[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26],
                               'group':['case','case','case','control','control','case','case','case','control','control','control','control','case','case','case','control','control','control','control','case','case','case','case','case',np.nan,np.nan],
                               'category':[np.nan,'spaniel','missing','terrier','collie','labrador','labrador','collie','spaniel','spaniel','labrador','collie','terrier','terrier','terrier','collie','labrador','labrador','labrador','spaniel','spaniel','collie','collie','collie','terrier','spaniel']})
```

The output summary tables in each case would be very similar:

```
    Summary table for binomial proportions
    
    |-----|---------------|-----------------|---------------|---------------|---------------|---------------|
    |     |  case_success | control_success |    case_total | control_total |     case_prop |  control_prop |
    |-----|---------------|-----------------|---------------|---------------|---------------|---------------|
    |   A |               |                 |               |               |               |               |
    |-----|---------------|-----------------|---------------|---------------|---------------|---------------|
    |   B |               |                 |               |               |               |               |
    |-----|---------------|-----------------|---------------|---------------|---------------|---------------|
    |   C |               |                 |               |               |               |               |
    |-----|---------------|-----------------|---------------|---------------|---------------|---------------|
    
    * The 'success' columns give the number of 'successes' in each variable.
      The 'total' columns give the total number of rows (missing values excluded) for each variable.
      The 'prop' columns give the proportion of successes.


    Summary table for multinomial proportions
    
    |---------|---------------|---------------|---------------|---------------|
    |         |    case_count | control_count |     case_prop |  control_prop |
    |---------|---------------|---------------|---------------|---------------|
    | spaniel |               |               |               |               |
    |---------|---------------|---------------|---------------|---------------|
    | terrier |               |               |               |               |
    |---------|---------------|---------------|---------------|---------------|
    | labrador|               |               |               |               |
    |---------|---------------|---------------|---------------|---------------|
    | collie  |               |               |               |               |
    |---------|---------------|---------------|---------------|---------------|
    
    * The 'count' columns give the absolute counts.
      The 'prop' columns give the proportion of the total.
```

The confidence intervals (either binomial or multinomial) are added to the table as separate columns containing lower and upper limits.

And the data would be plotted in a similar fashion (although the method used to calculate the error bars would be different).

```
     R  |           |-|                                 |           |-|             
     e  |           |/|-|                               |           |/|-|           |/| case
     l  |     |-|   |/| |           |-|               P |     |-|   |/| |           
        |     | |   |/| |           |/|-|             r |     | |   |/| |           | | control
     F  |   |-| |   |/| |     |-|   |/| |       OR    o |   |-| |   |/| |     |-|   
     r  |   |/| |   |/| |   |-| |   |/| |             p |   |/| |   |/| |   |-| |   
     e  |   |/| |   |/| |   |/| |   |/| |               |   |/| |   |/| |   |/| |   
     q  |-----------------------------------            |---------------------------
             spn     ter     lab     col                      A       B       C

```

### Function parameters

**phjCalculateBinomialProportions() function**

The phjCalculateBinomialProportions() function takes the following parameters:

1. **phjDF**

   The Pandas dataframe containing the data to be analysed. The dataframe does not need to be sliced before use because the data columns that need to be used are defined in the function arguments.

2. **phjColumnsList**

   A list of the columns that need to be analysed. Each of these columns should be binary variables and should contain only binary data. Missing values (either in the form of a specified missing value or a np.nan value will be removed before analysis).

3. **phjSuccess** (default = 'yes')

   The text string or value that is used to indicate a positive value or a 'success'. The default assumes that data will be coded as 'yes' or 'no'.

4. **phjGroupVarName** (default = None)

   It is likely that some analyses will need to summarise data over two distinct categories (e.g. 'case' and 'control' data may be summarised separately). This variable should contain the column heading for the variable that defines group membership. The default is None. If phjGroupVarName is None, the whole dataset is analysed as a single group.

5. **phjMissingValue** (default = 'missing')

   The text string or value that indicates a success.

6. **phjBinomialConfIntMethod** (default = 'normal')

   This argument defines the method to be used to calculate the binomial confidence intervals. The options available are those that can be handled by the statsmodel.stats.proporotion proportion_confint() method. The default is 'normal' but the full list of options (taken from the statsmodels website) are:
   1. `normal` : asymptotic normal approximation
   2. `agresti_coull` : Agresti-Coull interval
   3. `beta` : Clopper-Pearson interval based on Beta distribution
   4. `wilson` : Wilson Score interval
   5. `jeffreys` : Jeffreys Bayesian Interval
   6. `binom_test` : experimental, inversion of binom_test

7. **phjAlpha** (default = 0.05)

   The desired value for alpha; the default is 0.05 (which leads to the calculation of 95% confidence intervals.

8. **phjPlotProportions** (default = True)

   Determines whether a bar chart of proportions (with errors bars) should be plotted.

9. **phjGroupsToPlotList** (default = None; other options are a list of group names or 'all'.)

   The data may be calculated for numerous groups but it may not be desired for the plot to display all groups. This argument is a list of groups which should be displayed in the plot.

10. **phjSortProportions** (default = False)

   If no group variable is given (phjGroupVarName = None) or only a single group is named to be plotted in phjGroupsToPlotList, this argument indicates whether the columns should be sorted. Default is 'False' but other options are 'asc' or desc'.

11. **phjGraphTitle** (default = None)

   The title of the graph.

12. **phjPrintResults** (default = False)

   Indicates whether the results should be printed to screen as the function progresses.



**phjCalculateMultinomialProportions() function**

The phjCalculateMultinomialProportions() function takes the following parameters:

1. **phjDF**

   The Pandas dataframe containing the data to be analysed. The dataframe does not need to be sliced before use because the data columns that need to be used are defined in the function arguments.

2. **phjCategoryVarName** (default = None)

   The name of the column that defines category.

3. **phjGroupVarName** (default = None)

   It is likely that some analysis will need to summarise data over two distinct categories (e.g. 'case' and 'control' data may be summarised separately). This varialble should contain the column heading for the variable that defines group membership. The default is None. If phjGroupVarName is None, the whole dataset is analysed as a single group.


4. **phjMissingValue** (default = 'missing')

   The text string or value that indicates a success.

5. **phjMultinomialConfIntMethod** (default = 'goodman')

   This argument defines the method to be used to calculate the multinomial confidence intervals. The options available are those that can be handled by the statsmodel.stats.proporotion multinomial_proportions_confint() method. The default is 'goodman' but the full list of options (taken from the statsmodels website) are:
   1. `goodman`: based on a chi-squared approximation, valid if all values in `counts` are greater or equal to 5
   2. `sison-glaz`: less conservative than `goodman`, but only valid if `counts` has 7 or more categories (``len(counts) >= 7``)

6. **phjAlpha** (default = 0.05)

   The desired value for alpha; the default is 0.05 (which leads to the calculation of 95% confidence intervals.

7. **phjPlotRelFreq** (default = True)

   Determines whether a bar chart of proportions (with errors bars) is plotted.

8. **phjCategoriesToPlotList** (default = 'all')

  A list of column names that should be plotted on a bar chart.

9. **phjGroupsToPlotList** (default = 'all')

   The data may be calculated for numerous groups but it may not be desired for the plot to display all groups. This argument is a list of groups which should be displayed in the plot.

10. **phjGraphTitle** (default = None)

   The title of the graph.

11. **phjPrintResults** (default = False)

   Indicates whehter the results should be printed to screed as the function progresses.

### Exceptions raised

None

### Returns

These functions both return Pandas dataframes containing a table of proportions and confidence intervals.

### Other notes

None

### Example

Examples of the functions in use are given below.

#### Example of calculating binomial proportions (using phjCaculateBinomialProportions() function)

```python
phjTempDF = pd.DataFrame({'group':['g1','g1','g2','g1','g2','g2','g1','g1','g2','g1'],
                          'A':['yes','yes','no','no','no','no','no','yes',np.nan,'yes'],
                          'B':['no',np.nan,np.nan,'yes','yes','yes','yes','no','no','no'],
                          'C':['yes','yes','yes',np.nan,'no','yes','yes','yes','no','no']})

print(phjTempDF)
print('\n')

phjPropDF = epy.phjCalculateBinomialProportions(phjDF = phjTempDF,
                                                phjColumnsList = ['A','B','C'],
                                                phjSuccess = 'yes',
                                                phjGroupVarName = 'group',
                                                phjMissingValue = 'missing',
                                                phjBinomialConfIntMethod = 'normal',
                                                phjAlpha = 0.05,
                                                phjPlotProportions = True,
                                                phjGroupsToPlotList = 'all',
                                                phjSortProportions = True,
                                                phjGraphTitle = None,
                                                phjPrintResults = False)

print(phjPropDF)
```

The produces the following results:

```
  group    A    B    C
0    g1  yes   no  yes
1    g1  yes  NaN  yes
2    g2   no  NaN  yes
3    g1   no  yes  NaN
4    g2   no  yes   no
5    g2   no  yes  yes
6    g1   no  yes  yes
7    g1  yes   no  yes
8    g2  NaN   no   no
9    g1  yes   no   no


   g1_95CI_lint  g1_95CI_llim  g1_95CI_uint  g1_95CI_ulim  g1_obs   g1_prop  \
A      0.377195      0.289471      0.333333      1.000000       6  0.666667   
B      0.400000      0.000000      0.429407      0.829407       5  0.400000   
C      0.350609      0.449391      0.200000      1.000000       5  0.800000   

   g1_success  g2_95CI_lint  g2_95CI_llim  g2_95CI_uint  g2_95CI_ulim  g2_obs  \
A           4      0.000000      0.000000      0.000000      0.000000       3   
B           2      0.533435      0.133232      0.333333      1.000000       3   
C           4      0.489991      0.010009      0.489991      0.989991       4   

    g2_prop  g2_success  
A  0.000000           0  
B  0.666667           2  
C  0.500000           2  
```
![](https://github.com/lvphj/epydemiology/blob/master/images/binomialproportionsplot.png)
data:image/png;base64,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

```python
# Example of calculating multinomial proportions (using phjCalculateMultinomialProportions() function)
# ==============================================

phjTempDF = pd.DataFrame({'group':['case','case','case','control','control','case','case','case','control','control','control','control','case','case','case','control','control','control','control','case','case','case','case','case',np.nan,np.nan],
                          'category':[np.nan,'spaniel','missing','terrier','collie','labrador','labrador','collie','spaniel','spaniel','labrador','collie','terrier','terrier','terrier','collie','labrador','labrador','labrador','spaniel','spaniel','collie','collie','collie','terrier','spaniel'],
                          'catint':[1,2,3,2,3,2,1,2,1,2,3,2,3,2,3,1,2,3,2,3,2,3,2,3,1,2]})

print(phjTempDF)
print('\n')

phjRelFreqDF = epy.phjCalculateMultinomialProportions(phjDF = phjTempDF,
                                                      phjCategoryVarName = 'category',
                                                      phjGroupVarName = 'group',
                                                      phjMissingValue = 'missing',
                                                      phjMultinomialConfIntMethod = 'goodman',
                                                      phjAlpha = 0.05,
                                                      phjPlotRelFreq = True,
                                                      phjCategoriesToPlotList = 'all',
                                                      phjGroupsToPlotList = 'all',   # Currently not implemented
                                                      phjGraphTitle = 'Relative frequencies (Goodman CI)',
                                                      phjPrintResults = True)

print(phjRelFreqDF)

```