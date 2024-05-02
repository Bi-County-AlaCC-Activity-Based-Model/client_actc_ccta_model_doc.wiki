[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[PopSynPerson]]

***

## Person file from Population Synthesizer

The population synthesizer generates a [household file](PopSynHousehold) and this person file. Variables below in UPPER CASE are drawn directly from PUMS records; variables in lower case are derived from PUMS variables.

File location: `popsyn/personFile.<year>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|------|------------|-------|--------------|
| HHID | Unique household ID number | Integer, any value | All model files, [synthetic population household file](PopSynHousehold) |
| PERID | Unique person ID number | Integer, any value | Model files specific to persons and individual travel |
| AGE | Person's age in years | Integer, 0 and up | |
| SEX | Gender | Integer <ul><li>1 - male</li> <li>2 - female</li></ul> | |
| pemploy | Employment status | Integer <ul><li>1 - full-time worker</li> <li>2 - part-time worker</li> <li>3 - not in the labor force</li> <li>4 - student under 16</li></ul> | |
| pstudent | Student status | Integer <ul><li>1 - pre-school through grade 12 student</li> <li>2 - university/professional school student</li> <li>3 - non-student</li></ul> | |
| ptype | Person type | Integer <ul><li>1 - full-time worker</li> <li>2 - part-time worker</li> <li>3 - college student</li> <li>4 - non-working adult</li> <li>5 - retired</li> <li>6 - driving-age student</li> <li>7 - non-driving age student</li> <li>8 - child too young for school</li></ul> | |
