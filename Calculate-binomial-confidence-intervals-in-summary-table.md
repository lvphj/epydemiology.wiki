## phjCalculateBinomialConfInts()

```python
df = epy.phjCalculateBinomialConfInts(phjDF,
                                      phjSuccVarName = None,
                                      phjFailVarName = None,
                                      phjTotalVarName = None,
                                      phjBinomialConfIntMethod = 'normal',
                                      phjAlpha = 0.05,
                                      phjPrintResults = False)
```

### Description

This function calculates the proportion and confidence intervals in summary table. It was originally written to be accessed by phjCalculateBinomialProportions() function but can also be assessed directly if summary table already exists.

### Function parameters



### Exceptions Raised



### Returns



### Other Notes

None

### Example

```python
phjTempDF = pd.DataFrame({'year':[2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018],
                          'success':[109,77,80,57,29,31,29,19,10,16,6,8,4,0],
                          'failure':[784-109,840-77,715-80,780-57,743-29,743-31,752-29,645-19,509-10,562-16,471-6,471-8,472-4,0-0],
                          #'total':[784,840,715,780,743,743,752,645,509,562,471,471,472,0]
                         })

print('Original dataframe\n')
print(phjTempDF)
print('\n')

phjPropDF = epy.phjCalculateBinomialConfInts(phjDF = phjTempDF,
                                             phjSuccVarName = 'success',
                                             phjFailVarName = 'failure',
                                             phjTotalVarName = None,
                                             phjBinomialConfIntMethod = 'normal',
                                             phjAlpha = 0.05,
                                             phjPrintResults = False)
 
print('Dataframe of confidence intervals\n')
print(phjPropDF)
```

Produces the following output:

```
Original dataframe

    failure  success  year
0       675      109  2005
1       763       77  2006
2       635       80  2007
3       723       57  2008
4       714       29  2009
5       712       31  2010
6       723       29  2011
7       626       19  2012
8       499       10  2013
9       546       16  2014
10      465        6  2015
11      463        8  2016
12      468        4  2017
13        0        0  2018


Dataframe of confidence intervals

    failure  success  year  obs      prop  95CI_llim  95CI_ulim  95CI_lint  \
0       675      109  2005  784  0.139031   0.114813   0.163249   0.024218   
1       763       77  2006  840  0.091667   0.072153   0.111180   0.019514   
2       635       80  2007  715  0.111888   0.088782   0.134994   0.023106   
3       723       57  2008  780  0.073077   0.054812   0.091342   0.018265   
4       714       29  2009  743  0.039031   0.025105   0.052957   0.013926   
5       712       31  2010  743  0.041723   0.027345   0.056100   0.014378   
6       723       29  2011  752  0.038564   0.024802   0.052326   0.013762   
7       626       19  2012  645  0.029457   0.016409   0.042506   0.013049   
8       499       10  2013  509  0.019646   0.007590   0.031703   0.012057   
9       546       16  2014  562  0.028470   0.014720   0.042220   0.013750   
10      465        6  2015  471  0.012739   0.002611   0.022867   0.010128   
11      463        8  2016  471  0.016985   0.005316   0.028655   0.011669   
12      468        4  2017  472  0.008475   0.000205   0.016744   0.008270   
13        0        0  2018    0       NaN        NaN        NaN        NaN   

    95CI_uint  
0    0.024218  
1    0.019514  
2    0.023106  
3    0.018265  
4    0.013926  
5    0.014378  
6    0.013762  
7    0.013049  
8    0.012057  
9    0.013750  
10   0.010128  
11   0.011669  
12   0.008270  
13        NaN
```