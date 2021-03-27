Function to extract Ordnance Survey grid reference from text and convert to longitude and latitude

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
