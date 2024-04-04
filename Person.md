[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[Person]]

---

# Person results from Travel Model

Person-specific results from the travel model simulation.

File location: `main/personData_<iteration>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|---|---|---|---|
| hh_id | Unique household ID number | Long integer, any value | All model files, [synthetic population household file](PopSynHousehold), [[Household]] |
| person_id | Unique person ID number | Long integer, any value | [Synthetic population person file](PopSynPerson) |
| person_num | Person number unique to the household | Integer, 1 to household size | |
| age | Person age | Integer, 0 and up | |
| gender | Person gender | String <ul><li>m - male</li> <li>f - female</li></ul> | |
| type | Person lifestage/employment type | String <ul><li>Full-time worker</li> <li>Part-time worker</li> <li>University student</li> <li>Nonworker</li> <li>Retired</li> <li>Student of non-driving age</li> <li>Student of driving age</li> <li>Child too young for school</li></ul> | |
| value_of_time | Value of time ($2000 per hour).  Calculated [here](https://github.com/BayAreaMetro/travel-model-one/blob/master/core/projects/mtc/src/java/com/pb/mtc/ctramp/MtcHouseholdDataManager.java#L323) with [parameters](https://github.com/BayAreaMetro/travel-model-one/blob/master/model-files/runtime/mtcTourBased.properties#L131) | Float, 0 and up | |
| fp_choice | Free parking eligibility choice | Integer <ul><li>1 - person will park for free</li> <li>2 -person will pay to park</li></ul> | |
| activity_pattern | Primary daily activity pattern | String <ul><li>M - mandatory</li> <li>N - non-mandatory</li> <li>H - home</li></ul> | |
| imf_choice | Individual mandatory tour frequency | Integer <ul><li>1 - one work tour</li> <li>2 - two work tours</li> <li>3 - one school tour</li> <li>4 - two school tours</li> <li>5 - one work tour and one school tour</li></ul> | |
| inmf_choice | Individual non-mandatory tour frequency | Integer, 1 to 96, see `CTRAMP/model/IndividualNonMandatoryTourFrequencyAlternatives.csv` | |
| workDCLogsum | Work destination choice logsum | Float, 0 and up | |
| schoolDCLogsum | School destination choice logsum | Float, 0 and up | |
| sampleRate | Iteration sample rate | Float, 0 to 1 | |