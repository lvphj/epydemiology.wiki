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