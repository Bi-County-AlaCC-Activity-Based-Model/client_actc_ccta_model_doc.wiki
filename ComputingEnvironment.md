# Computing Environment
The hardware and software for the AlaCC model are described on this page.

# Hardware
A single server with the following characteristics:

Operating system: Microsoft Windows 10 Enterprise;
Processors: AMD EPYC 7763 64-Core Processor @ 2.44 GHz (32 cores, 64 logical processors);
Memory: 512.0 GB RAM

# Software to be installed by end user

## Citilabs Cube Voyager
The travel model currently uses version 6.5.1 of [Bentley](https://www.bentley.com/software/cube/) Cube software. Cube is used to build skims, manipulate networks, manipulate matrices, and perform assignments. Note: before installing Cube, make sure that Microsoft .NET Framework 3.5 is installed/enabled.

# Software included in package

These software tools are utilized to run various components of the AlaCC model. They are included in the *BCM_Software* folder and packaged as part of the model release. End users do not need to individually install any of the programs listed below. Instead, they can simply copy the entire BCM_Software folder to the computer where the model is being run.

## Java

AlaCC model operates on the open-source Coordinated Travel - Regional Activity-based Modeling Platform (or CT-RAMP) developed by [WSP](https://www.wsp.com/). Same as the one used by MTC's travel model one. The software is written in the [Java](http://java.com/en/) programming language. Because the CT-RAMP software compiles code "on-the-fly", the 64-bit Java Development Kit (version 1.8) is needed to run the CT-RAMP software. The Java Development Kit JDK 1.8.0.162 is included in the BCM_Software folder.

## CT-RAMP

CT-RAMP Java executable JAR file, related configuration files and the model parameters (UEC files) are all stored in the "BCM_Model" folder and packaged as part of the model release. When the end user creates a scenario they are automatically copied to the scenario folder. More details can be obtained in the [SetupConfiguration](https://github.com/wsp-sag/client_actc_ccta_model_doc/wiki/SetupConfiguration) page.

