## phjFindRegexNamedGroups()

```python
import numpy as np
import pandas as pd
import re
import epy

df = epy.phjFindRegexNamedGroups(phjTempDF,
                                 phjDescriptorVarName,
                                 phjNamedGroupRegexStr,
                                 phjSeparateRegexGroups = False,
                                 phjNumberMatchesVarName = 'numberMatches',
                                 phjMatchedGroupVarName = 'matchedgroup',
                                 phjUnclassifiedStr = 'unclassified',
                                 phjMultipleMatchStr = 'multiple',
                                 phjCleanup = False,
                                 phjPrintResults = False)
```

### Description

This function takes a column of text and uses a regex with named groups to determine the group to which the text best fits.

### Function parameters

1. **phjTempDF**

2. **phjDescriptorVarName**

3. **phjNamedGroupRegexStr**

4. **phjSeparateRegexGroups** (default = False)

5. **phjNumberMatchesVarName** (default = 'numberMatches')

6. **phjMatchedGroupVarName** (default = 'matchedgroup')

7. **phjUnclassifiedStr** (default = 'unclassified')

8. **phjMultipleMatchStr** (default = 'multiple')

9. **phjCleanup** (default = False)

10. **phjPrintResults** (default = False)


### Exceptions raised

None.

### Returns


### Other notes


### Example

