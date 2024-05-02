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
