Function that allows database login details to be entered on-the-fly to enable connection to databases without the need to hard-code details into code.

## phjConnectToDatabase()
```python
def epy.phjConnectToDatabase(phjDBType,
                             phjMaxAttempts = 3,
                             phjPrintResults = False):
```

### Description


### Function parameters

1. **phjDBType**

2. **phjMaxAttempts** (default = 3)

3. **phjPrintResults** (default = False)

   Indicates whehter the results should be printed to screen as the function progresses. However, in this function it has no effect; it is included simply to ensure the function follows a standardised data handling protocol.

### Exceptions raised

None

### Returns

This function returns a connection to a database.

### Other notes

None

### Example

An example of the function in use is given below:

```python
import pymysql
import pymssql
import epydemiology as epy

tempConn = epy.phjConnectToDatabase('mysql')

print(tempConn)
```

This prints the following:
```python
<pymysql.connections.Connection object at 0x1c1cd94b10>
```