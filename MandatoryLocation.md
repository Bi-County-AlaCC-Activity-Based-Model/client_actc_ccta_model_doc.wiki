[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[MandatoryLocation]]

----
Simulation results specific to mandatory location decisions.

File location: `main/wsLocResults_<iteration>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|---|---|---|---|
| HHID | Unique household ID number | Long integer, any value | All model files, [synthetic population household file](PopSynHousehold) |
| HomeTAZ | Home transportation analysis zone | Integer, 1 to 6593 | [Shape file](https://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f) |
| HomeSubZone | Walk to transit home sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li></ul> | |
| Income | Annual household income ($2000) | Integer, 0 and up | |
| PersonID | Unique person ID number | Long integer, any value | [Synthetic population person file](PopSynPerson), [[Person]] |
| PersonNum | Person number unique to the household | Integer, 1 to household size | |
| PersonType | Person lifestage/employment type | Integer <ul><li>1 - Full-time worker</li> <li>2 - Part-time worker</li> <li>3 - University student</li> <li>4 - Non-worker</li> <li>5 - Retired</li> <li>6 - Student of non-driving age</li> <li>7 - Student of driving age</li> <li>8 - Child too young for school</li></ul> | |
| PersonAge | Person age | Integer, 0 and up | |
| EmploymentCategory | Employment category | String <ul><li>Full-time worker</li> <li>Part-time worker</li> <li>Not employed</li> <li>Under age 16</li></ul> | |
| StudentCategory | Student category | String <ul><li>College or higher</li> <li>Grade or high school-</li> <li>Not student</li></ul> | |
| WorkLocation | Work location transportation analysis zone | Integer, 1 to 6593, or 0 if no workplace is selected | |
| WorkSubZone | Walk to transit work sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li></ul> | |
| SchoolLocation | School location transportation analysis zone | Integer, 1 to 6593, or 0 if no workplace is selected | |
| SchoolSubZone | Walk to transit school sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li></ul> | |