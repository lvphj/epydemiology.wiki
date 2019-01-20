Function to load text into a Python string either from a text file or from a passed function argument. This function is used internally to allow, for example, an SQL query to either be retrieved from a text file or to be passed as a function argument directly. It's hard to imagine why this function would be useful in a general context. When loading a string from a text file, this function calls the ```phjReadTextFromFile()``` function; if you want to import text from a text file, you could use the ```phjGetStrFromArgOrFile()``` function but it may be easier to use the ```phjReadTextFromFile()``` function directly.

```python
myStr = phjGetStrFromArgOrFile(phjStr = None,
                               phjPathAndFileName = None,
                               phjAllowedAttempts = 3,
                               phjPrintResults = False)
```