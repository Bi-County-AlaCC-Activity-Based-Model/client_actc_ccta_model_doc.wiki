# Run the Model

This page provides instructions for executing the travel model. For a description of the underlying computing environment, see the [[ComputingEnvironment]] page; for a general description of the underlying system design, see the [[SystemDesign]] page; for a description of the configuration files likely needing to be modified before executing the model, see the [[SetupConfiguration]] page.

These instructions are for the simplified single-server run that we're running these days.  We used to run across several nodes but now we run the model on a single machine.

## Step 1: Execute the RunModelBatch file

MTC runs the model by calling a series of commands stored in an MS-DOS batch file named [**RunModel.bat**](https://github.com/MetropolitanTransportationCommission/travel-model-one/blob/master/model-files/RunModel.bat). An overview of the steps performed by this batch file are noted below; complete details are provided on the [[RunModelBatch]] page. The current MTC implementation runs three full iterations of the models (i.e. speeds are fed back through the entire model stream, meaning steps 2 through 5 on the [[ModelSchematic]]); the **RunModel.bat** file can be easily configured to run any number of iterations.

* Sets the necessary path variables as described on the [[SetupConfiguration]] page;
* Starts up the Cube Voyager nodes
* Builds a set of distance-based non-motorized skims that are not modified across feedback iterations;
* Iteration 0:
  * Assigns a set of "warm start" trip tables to the highway network and creates skims
* Iterations 1-3:
  * Sets the parameters for the iteration 1 and call the **RunIteration.bat** file ([[RunIterationBatch]]), which performs the following steps:
   * Builds highway and transit skims;
   * Executes the CT-RAMP choice models;
   * Executes the freight models;
   * Performs highway assignment;
   * Performs transit assignment
   * Notifies our slack channel that the iteration is complete
* Create destination choice logsums
* Summarization steps
* Shuts down the Cube Voyager nodes as and the java processes
* Notifies our slack channel that the model run is complete


# Modeling Process

## Preprocessing

1. [`preprocess\preprocess_input_net.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/preprocess_input_net.job)
    * Summary: preprocesses input network to fix some existing attributes and add a new one.
    * Input:
        1. `hwy\complete_network_with_externals.net` - the roadway network
    * Output: `hwy\complete_network_base.net`, the updated roadway network with fixed CNTYPE and FT attributes.

2. [`preprocess\writeZoneSystems.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/writeZoneSystems.job)
    * Summary: Counts tazs and external zones based on [node number conventions](/travel-model-two/input/#county-node-numbering-system)
    * Input: `hwy\complete_network_base.net`, the roadway network
    * Output: `zoneSystem.bat`, a local batch file that defines `TAZ_COUNT`, `TAZ_EXTS_COUNT` environment variables

3. [`preprocess\zone_seq_net_builder.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/zone_seq_net_builder.job)
    * Summary: Builds a sequential zone numbering system for TAZs, and Externals
     given the [node number conventions](/travel-model-two/input/#county-node-numbering-system).
    * Input: `hwy\complete_network_base.net`, the roadway network
    * Output:
        1. `hwy\complete_network_zone_seq.net` with additional nodeattributes, **TAZSEQ**, and **EXTSEQ**
        2. `hwy\complete_network_zone_seq.csv`, the mapping of CUBE roadway nodes to renumbered TAZs.  Columns are _N_, _TAZSEQ_and EXTSEQ

4. [`preprocess\zone_seq_disseminator.py`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/zone_seq_disseminator.py)
    * Summary: Builds other files with zone numbers
    * Input:
        1. `hwy\complete_network_zone_seq.csv`, the mapping of CUBE roadway nodes to renumbered TAZs
        2. `landuse\taz_data.csv` - [Zonal Data](/DataDictionary/TazData)
        3. `popsyn\hhfile.csv` - [PopSynHousehold](/DataDictionary/PopSynHousehold)
    * Output:
        1. `landuse\taz_data.csv` - Adds (or rewrites) column **TAZ** (renumbered version of **TAZ_ORIGINAL**)

5. [`preprocessing\taz_densities.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/taz_densities.job)
    * Summary: Creates intermediate files for calculating maz densities: maz centroid location file and intersection location file.
    * Input: `hwy\complete_network_zone_seq.net`, the roadway network
    * Output:
        1. `hwy\taz_nodes.csv`, the taz centroids and their coordinates
        2. `hwy\intersection_nodes.csv`, intersection nodes and their coordinates, where intersections are defined by having 5 non-freeway, non-connector links attached

6. [`preprocessing\createTazDensityFile.py`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/createTazDensityFile.py)
    * Summary: Calculates density-related columns to add to [Zonal Data](/DataDictionary/TazData)
    * Input:
        1. `hwy\taz_nodes.csv`, the taz centroids and their coordinates
        2. `hwy\intersection_nodes.csv`, intersection nodes and their coordinates
        3. `landuse\taz_data.csv` - [Zonal Data](/DataDictionary/TazData)
        4. `landuse\taz_density.csv` - Density measures for TAZs (TotInt, EmpDen, RetDen, DUDen, PopDen, intDenBin, empDenBin, duDenBin)
        5. `landuse\taz_data_withDensity.csv` - [Zonal Data](/DataDictionary/TazData)

6. [`preprocessing\SetTolls.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/SetTolls.job)
    * Summary: Reads the `hwy\tolls.csv` file and adds the tolls values to the network
    * Input:
        1. `hwy\tolls.csv`, later converted to tolls.dbf
        2. `hwy\complete_network_zone_seq.net`, highway network
   * Output:
       1.  `hwy\complete_network_tolls.net`, highway network with tolls added.

6. [`preprocessing\SetHovXferPenalties.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/SetHovXferPenalties.job)
    * Summary: Adds **HovXPen** attribute to roadway network for HOV to non-HOV in theory, but actually does nothing.  **TODO** Deprecate script or make it do something.
    * Input: `hwy\complete_network_tolls.net`, the roadway network
    * Output: same with **HovXPen** attribute added if this ever comes back.  [Travel Model One sets it to 0.5.](https://github.com/MetropolitanTransportationCommission/travel-model-one/blob/master/model-files/scripts/preprocess/SetHovXferPenalties.JOB)

7. [`preprocess\SetCapClass.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/SetCapClass.job)
    * Summary: Adds area type and capcity class to the roadway network based on the weighted population and employment density of the nearby TAZs for the link (via [`preprocess\codeLinkAreaType.py`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/codeLinkAreaType.py))
    * Input: `hwy\complete_network_with_tolls_with_xferpenalties.net`, the roadway network
    * Output: `hwy\complete_network_tolls_at_capclass.net` same with **AT** attribute added to those links with **CNTYPE** one of ("TANA","USE","TAZ","EXT"), set to -1 otherwise.  **CAPCLASS** = 10x **AT** + **FT**.  Area types are as follows:
        - 0: regional core
        - 1: central business district
        - 2: urban business
        - 3: urban
        - 4: suburban
        - 5: rural
8. [`preprocess\CreateNonMotorizedNetwork.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/CreateNonMotorizedNetwork.job)
    * Summary: Create pedestrian, bicycle and pedestrian TAP (Transit Access Point) to TAP networks.  The procedure to create the non-motorized networks (walk and bike) extracts the links from the network which have **CNTYPE** equal to TANA, PED/BIKE, MAZ, TAZ, or TAP and which are not freeways, or which have the BIKEPEDOK flag set to true (1). For the pedestrian network, any link that is one-way has an opposite direction link generated.
    * Input:
        1. [`CTRAMP\scripts\block\maxCosts.block`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/block/maxCosts.block) - sets maximum pedestrian distance, maximum bike distances, maximum driving generalized cost, maximum tap-tap pedestrian distance
        2. `hwy\mtc_final_network.net`, the roadway network
    * Output:
        1. `hwy\mtc_ped_network.net`, the pedestrian network.  Link attributes are the same as the roadway network, plus **SP_DISTANCE**, or Shortest Path Distance.  This is set to:
            - `@max_ped_distance@` for **CNTYPE**=_MAZ_ links and **CNTYPE**=_TAP_ links with a TAZ/MAZ/TAP origin or destination,
            - `@nomax_bike_distance@` for _TAZ_ links
            - **FEET** otherwise
        2. `hwy\mtc_tap_ped_network.net`, the tap-tap pedestrian network.  This is the same as the pedestrian network but with **SP_DISTANCE** for TAP links modified to @max_tap_ped_distance@.  This is because the tap-to-tap ped distances are shorter (1/2 mile versus 3 miles).
        3. `hwy\mtc_bike_network.net`, the bike network.  This is extracted in a similar fashion as the pedestrian network, but **CNTYPE** = 'BIKE' links are included instead of **CNTYPE** = 'PED'.
9.  [`preprocess\CreateFiveHighwayNetworks.job`](https://github.com/wsp-sag/travel-model-one/tree/bcm_serial_processing/model-files/scripts/preprocess/CreateFiveHighwayNetworks.job)
    * Summary: Creates per-timeperiod roadway networks for assignment and skimming
        1. Deletes links with **ASSIGNABLE** = 0
        2. Deletes links with **CNTYPE** = 'TANA' and **NUMLANES** = 0
        3. Deletes links with **CNTYPE** not one of ("TANA","MAZ","TAZ","TAP","EXT")
        4. Sets freeflow time (in minutes) **FFT** based on **FEET** and **FFS**, freeflow speed.
        5. Variously deletes/changes **USECLASS**, **NUMLANES**, **FFT** or new field **CTIM** (congested time, which is set to be equal to **FFT** here) for special (mostly bridge) links.
        6. **TODO**: **CTIM** == **FFT** so not sure why this is added here?  Also, the reversible lanes links and the shared road bypass links with their nodes are all hard-coded into the script... why not configure this?
    * Input: `hwy\mtc_final_network_with_tolls.net`, the roadway network
    * Output: `hwy\avgload[EA,AM,MD,PM,EV].net`, the per-timeperiod roadway networks

10. [`preprocess\BuildTazNetworks.job`](https://github.com/MetropolitanTransportationCommission/travel-model-two/blob/master/model-files/scripts/preprocess/BuildTazNetworks.job)
    * Summary: Create TAZ-based roadway networks for skimming and assignments by renumbering the nodes so TAZs (and externals TAZs) are sequential and start at 1 and the rest of the nodes are sequential and start at 1,000,001.
    * Input: `hwy\avgload[EA,AM,MD,PM,EV].net`, the per-timeperiod roadway networks
    * Output:
        1. `hwy\avgload[EA,AM,MD,PM,EV]_taz.net`, the per-timeperiod roadway networks with renumbered nodes.  New node attribute **OLD_NODE** preserves mapping to original node number, as does new link attribues **OLD_A** and **OLD_B**.
        2. `hwy\avgload[EA,AM,MD,PM,EV]_taz_to_node.txt`, text version (**TODO**: for what?)
        3. `hwy\msaload[EA,AM,MD,PM,EV]_taz.net` is the same as `hwy\avgload[EA,AM,MD,PM,EV]_taz.net` but with new link variables **vol**, **vc**, **vol_[da,s2,s3,sm,hv][T?]**, and **volT** initialized to zero.