[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[IndividualTrip]]

---

Simulation results specific to individual trip decisions.

File location: `main/indivTripData_<iteration>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|---|---|---|---|
| hh_id | Unique household ID number | Long integer, any value | All model files, [synthetic population household file](PopSynHousehold) |
| person_id | Unique person ID number | Long integer, any value | [Synthetic population person file](PopSynPerson), [[Person]] |
| person_num | Person number unique to the household | Integer, 1 to household size | [[Person]] |
| tour_id | Individual tour number unique to the person | Integer, 0 (1 individual tour), 1, 2, 3, or 4 (5 individual tours), or, for at work sub-tours, a two-digit integer where the first digit is the individual tour number (1-based) and the second digit is the sub-tour number (e.g. 12, is second sub-tour made on tour number 1, which has a tour_id of 0). | [[IndividualTour]] |
| stop_id | Stop number unique to half tour | Integer, in order of trips; -1 if this is a half tour |   |
| inbound | Inbound stop indicator | Dummy <ul><li>1 if the trip is on the inbound leg of the tour</li> <li>0 otherwise</li></ul> |   |
| tour_purpose | Tour purpose, given the type of tour | String <ul><li>work_low</li> <li>work_med</li> <li>work_high</li> <li>work_very high</li> <li>school_grade</li> <li>school_high</li> <li>university</li> <li>atwork_business</li> <li>atwork_eat</li> <li>atwork_maint</li> <li>eatout</li> <li>escort_kids</li> <li>escort_no kids</li> <li>othdiscr</li> <li>othmaint</li> <li>shopping</li> <li>social</li></ul> |   |
| orig_purpose | Purpose at the origin end of the trip | String <ul><li>Home</li> <li>work_low</li> <li>work_med</li> <li>work_high</li> <li>work_very high</li> <li>school_grade</li> <li>school_high</li> <li>university</li> <li>atwork_business</li> <li>atwork_eat</li> <li>atwork_maint</li> <li>eatout</li> <li>escort_kids</li> <li>escort_no kids</li> <li>othdiscr</li> <li>othmaint</li> <li>shopping</li> <li>social</li></ul> |   |
| dest_purpose | Purpose at the destination end of the trip | String <ul><li>Home</li> <li>work_low</li> <li>work_med</li> <li>work_high</li> <li>work_very high</li> <li>university</li> <li>school_high</li> <li>school_grade</li> <li>atwork_business</li> <li>atwork_eat</li> <li>atwork_maint</li> <li>eatout</li> <li>escort_kids</li> <li>escort_no kids</li> <li>othdiscr</li> <li>othmaint</li> <li>shopping</li> <li>social</li></ul> |   |
| orig_taz | Origin transportation analysis zone | Integer, 1 to 6593 | [Shape file](http://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f#visualize) |
| orig_walk_segment | Walk to transit origin sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short walk to transit</li> <li>2 - long walk to transit</li></ul> |   |
| dest_taz | Destination transportation analysis zone | Integer, 1 to 6593 | [Shape file](http://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f#visualize) |
| dest_walk_segment | Walk to transit destination sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short walk to transit</li> <li>2 - long walk to transit</li></ul> |   |
| parking_taz | Transportation analysis zone in which the trip maker(s) park (model component not yet implemented) | Integer, 1 to 6593; 0 if no parking zone is selected |   |
| depart_hour | Time of departure for the trip | Integer, 5 to 23, where 5 is the hour from 5 am to 6 am and 23 is the hour from 11 pm to midnight |   |
| trip_mode | Travel mode for the trip | Integer, see [[TravelModes#tour-and-trip-modes]] |   |
| tour_mode | Primary (though not necessarily used) travel mode for the tour | Integer, see [[TravelModes#tour-and-trip-modes]] |   |
| tour_category | The type of tour for which this trip is a part | String <ul><li>AT_WORK</li> <li>INDIVIDUAL_NON_MANDATORY</li> <li>MANDATORY</li></ul> |   |
| avAvailable | Does the household have an autonomous vehicle available for this tour? | |
| sampleRate | Iteration sample rate. This household represents `1/sampleRate` households | Float, 0 to 1 | 
| taxiWait | TBD | Float, 0 and up |
| singleTNCWait | TBD | Float, 0 and up |
| sharedTNCWait | TBD | Float, 0 and up |