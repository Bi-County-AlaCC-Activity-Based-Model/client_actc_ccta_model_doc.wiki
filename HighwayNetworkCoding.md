[[Home]] > [[TravelModel]] > [[UsersGuide]] > [[DataDictionary]] > [[HighwayNetworkCoding]]

***
The input network to the Ala-CC Bicounty Model is the All-streets, version 1 roadway network processed by Network Wrangler. This is much more detailed than the simple network used for PBA 2050 as part of MTC Travel Model 1.5.  

Input Network (complete_network_with_externals.net) attributes:

File location: `hwy/complete_network_with_externals.net`

The following link attributes are included on the master network.

| *Field* | *Description* | *Data Type* | *Source* |
|-------|---------------|-------------|----------|
| *A* | from node | Integer (see [Node Numbering](#county-node-numbering-system)) |
| *B* | to node | Integer (see [Node Numbering](#county-node-numbering-system)) |
| *MODEL_LINK_ID* | Unique link identifier | Integer |   |
| *SHSTGEOMERTRYID* | Unique link shape identifier per SharedStreets approach | String |   |
| *ASSIGNABLE* | Is link used for assignment (1=True, 0=False) | Integer |   |
| *DRIVE_ACCESS* | Link is used by automobiles and/or buses (1=True, 0=False) | Integer |   |
| *BIKE_ACCESS* | Link is used by bicycles (1=True, 0=False) | Integer |   |
| *WALK_ACCESS* | Link is used by pedestrians (1=True, 0=False) | Integer |   |
| *BUS_ONLY* | Link is used by buses, but not automobiles (1=True, 0=False) | Integer |   |
| *RAIL_ONLY* | Link is used by rail vehicles (1=True, 0=False) | Integer |   |
| *DRIVE_ACCESS* | Link is used by automobiles and/or buses (1=True, 0=False) | Integer |   |
| *MANAGED* | Link has a parallel managed lane (1=True, 0=False) | Integer |   |
| *SEGMENT_ID* | Parallel managed lane unique segment identifier (on managed and general purpose lanes) | Integer |   |
| *COUNTY* | County name | String |   |
| *CNTYPE* | Link connector type{::nomarkdown}<br /><ul> <li>BIKE - bike link</li> <li>CRAIL - commuter rail</li> <li>FERRY- ferry link</li> <li>HRAIL - heavy rail link</li> <li>LRAIL- light rail link</li> <li>MAZ - MAZ connector link</li> <li>PED - ped link</li> <li>TANA - regular network link</li> <li>TAP - TAP link</li> <li>TAZ - TAZ connector link</li> <li>USE - HOV (user class) link</li> </ul>| String |   |
| *TRANSIT* | Is Transit link | Integer |   |
| *TOLLBOOTH* | Toll link.  See [TOLLBOOTH & TOLLSEG table below](#tollbooth--tollseg). Links with values [less than 11](https://github.com/MetropolitanTransportationCommission/travel-model-two/blob/master/model-files/scripts/block/hwyParam.block) are _bridge tolls_; 11 or above are _value tolls_. | Integer |   |
| *TOLLSEG* | See [TOLLBOOTH & TOLLSEG table below](#tollbooth--tollseg). | Integer |   |
| *FT* | Facility type{::nomarkdown}<br /> <ul><li>1: Freeway</li> <li>2: Expressway</li> <li>3: Ramp</li> <li>4:  Divided Arterial</li> <li>5: Undivided Arterial</li> <li>6: Collector</li> <li>7: Local</li> <li>8: Connector (MAZ, TAZ, TAP)</li></ul> | Integer |   |
| *LANES_[EA,AM,MD,PM,EV]* | Model number of lanes by time period | Integer |   |
| *USECLASS_[EA,AM,MD,PM,EV]* | Link user class by time period{::nomarkdown}<br /> <ul><li>0 - NA; link open to everyone</li> <li>2 - HOV 2+</li> <li>3 - HOV 3+</li> <li>4 - No combination trucks</li></ul> | Integer |   |
| *BRT* | Link user class by time period{::nomarkdown}<br /> <ul><li>0 - No Dedicated Bus Lane with Full BRT Treatment</li> <li>1 - Dedicated Bus Lane with Full BRT Treatment/li> <li>2 - Reduced Bus Delays</li> <li>3 - Bus on Shoulder</li></ul> | Integer |   |
| *HAS_TRANSIT* | Link is used by any transit line (1=True, 0=False) | Integer |   |


## TAZ 6593 by county
| *County Code* | *County Name* | *TAZ 6593 range* |
|--------|--------------|---------|
| 1 | San Francisco | 1-636 |
| 2 | San Mateo | 637-1057 |
| 3 | Santa Clara | 1058-2078 |
| 4 | Alameda | 2079-3823 |
| 5 | Contra Costa | 3824-5344 |
| 6 | Solano | 5345-5613 |
| 7 | Napa | 5614-5713 |
| 8 | Sonoma | 5714-6070 |
| 9 | Marin | 6071-6271 |
| 10 | San Joaquin | 6272-6593 |

## County Node Numbering System

The highway network uses a numbering system whereby each county has a reserved block of nodes. Within each county’s block, nodes 1 through 9,999 are reserved for TAZs, 10,001 through 89,999 are for MAZs, and 90,001 through 99,999 for transit access points or TAPs. The blocks are assigned to the nine counties per MTC’s numbering scheme, as shown in the table below.

Roadway, walk, bicycle, and transit network nodes are numbered by county as well and range from 1,000,000 to 10,000,000 as shown below.

Code  | County | TAZs | MAZs |  TAPs | Network Node | HOV Lane Node
---|-------|-----|----|------|-------------|-------------
1 | San Francisco |	1 - 9,999 |	10,001 – 89,999 |	90,001 – 99,999 |	1,000,000 – 1,500,000 |	5,500,000 – 6,000,000
2 |	San Mateo |	100,001 – 109,999 |	110,001 – 189,999 |	190,001 – 199,999 |	1,500,000 – 2,000,000 |	6,000,000 – 6,500,000
3 |	Santa Clara |	200,001 – 209,999 |	210,001 – 289,999 |	290,001 – 299,999 |	2,000,000 – 2,500,000 |	6,500,000 – 7,000,000
4 |	Alameda |	300,001 – 309,999 |	310,001 – 389,999 |	390,001 – 399,999 |	2,500,000 – 3,000,000 | 7,000,000 – 7,500,000
5 |	Contra Costa |	400,001 – 409,999 |	410,001 – 489,999 |	490,001 – 499,999 |	3,000,000 – 3,500,000 |	7,500,000 – 8,000,000
6 |	Solano |	500,001 – 509,999 |	510,001 – 589,999 |	590,001 – 599,999 |	3,500,000 – 4,000,000 |	8,000,000 – 8,500,000
7 |	Napa |	600,001 – 609,999 |	610,001 – 689,999 |	690,001 – 699,999 |	4,000,000 – 4,500,000 |	8,500,000 – 9,000,000
8 |	Sonoma |	700,001 – 709,999 |	710,001 – 789,999 |	790,001 – 799,999 |	4,500,000 – 5,000,000 |	9,000,000 – 9,000,000
9 |	Marin |	800,001 – 809,999 |	810,001 – 889,999 |	890,001 – 899,999 |	5,000,000 – 5,500,000 |	9,500,000 – 9,999,999
  | External | 900,001 - 999,999

  ### Node Attributes

The following node attributes are included in the master network.

|*Field* | *Description* | *Data Type*
|--------|-------------|----------
|*N* | Node Number | Integer (see [Node Numbering](#county-node-numbering-system))
|*X* | X coordinate (feet) | Float
|*Y* | Y coordinate (feet) | Float
|*OSM_NODE_ID* | OpenStreetMap node identifier | Integer
|*COUNTY* | County Name | String
|*DRIVE_ACCESS* | Node is used by automobile and/or bus links | Boolean
|*WALK_ACCESS* | Node is used by pedestrian links | Boolean
|*BIKE_ACCESS* | Node is used by bicycle links | Boolean
|*RAIL_ACCESS* | Node is used by rail links | Boolean
|*FAREZONE* | Unique sequential fare zone ID for transit skimming and assignment | Integer
|*TAP_ID* | Transit access point (TAP) associated connected to this node, <b>NOT USED IN THE MODE</b> | Integer
|*PNR* | Park and Ride node (1=True, 2=False) | Integer