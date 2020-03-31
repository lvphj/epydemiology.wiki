A function to retrieve unique values from one or more data frames

## phjRetrieveUniqueFromMultiDataFrames()

```python
myDF = epy.phjRetrieveUniqueFromMultiDataFrames(phjDFList,
                                                phjVarNameList,
                                                phjSort = True,
                                                phjPrintResults = False)
```

### Description
This function takes a list of dataframes and returns a dataframe of unique values that occur in the variable names listed.
### Function parameters
1. **phjDFList**

    List containing Pandas dataframes from which unique values will be extracted. A single dataframe can also be passed.

2. **phjVarNameList**

    List of variable names from which unique values will be extracted. A single variable may also be passed.

3. **phjSort** (default = True)

    Sort values in returned dataframe. Sorting will be performed using variables in the order given in phjVarNameList.

4. **phjPrintResults**

    Print results at various points.

### Exceptions raised

None

### Returns

Pandas dataframe containing unique values.

### Other notes

None.

### Example

An example of the function in use is given below:

#### Single dataframe

```python
phjTempDF = pd.DataFrame({'a':[1,2,3,4,5,6,1,2,3,4,5,6],
                          'b':['a','b','c','d','e','f','a','b','w','d','e','f']})
print('Original')
print('--------')
print(phjTempDF)
print('\n')
 
phjOutDF = epy.phjRetrieveUniqueFromMultiDataFrames(phjDFList = [phjTempDF],
                                                    phjVarNameList = 'a',
                                                    phjSort = True,
                                                    phjPrintResults = False)
 
print('Out1')
print('----')
print(phjOutDF)
print('\n')
 
phjOutDF = epy.phjRetrieveUniqueFromMultiDataFrames(phjDFList = phjTempDF,
                                                    phjVarNameList = ['a','b'],
                                                    phjSort = True,
                                                    phjPrintResults = False)
 
print('Out2')
print('----')
print(phjOutDF)
```
#### Multiple dataframes
```python
df1 = pd.DataFrame({'m':[1,2,3,4,5,6],
                    'n':['a','b','c','d','e','f']})
 
df2 = pd.DataFrame({'m':[2,5,7,8],
                    'n':['b','e','g','h']})

print('First dataframe')
print('---------------')
print(df1)
print('\n')
print('Second dataframe')
print('----------------')
print(df2)
print('\n')
 
phjOutDF = epy.phjRetrieveUniqueFromMultiDataFrames(phjDFList = [df1,df2],
                                                    phjVarNameList = ['m','n'],
                                                    phjSort = True,
                                                    phjPrintResults = False)

print('Dataframe of unique values')
print('--------------------------')
print(phjOutDF)
```