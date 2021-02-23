Welcome to the ivsg_master wiki. This repo is basically a launch site toward other repos, to organize activities within the team and provide a hub where people can see how and where their project fits in. This is the primary wiki location that links to all other repositories within the IVSG team - the one repo to rule them all.

The sub-topics are organized as follows:
![Main_Page_Bubble_Diagram](https://github.com/ivsg-psu/ivsg_master/blob/master/Main_Page_Bubble_Diagram.gif)

# [Field Data Collection](https://github.com/ivsg-psu/ivsg_master/wiki/Field-Data-Collection)
Field Data Collection includes repos related to collection of data from physical vehicles and external data sources, including
* Mapping van data collection and details
* Open Street Map data importing
* Pennsylvania Spatial Data Access (PASDA)
* Protocols for data collection from P1
* Protocols for data collection from the Steer-by-Wire Tractor Trailer
* Protocols for data collection for the autonomous wheelchair
* Data collection for the Husky Robot

# [Feature Extraction](https://github.com/ivsg-psu/ivsg_master/wiki/Feature-Extraction)
This includes algorithms primarily, with specific focus on how to process large data sets and extract features from this. These include:
* Processing GPS data to remove data drops
* Kalman Filtering examples
* Data clustering algorithms
* Path extraction from trajectories
# [Path Planning and Geometric Tools for Maps](https://github.com/ivsg-psu/ivsg_master/wiki/Path-Planning)
Path Planning and Geometric Tools for Maps includes algorithms to extract paths from traces of cleaned GPS data, plan paths through obstacle fields and in network graphs, tools to generate random maps, and geometric tools. Specific subsections include:
* Averaging methods for repeated traversals of the same lanes
* Extraction of individual lanes for multi-lane roads with lane-changes
* Determination of decision points given trajectories
* Geometric calculation of visibility graph methods

# [Databases of Vehicle and Road Measurements](https://github.com/ivsg-psu/ivsg_master/wiki/Databases)
Databases of Vehicle and Road Measurement repos deal with the process of storing and retrieving data from databases. They include:
* Setting up database access (PostGres) within MATLAB
* Schema used to store road information within databases
* Pulling data out of databases for use in simulations

# [Traffic Simulators](https://github.com/ivsg-psu/ivsg_master/wiki/Traffic-Simulators)
Traffic Simulator repos include algorithms and codes that enable simulation of large numbers of vehicles on road networks, e.g. traffic simulations. Codes include:
* Comparisons of different traffic simulations tools - e.g. why we chose AIMSUN
* Getting started with AIMSUN
* Interacting with AIMSUN via ROS in non-real-time modes
* Real-time interaction with AIMSUN
* Import of real-world road information into AIMSUN
* Calibration of model parameters

# [Vehicle and Sensing Hardware](https://github.com/ivsg-psu/ivsg_master/wiki/Hardware)
Vehicle and Sensing Hardware repos include codes, diagrams, and CAD models for our vehicles, including:
* Mapping van
* P1 - the by-wire racecar
* The steer-by-wire tractor trailer
* The wheelchair
* The RC car builds
* Simulator hardware builds

# [Vehicle Simulations](https://github.com/ivsg-psu/ivsg_master/wiki/Vehicle-Simulations)
Vehicle Simulation repos include simulation tools for vehicle behaviors including:
* Vehicle chassis models
* Powertrain models
* Driver models
* Friction estimators
* State estimators

# [Driving Simulators](https://github.com/ivsg-psu/ivsg_master/wiki/Driving-Simulators)
Driving Simulator repos include code for interacting with a driving simulator including:
* Choosing a simulation environment for visualization (what is out there?)
* Setting up Blender and Unity for visualization
* Automated road generation in Blender
* Importing real-world geometric information
* Hardware interfaces to the driving simulator

# [Errata](https://github.com/ivsg-psu/ivsg_master/wiki/Errata)
Errata repos include codes and items that just don't really fit anywhere else. These include:
* The group webpage repo
* Tutorials 
* Games and challenges for coding practice within the team


