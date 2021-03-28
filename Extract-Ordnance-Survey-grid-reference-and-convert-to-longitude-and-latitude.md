Python function to extract Ordnance Survey grid references from column of free-text and convert to longitude and latitude

## phjConvertOSGridRefToLatLong()

```python
myDF = epy.phjConvertOSGridRefToLatLong(phjDF,
                                        phjOrigGridRefVarName = 'origGridRef',
                                        phjExtrGridRefStrVarName = 'extrGridRefStr',
                                        phjFmtGridRefStrVarName = 'fmtGridRefStr',
                                        phjAccuracyVarName = 'accuracy',
                                        phjTruncateAccuracy = None,
                                        phjErrorMsgVarName = 'errorMsg',
                                        phjLatLongVarNameList = ['lat','long'],
                                        phjPrintResults = False)
```

### Description


### Function parameters

1. **phjDF**


2. **phjOrigGridRefVarName (default = 'origGridRef')**



3. **phjExtrGridRefStrVarName (default= 'extrGridRefStr')**



4. **phjFmtGridRefStrVarName (default = 'fmtGridRefStr')**



5. **phjAccuracyVarName (default = 'accuracy')**



6. **phjTruncateAccuracy (default = None)**



7. **phjErrorMsgVarName (default = 'errorMsg')**



8. **phjLatLongVarNameList (default = ['lat','long'])**



9. **phjPrintResults (default = False)**

    Indicates whether intermediate results (including the returned dataframe) should be printed to screen as the function progresses.

### Exceptions raised

1. **AssertionError**

    An ```AssertionError``` is raised if function arguments are entered incorrectly.

### Returns

Pandas dataframe containing all the columns of the original dataframe together with a series of addition .

### Other notes

None.

### Example

