A function to plot the annual trend of disease diagnoses.

```python
def phjAnnualDiseaseTrend(phjDF,
                          phjYearVarName,
                          phjPositivesVarName = None,
                          phjNegativesVarName = None,
                          phjTotalVarName = None,
                          phjConfIntMethod = 'normal',
                          phjAlpha = 0.05,
                          phjPlotProportions = True,
                          phjPlotPrediction = True,
                          phjGraphTitleStr = None,
                          phjPrintResults = False)
```

### Description

Annual disease trends are often expressed as a proportion of positive test results per year. However, it is often difficult to determine whether there is an increasing (or decreasing) trend over time. The purpose of this function is to calculate a linear trend (of log odds of disease) over successive years (together with 95% confidence intervals). The method fits a logistic regression model to binary outcome data using ```year``` as the independant outcome variable. The model coefficients are used to calculate the proportion (or probability) of disease for each year. The line is linear for the log odds but the conversion of log odds to probability results in a curved line being produced. The confidence intervals for the line are calculated using the delta method, similar to the method used by Stata to calculate marginal probabilities.

### Function parameters
1. **phjDF**

    Pandas dataframe containing disease outcome data.

2. **phjYearVarName**

    Name of the variable containing year integer data.

3. **phjPositivesVarName** (default = None)

    Name of the variable containing the number of positive cases.

4. **phjNegativesVarName** (default = None)


5. **phjTotalVarName** (default = None)
                          

6. **phjConfIntMethod** (default = 'normal')


7. **phjAlpha** (default = 0.05)


8. **phjPlotProportions** (default = True)



9. **phjPlotPrediction** (default = True)


10. **phjGraphTitleStr** (default = None)


11. **phjPrintResults** (default = False)


### Exceptions raised

None

### Returns

Pandas dataframe containing a tabulation of linear trend of log odds expressed as a proportion together with 95% confidence intervals. The function also plots the graph if requested.

### Other notes

None.

### Example

An example of the function in use is given below:

```python
```
