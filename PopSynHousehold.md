[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[PopSynHousehold]]

***

## Household file from Population Synthesizer

The population synthesizer generates this household file and a [person file](PopSynPerson). Variables below in UPPER CASE are drawn directly from PUMS records; variables in lower case are derived from PUMS variables.

File location: `popsyn/hhFile.<year>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|--------|--------------|---------|----------------------|
| HHID | Unique household ID number | Integer, any value | All model files |
| TAZ | Transportation analysis zone of home location | Integer, 1 to 6593 | [Shape file](https://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f) |
| HINC | Household income | Year 2000 dollars |   |
| hworkers | Household members who work | Integer, 0 and up |   |
| PERSONS | Number of persons in the household | Integer, 1 and up |   |
| HHT | Household/family type | Integer <ul><li>1 - family household: married-couple</li> <li>2 - family household: male householder, no wife present</li> <li>3 - family household: female householder, no husband present</li> <li>4 - non-family household: male householder living alone</li> <li>5 - non-family household: male householder, not living alone</li> <li>6 - non-family household female householder, living alone</li> <li>7 - non-family household: female householder, not living alone</li></ul> |   |
| VEHICL | Number of vehicles available | Integer <ul><li>1 - one vehicle</li> <li>2 - two vehicles</li> <li>3 - three vehicles</li> <li>4 - four vehicles</li> <li>5 - five vehicles</li> <li>6 - six or more vehicles</li></ul> |   |
| hinccat1 | Household income categorization number 1 | Integer <ul><li>1 - 0 to 20k(-)</li> <li>2 - 20 to 50k</li> <li>3 - 50 to 100k</li> <li>4 - more than 100k</li></ul> |   |
| UNITTYPE | Housing unit type, from `TYPEHUGQ` in PUMS | Integer <ul><li>1 - household in housing unit</li> <li>3 - household in Non-institutional group quarters</li></ul> | |
### Included in Travel Model 1.0 Files (Dropped from Travel Model 1.5 Files)

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|--------|--------------|---------|----------------------|
| SERIALNO | PUMA serial number | Long integer, any value |   |
| PUMA5 | PUMA geography from which the drawn household is from (not the PUMA where the household is placed) | Four-digit integer |   |
| UNITTYPE (previous version) | Housing unit type | Integer <ul><li>0 - housing unit</li> <li>1 - institutional group quarters</li> <li>2 - non-institutional group quarters</li></ul> |   |
| NOC | Number of own children under 18 years in household | Integer, 0 and up |   |
| BLDGSZ | Building size | Integer <ul><li>1 - mobile home</li> <li>2 - one-family house detached from any other house</li> <li>3 - one-family house attached to one or more houses</li> <li>4 - a building with 2 apartments</li> <li>5 - a building with 3 or 4 apartments</li> <li>6 - a building with 5 to 0 apartments</li> <li>7 - a building with 10 to 19 apartments</li> <li>8 - a building with 20 to 49 apartments</li> <li>9 - a building with 50 or more apartments; 10 - a boat, RV, van, etc.</li></ul> |   |
| TENURE | Home ownership | Integer <ul><li>1 - owned by your or someone in this household with a mortgage or loan</li> <li>2 - owned by your or someone in this household free and clear</li> <li>3 - rented for cash rent</li> <li>4 - occupied without payment of cash rent</li></ul> |   |
| hinccat2 | Household income categorization number 2 | Integer <ul><li>1 - 0 to 10k</li> <li>2 - 10 to 20k</li> <li>3 - 20 to 30k</li> <li>4 - 30 to 40k</li> <li>5 - 40 to 50k</li> <li>6 - 50 to 60k</li> <li>7 - 60 to 75k</li> <li>8 - 75 to 100k</li> <li>9 - more than 100k</li></ul> |   |
| hhagecat | Head of household age category | Integer <ul><li>1 - 0 to 64 years</li> <li>2 - 65 and older</li></ul> |   |
| hsizecat | Household size category | Integer <ul><li>1 - one</li> <li>2 - two</li> <li>3 - three</li> <li>4 - four or more</li></ul> |   |
| hfamily | Household family type (HHT-based) | Integer <ul><li>1 - non-family household</li> <li>2 - family household</li></ul> |   |
| hunittype | Household unit type | Integer <ul><li>0 - housing unit</li> <li>1 - institutional group quarters</li> <li>2 - non-institutional group quarters</li></ul> |   |
| hNOCcat | Number of children category | Integer <ul><li>0 - zero</li> <li>1 - one or more own chidlren</li></ul> |   |
| hwrkrcat | Number of workers in the household category | Integer <ul><li>0 - zero</li> <li>1 - one</li> <li>2 - two</li> <li>3 - three or more</li></ul> |   |
| h0004 | Household members age 0 to 4 | Integer, 0 and up |   |
| h0511 | Household members age 5 to 11 | Integer, 0 and up |   |
| h1215 | Household members age 12 to 15 | Integer, 0 and up |   |
| h1617 | Household members age 16 to 17 | Integer, 0 and up |   |
| h1824 | Household members age 18 to 24 | Integer, 0 and up |   |
| h2534 | Household members age 25 to 34 | Integer, 0 and up |   |
| h3549 | Household members age 35 to 49 | Integer, 0 and up |   |
| h5064 | Household members age 50 to 64 | Integer, 0 and up |   |
| h6579 | Household members age 65 to 79 | Integer, 0 and up |   |
| h80up | Household members age 80 and older | Integer, 0 and up |   |
| hwork_f | Household members who work full-time | Integer, 0 to hworkers |   |
| hwork_p | Household members who work part-time | Integer, 0 to hworkers |   |
| huniv | Household members who are university students | Integer, 0 and up |   |
| hnwork | Household members who do not work, do not attend school, and are not retired | Integer, 0 and up |   |
| hretire | Household members who are retired | Integer, 0 and up |   |
| hpresch | Pre-school age children in the household | Integer, 0 and up |   |
| hschpred | School age, pre-driving-age children in the household | Integer, 0 and up |   |
| hschdriv | School age, driving age children in the household | Integer, 0 and up |   |
| htypdwel | Type of dwelling (BLDGSZ based) | Integer <ul><li>1 - one-family house detached from any other house</li> <li>2 - duplex or apartment</li> <li>3 - mobile home, boat, RV, van, etc.</li></ul> |   |
| hownrent | Home ownership | Integer <ul><li>1 - own</li> <li>2 - rent</li></ul> |   |
| hadnwst | Non-working students in the household | Integer, 0 and up |   |
| hadwpst | Working students in the household | Integer, 0 and up |   |
| hadkids | Adult children living in the household (families with persons age 18 to 24 living in a household with older family members) | Integer, 0 and up |   |
| bucketBin | Used by the population synthesizer | &lt;Internal to software use&gt; |   |
| originalPUMA | PUMA geography from which the drawn household is from (not the PUMA where the hosuehold is placed) | Four-digit integer |   |
| hmultiunit | Multi-unit housing dummy variable | Integer <ul><li>0 - single family home</li> <li>1 - apartment/mobile home/boat/etc</li></ul> |   |