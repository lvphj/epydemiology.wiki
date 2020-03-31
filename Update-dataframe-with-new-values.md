A function that identifies new values in a second dataframe that are not present in a first dataframe

## phjUpdateLUT()

```python
myDF = phjUpdateLUT(phjExistDF,
                 phjNewDF,
                 phjIDName,
                 phjVarName,
                 phjMissStr,
                 phjMissCode,
                 phjPrintResults = False)
```

### Description

### Function parameters
1. **phjExistDF**

    Pandas dataframes of existing values.

2. **phjNewDF**

    Dataframe containing potentially new values.

3. **phjIDName**
                 
4. **phjVarName**

5. **phjMissStr**

6. **phjMissCode**

7. **phjPrintResults** (default = False)

    Print results


### Exceptions raised

None

### Returns

Pandas dataframe containing new values that were containing in second dataframe but not in the first.

### Other notes

None.

### Example

#### Testing phjUpdateLUT() function with dataframe with single column

```python
old_df = pd.DataFrame({'id':[1,2,3,4,5,6],
                       'm':['a','b','c','d','e','f']})
 
new_df = pd.DataFrame({'id':[1,2,3,4],
                       'm':['b','e','g','h']})
 
update_df = epy.phjUpdateLUT(phjExistDF = old_df,
                             phjNewDF = new_df,
                             phjIDName = 'id',
                             phjVarName = ['m'],
                             phjMissStr = 'missing',
                             phjMissCode = 999,
                             phjPrintResults = True)
```

To give results:

```
Existing dataframe
------------------
   id  m
0   1  a
1   2  b
2   3  c
3   4  d
4   5  e
5   6  f


New dataframe
-------------
   id  m
0   1  b
1   2  e
2   3  g
3   4  h


Dataframe of new values
-----------------------
   id  m
2   3  g
3   4  h


List of new ID values
---------------------
[7, 8]


New dataframe with new ID
-------------------------
   id  m
2   7  g
3   8  h


Returned dataframe
------------------
    id        m
0    7        g
1    8        h
2  999  missing
```

#### Testing phjUpdateLUT() function with dataframe with multiple columns

```python
old_df = pd.DataFrame({'id':[1,2,3,4,5,6],
                       'm':['a','b','c','d','e','f'],
                       'n':['A','B','C','D','E','F']})
 
new_df = pd.DataFrame({'id':[1,2,3,4],
                       'm':['b','e','g','h'],
                       'n':['BB','E','GG','H']})
 
update_df = epy.phjUpdateLUT(phjExistDF = old_df,
                             phjNewDF = new_df,
                             phjIDName = 'id',
                             phjVarName = ['m','n'],
                             phjMissStr = 'missing',
                             phjMissCode = 999,
                             phjPrintResults = True)
 
print('Updated dataframe')
print('-----------------')
print(update_df)
```

To give results:

```
Existing dataframe
------------------
   id  m  n
0   1  a  A
1   2  b  B
2   3  c  C
3   4  d  D
4   5  e  E
5   6  f  F


New dataframe
-------------
   id  m   n
0   1  b  BB
1   2  e   E
2   3  g  GG
3   4  h   H


Dataframe of new values
-----------------------
   id  m   n
0   1  b  BB
2   3  g  GG
3   4  h   H


List of new ID values
---------------------
[7, 8, 9]


New dataframe with new ID
-------------------------
   id  m   n
0   7  b  BB
2   8  g  GG
3   9  h   H


Returned dataframe
------------------
    id        m        n
0    7        b       BB
1    8        g       GG
2    9        h        H
3  999  missing  missing


Updated dataframe
-----------------
    id        m        n
0    7        b       BB
1    8        g       GG
2    9        h        H
3  999  missing  missing
```
