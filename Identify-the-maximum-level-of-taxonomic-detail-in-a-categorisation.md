## phjMaxLevelOfTaxonomicDetail()

```python
import numpy as np
import pandas as pd
import epydemiology as epy

df = epy.phjMaxLevelOfTaxonomicDetail(phjTempDF,
                                      phjFirstCol,
                                      phjLastCol,
                                      phjNewColName = 'newColumn',
                                      phjDropPreExisting = False,
                                      phjCleanup = False,
                                      phjPrintResults = False)
```

### Description

This function takes a Pandas dataframe containing a taxonomic classification of various descriptors and returns a column containing the maximum level of taxonomic detail that each description represents. This will, almost certainly, make more sense with an example.

An example dataframe is given below:

```python
import numpy as np
import pandas as pd
import collections

myOrderedDict = collections.OrderedDict()
myOrderedDict['Descriptor'] = ['dog','ferret','cat','rabbit','horse','primate','rodent','gerbil','guinea pig','rat','mammal','lizard','snake','common basilisk','turtle','tortoise','spur-thighed tortoise']
myOrderedDict['Phylum'] = ['Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata','Chordata']
myOrderedDict['Class'] = ['Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Mammalia','Reptilia','Reptilia','Reptilia','Reptilia','Reptilia','Reptilia']
myOrderedDict['Order'] = ['Carnivora','Carnivora','Carnivora','Lagomorpha','Perissodactyla','Primates','Rodentia','Rodentia','Rodentia','Rodentia','','Squamata','Squamata','Squmata','Testudines','Testudines','Testudines']
myOrderedDict['Suborder'] = ['','','Feliformia','','','','','','','','','Lacertilia','Serpentes','Iguania','','Cryptodira','Cryptodira']
myOrderedDict['Superfamily'] = ['','','','','','','','','','','','','','','','','']
myOrderedDict['Family'] = ['Canidae','Mustelidae','Felidae','Leporidae','Equidae','','','Muridae','Caviidae','Muridae','','','','Corytophanidae','','Testudinidae','Testudinidae']
myOrderedDict['Subfamily'] = ['','','','','','','','Gerbillinae','','Murinae','','','','','','','']
myOrderedDict['Genus'] = ['Canis','Mustela','Felis','Oryctolagus','Equus','','','','Cavia','Rattus','','','','Basiliscus','','','Testudo']
myOrderedDict['Species'] = ['lupus','putorius','silvestris','cuniculus','ferus','','','','porcellus','norvegicus','','','','basiliscus','','','graeca']
myOrderedDict['Subspecies'] = ['familiaris','furo','catus','','caballus','','','','','domestica','','','','','','','']

df = pd.DataFrame(myOrderedDict)
```

The dataframe contains several descriptions of animals and a corresponding taxonomic representation.

```
               Descriptor    Phylum     Class           Order    Suborder  \
0                     dog  Chordata  Mammalia       Carnivora               
1                  ferret  Chordata  Mammalia       Carnivora               
2                     cat  Chordata  Mammalia       Carnivora  Feliformia   
3                  rabbit  Chordata  Mammalia      Lagomorpha               
4                   horse  Chordata  Mammalia  Perissodactyla               
5                 primate  Chordata  Mammalia        Primates               
6                  rodent  Chordata  Mammalia        Rodentia               
7                  gerbil  Chordata  Mammalia        Rodentia               
8              guinea pig  Chordata  Mammalia        Rodentia               
9                     rat  Chordata  Mammalia        Rodentia               
10                 mammal  Chordata  Mammalia                               
11                 lizard  Chordata  Reptilia        Squamata  Lacertilia   
12                  snake  Chordata  Reptilia        Squamata   Serpentes   
13        common basilisk  Chordata  Reptilia         Squmata     Iguania   
14                 turtle  Chordata  Reptilia      Testudines               
15               tortoise  Chordata  Reptilia      Testudines  Cryptodira   
16  spur-thighed tortoise  Chordata  Reptilia      Testudines  Cryptodira   

   Superfamily          Family    Subfamily        Genus     Species  \
0                      Canidae                     Canis       lupus   
1                   Mustelidae                   Mustela    putorius   
2                      Felidae                     Felis  silvestris   
3                    Leporidae               Oryctolagus   cuniculus   
4                      Equidae                     Equus       ferus   
5                                                                      
6                                                                      
7                      Muridae  Gerbillinae                            
8                     Caviidae                     Cavia   porcellus   
9                      Muridae      Murinae       Rattus  norvegicus   
10                                                                     
11                                                                     
12                                                                     
13              Corytophanidae                Basiliscus  basiliscus   
14                                                                     
15                Testudinidae                                         
16                Testudinidae                   Testudo      graeca   

    Subspecies  
0   familiaris  
1         furo  
2        catus  
3               
4     caballus  
5               
6               
7               
8               
9    domestica  
10              
11              
12              
13              
14              
15              
16              
```

Not all categories have an entry. For example, in the above dataframe, 'dog' is categorised down to the level of 'subspecies' but it does not contain information for 'suborder', 'superfamily' or 'subfamily'.

The function produces a column that contains the maximum taxonomic descriptor based on the entries in the dataframe. For example, the maximum taxonomic descriptor for 'dog' is 'subspecies' (i.e. 'familiaris') whilst the maximum taxonomic descriptor for 'tortoise' is 'family' (i.e. 'Testudinidae').

```python
df = epy.phjMaxLevelOfTaxonomicDetail(phjTempDF = df,
                                      phjFirstCol = 'Phylum',
                                      phjLastCol = 'Subspecies',
                                      phjNewColName = 'max',
                                      phjDropPreExisting = False,
                                      phjCleanup = True,
                                      phjPrintResults = False)
```

This function adds a column which contains the name of the rightmost column that contains an entry.

```
               Descriptor    Phylum     Class           Order    Suborder  \
0                     dog  Chordata  Mammalia       Carnivora               
1                  ferret  Chordata  Mammalia       Carnivora               
2                     cat  Chordata  Mammalia       Carnivora  Feliformia   
3                  rabbit  Chordata  Mammalia      Lagomorpha               
4                   horse  Chordata  Mammalia  Perissodactyla               
5                 primate  Chordata  Mammalia        Primates               
6                  rodent  Chordata  Mammalia        Rodentia               
7                  gerbil  Chordata  Mammalia        Rodentia               
8              guinea pig  Chordata  Mammalia        Rodentia               
9                     rat  Chordata  Mammalia        Rodentia               
10                 mammal  Chordata  Mammalia                               
11                 lizard  Chordata  Reptilia        Squamata  Lacertilia   
12                  snake  Chordata  Reptilia        Squamata   Serpentes   
13        common basilisk  Chordata  Reptilia         Squmata     Iguania   
14                 turtle  Chordata  Reptilia      Testudines               
15               tortoise  Chordata  Reptilia      Testudines  Cryptodira   
16  spur-thighed tortoise  Chordata  Reptilia      Testudines  Cryptodira   

   Superfamily          Family    Subfamily        Genus     Species  \
0                      Canidae                     Canis       lupus   
1                   Mustelidae                   Mustela    putorius   
2                      Felidae                     Felis  silvestris   
3                    Leporidae               Oryctolagus   cuniculus   
4                      Equidae                     Equus       ferus   
5                                                                      
6                                                                      
7                      Muridae  Gerbillinae                            
8                     Caviidae                     Cavia   porcellus   
9                      Muridae      Murinae       Rattus  norvegicus   
10                                                                     
11                                                                     
12                                                                     
13              Corytophanidae                Basiliscus  basiliscus   
14                                                                     
15                Testudinidae                                         
16                Testudinidae                   Testudo      graeca   

    Subspecies max_tax_detail  
0   familiaris     Subspecies  
1         furo     Subspecies  
2        catus     Subspecies  
3                     Species  
4     caballus     Subspecies  
5                       Order  
6                       Order  
7                   Subfamily  
8                     Species  
9    domestica     Subspecies  
10                      Class  
11                   Suborder  
12                   Suborder  
13                    Species  
14                      Order  
15                     Family  
16                    Species 
```