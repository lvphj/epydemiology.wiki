Python function to read text a text file (e.g. SQL query or regular expression) into a Python string variable.

## phjReadTextFromFile()

```python
myStr = epy.phjReadTextFromFile(phjFilePathAndName = None,
                                maxAttempts = 3,
                                phjPrintResults = False)
```

### Description

This function can be used to read text from a text file.

### Function parameters

1. **phjFilePathAndName**

   The full path and name of the text file to read. The text file does not need to end with the prefix '.txt'. This is the function that is used to read SQL queries from text files in the phjGetDataFromDatabase() function.

### Exceptions raised

   None.

### Returns

   A string containing the contents of the text file.

### Other notes

   None.

### Example

```python
myStr = epy.phjReadTextFromFile(phjFilePathAndName = '/Users/username/Desktop/myTextFile.txt',
                                maxAttempts = 3,
                                phjPrintResults = False)
```