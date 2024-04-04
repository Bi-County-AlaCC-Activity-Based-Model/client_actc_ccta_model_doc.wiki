[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[Household]]

---

# Household results from Travel Model

Household-specific results from the travel model simulation.

File location: `main/householdData_<iteration>.csv`

| *Name* | *Definition* | *Scale* | *Join with &hellip;* |
|---|---|---|---|
| hh_id | Unique household ID number | Integer, any value | All model files, <a href="/foswiki/bin/view/Main/PopSynHousehold" target="_blank" title="Household file from Population Synthesizer">synthetic population household file</a> |
| taz | Transportation analysis zone of home location | Integer, 1 to 6593 | <a href="https://mtc.maps.arcgis.com/home/item.html?id=b85ba4d43f9843128d3542260d9a2f1f" target="_blank" title="TAZ map">Shape file</a> |
| walk_subzone | Walk to transit sub-zone (not located in space) | Integer <ul><li>0 - cannot walk to transit</li> <li>1 - short-walk to transit</li> <li>2 - long-walk to transit</li></ul> |   |
| income | Annual household income ($2000) | Integer, 0 and up |   |
| autos | Household automobiles | Integer |   |
| cdap_pattern | CDAP model result | String | |
| jtf_choice | Number and type of household joint tours | Integer <ul><li>-4 - no joint tours, only pre-school children leave household</li> <li>-3 - no joint tours, fewer than 2 people leave household</li> <li>-2 - no joint tours, single person hh</li> <li>1 - no joint tours</li> <li>2 - 1 shop (S)</li> <li>3 - 1 maintenance (M)</li> <li>4 - 1 eating out (E)</li> <li>5 - 1 visiting family/friends (V)</li> <li>6 - 1 discretionary (D)</li> <li>7 - 2 shop (SS)</li> <li>8 - 1 shop, 1 maintenance (SM)</li> <li>9 - 1 shop, 1 eating out (SE)</li> <li>10 - 1 shop, 1 visit (SV)</li> <li>11 - 1 shop, 1 discretionary (SD)</li> <li>12 - 2 maintenance (MM)</li> <li>13 - 1 maintenance, 1 eating out (ME)</li> <li>14 - 1 maintenance, 1 visit (MV)</li> <li>15 - 1 maintenance, 1 discretionary (MD)</li> <li>16 - 2 eating out</li> <li>17 - 1 eating out, 1 visit (EV)</li> <li>18 - 1 eating out, 1 discretionary (ED)</li> <li>19 - 2 visiting</li> <li>20 - 1 visit, 1 discretionary</li> <li>21 - 2 discretionary</li></ul> |   |
| jtf_pattern | Joint tour frequency model result | String | |
| size | Number of persons in the household | Integer, 1 and up |   |
| workers | Number of full- or part-time workers in the household | Integer, 0 and up |   |
| auto_suff | Incorrectly coded; ignore<span style="white-space: pre;"> </span> |   |   |
| ao_rn | Random number for automobile ownership model | Integer, any value |   |
| fp_rn | Random number for free parking model | Integer, any value |   |
| cdap_rn | Random number for coordinated daily activity pattern model | Integer, any value |   |
| imtf_rn | Random number for individual mandatory tour frequency model | Integer, any value |   |
| imtod_rn | Random number for individual mandatory tour time-of-day model | Integer, any value |   |
| immc_rn | Random number for individual mandatory mode choice model | Integer, any value |   |
| jtf_rn | Random number for joint tour frequency model | Integer, any value |   |
| jtl_rn | Random number for joint tour location choice model | Integer, any value |   |
| jtod_rn | Random number for joint tour time-of-day model | Integer, any value |   |
| jmc_rn | Random number for joint tour mode choice model | Integer, any value |   |
| inmtf_rn | Random number for individual non-mandatory tour frequency model | Integer, any value |   |
| inmtl_rn | Random number for individual non-mandatory location choice model | Integer, any value |   |
| inmtod_rn | Random number for individual non-mandatory time-of-day model | Integer, any value |   |
| inmmc_rn | Random number for individual non-mandatory mode choice model | Integer, any value |   |
| awf_rn | Random number for at-work frequency model | Integer, any value |   |
| awl_rn | Random number for at-work location choice model | Integer, any value |   |
| awtod_rn | Random number for at-work time-of-day model | Integer, any value |   |
| awmc_rn | Random number for at-work mode choice model | Integer, any value |   |
| stf_rn | Random number for stop frequency model | Integer, any value |   |
| stl_rn | Random number for stop location choice model | Integer, any value |   |
| humanVehicles | Household automobiles, human-driven. [(New in TM1.5)](https://github.com/BayAreaMetro/modeling-website/wiki/TravelModel1.5#Model_Outputs) | Integer, 0 and up | |
| autonomousVehicles | Household automobiles, autonomous. [(New in TM1.5)](https://github.com/BayAreaMetro/modeling-website/wiki/TravelModel1.5#Model_Outputs) | Integer, 0 and up | |
| sampleRate | Iteration sample rate | Float, 0 to 1 | |
 