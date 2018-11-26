## phjCalculateBinomialConfInts()

```python
df = epy.phjCalculateBinomialConfInts(phjTempDF,
                                      phjSuccessesColumnName,
                                      phjNColumnName,
                                      phjBinomialConfIntMethod = 'normal',
                                      phjAlpha = 0.05,
                                      phjPrintResults = False)
```

### Description

This function calculates the proportion and confidence intervals in summary table. It was originally written to be accessed by phjCalculateBinomialProportions() function but can also be assessed directly if summary table already exists.