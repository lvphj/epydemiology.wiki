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
