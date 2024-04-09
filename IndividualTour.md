[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[IndividualTour]]

---

Simulation results specific to individual tour decisions.

File location: `main/indivTourData_<iteration>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|---|---|---|---|
| hh_id | Unique household ID number | Long integer, any value | All model files, [synthetic population household file](PopSynHousehold) |
| person_id | Unique person ID number | Long integer, any value | [Synthetic population person file](PopSynPerson), [[Person]] |
| person_num | Person number unique to the household | Integer, 1 to household size | [[Person]] |
| person_type | Person lifestage/employment type | Integer <ul><li>1 - Full-time worker</li> <li>2 - Part-time worker</li> <li>3 - University student</li> <li>4 - Nonworker</li> <li>5 - Retired</li> <li>6 - Student of non-driving age</li> <li>7 - Student of driving age</li> <li>8 - Child too young for school</li></ul> |   |
| tour_id | Individual tour number unique to the person | Integer, 0 (1 individual tour), 1, 2, 3, or 4 (5 individual tours) |   |
| tour_category | Type of tour | String <ul><li>MANDATORY</li> <li>INDIVIDUAL_NON_MANDATORY</li> <li>AT_WORK</li></ul> |   |
| tour_purpose | Tour purpose, given the type of tour | String <ul><li>work_low</li> <li>work_med</li> <li>work_high</li> <li>work_very high</li> <li>school_grade</li> <li>school_high</li> <li>university</li> <li>atwork_business</li> <li>atwork_eat</li> <li>atwork_maint</li> <li>eatout</li> <li>escort_kids</li> <li>escort_no kids</li> <li>othdiscr</li> <li>othmaint</li> <li>shopping</li> <li>social</li></ul> |   |
| orig_taz | Origin transportation analysis zone | Integer, 1 to 6593 | [Shape file](https://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f) |
| orig_walk_segment | Walk to transit origin sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li></ul> |   |
| dest_taz | Destination transportation analysis zone | Integer, 1 to 6593 | [Shape file](https://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f) |
| dest_walk_segment | Walk to transit destination sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li> |   |
| start_hour | Start time of the tour | Integer, 5 to 23, where 5 is the hour from 5 am to 6 am and 23 is the hour from 11 pm to midnight |   |
| end_hour | End time of the tour | Integer, 5 to 23, where 5 is the hour from 5 am to 6 am and 23 is the hour from 11 pm to midnight |   |
| tour_mode | Primary (though not necessarily used) travel mode for the tour | Integer, see [[TravelModes#tour-and-trip-modes]] |   |
| atWork_freq | Number of at work sub-tours (non-zero only for work tours) | Integer |   |
| num_ob_stops | Number of out-bound stops on the tour (from home for all tours except at work; from work for at work tours) | Integer |   |
| num_ib_stops | Number of in-bound stops on the tour (to home for all tours except at work; to work for at work tours) | Integer |   |
| avAvailable | Autonomous vehicle available, added in Travel Model 1.5 | Integer | |
| dcLogsum | Destination choice logsum | Float, 0 and up | |
| sampleRate | Iteration sample rate | Float, 0 to 1 | |
| origTaxiWait | To document, added in Travel Model 1.5 | Float, 0 and up | |
| destTaxiWait | To document, added in Travel Model 1.5 | Float, 0 and up | |
| origSingleTNCWait | To document, added in Travel Model 1.5 | Float, 0 and up | |
| destSingleTNCWait | To document, added in Travel Model 1.5 | Float, 0 and up | |
| origSharedTNCWait | To document, added in Travel Model 1.5 | Float, 0 and up | |
| destSharedTNCWait | To document, added in Travel Model 1.5 | Float, 0 and up | |