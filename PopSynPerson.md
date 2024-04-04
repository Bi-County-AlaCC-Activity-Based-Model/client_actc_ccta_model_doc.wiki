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

### Included in Travel Model 1.0 Files (Dropped from Travel Model 1.5 Files)

| Name | Definition | Scale | Join with &hellip; |
|------|------------|-------|--------------|
| RELATE | Relationship to householder | Integer <ul><li>1 - householder</li> <li>2 - husband/wife</li> <li>3 - natural born child</li> <li>4 - adopted child</li> <li>5 - step child</li> <li>6 - sibling</li> <li>7 - parent</li> <li>8 - grandchild</li> <li>9 - parent-in-law</li> <li>10 - son/daughter-in-law</li> <li>11 - other relative</li> <li>12 - brother/sister-in-law</li> <li>13 - nephew/niece</li> <li>14 - grandparent</li> <li>15 - uncle/aunt</li> <li>16 - cousin</li> <li>17 - roomer/boarder</li> <li>18 - housemate/roommate</li> <li>19 - unmarried partner</li> <li>20 - foster child</li> <li>21 - other nonrelative</li> <li>22 - institutionalized GQ person</li> <li>23 - non-institutionalized GQ person</li></ul> | |
| ESR | Employment status | Integer <ul><li>0 - under sixteen</li> <li>1 - employed, at work</li> <li>2 - employed, with a job but not at work</li> <li>3 - unemployed</li> <li>4 - armed forces, at work</li> <li>5 - armed forces, with a job but not at work</li> <li>6 - not in labor force</li></ul> | |
| GRADE | Grade of students or children under 3 | Integer <ul><li>0 - not a student</li> <li>1 - nursery school</li> <li>2 - kindergarten</li> <li>3 - grade 1 to 4</li> <li>4 - grade 5 to 8</li> <li>5 - grade 9 to 12</li> <li>6 - college undergraduate</li> <li>7 - graduate or professional school</li></ul> | |
| PNUM | Person number unique to the household | Integer, 1 and up | |
| PAUG | Augmented (imputed data) person flag | Integer <ul><li>0 - not augmented</li> <li>1 - augmented</li></ul> | |
| DDP | Data-defined (imputed data) person flag | Integer <ul><li>0 - collected</li> <li>1 - imputed by edit</li> <li>2 - imputed by substitution</li></ul> | |
| WEEKS | Weeks worked in 1999 | Integer, 0 to 52 | |
| HOURS | Hours worked per week in 1999 | Integer, 0 to 99 | |
| MSP | Marital status | Integer <ul><li>0 - N/A</li> <li>1 - Now married, spouse present</li> <li>2 - Now married, spouse absent</li> <li>3 - Widowed</li> <li>4 - Divorced</li> <li>5 - Separated</li> <li>6 - Never married | |
| POVERTY | Poverty status | Real <ul><li>0 - unrelated children/military</li> <li>&gt;0 percentage of poverty rate, up to 500 percent</li></ul> | |
| EARNS | Personal income | Integer, up to $325,000 | |
| pagecat | Age category | Integer <ul><li>0 - less than five</li> <li>1 - five to eleven</li> <li>2 - twelve to fifteen</li> <li>3 - sixteen and seventeen</li> <li>4 - eighteen to twenty-four</li> <li>5 - twenty-five to thirty-four</li> <li>6 - thirty-five to forty-nine</li> <li>7 - fifty to sixty-four</li> <li>8 - sixty-five to seventy-nine</li> <li>9 - eighty and older | |
| padkid | Person is adult kid living at home | Integer <ul><li>1 - adult child at home</li> <li>2 - not adult child at home</li></ul> | |