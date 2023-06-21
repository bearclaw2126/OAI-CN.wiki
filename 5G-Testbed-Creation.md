# Purpose and Goals 
For this project the desired outcome is to create a 5G testbed that will serve as a base for future experiments and testing of 5G technologies.
This repository and wiki will serve as a hub for all data and software related to the project as well as information related to 5G technologies to provide in-depth understanding.
## System overview
**Most pictures below and info are from Ettus 5G architecture project [Ettus 5G Reference Architecture](https://kb.ettus.com/OAI_Reference_Architecture_for_5G_and_6G_Research_with_USRP#Abstract)
![](https://kb.ettus.com/images/e/ec/Drawing1.png)
The 5G architecture will consist of three main systems. The Core Network (CN), the g Node Base (gNB), and the User Equipment (UE). 

* The CN will serve as the central backbone of the 5G network mainly handling all management and access related functions.
* gNB is the "transmission tower" within the network it serves as the radio communications to the UE, and Radio Resource Management (RRM).
* The UE is the receiver of the network and can be anything with 5G capabilities i.e., a phone, sdr. 

Creating a Stand-alone network (SA) means that the 5G network functions will be cloud-native, the CN serves as the management while a single gNB is built to transmit and receive data from a UE or a group of UEs. The goal is to have a CN and a gNB that is capable of testing and accepting a wide range of UEs. 
Ettus utilized three different pcs all connected by ethernet to represent each of the three components, the major difference in this project is the utilization of only two PCs with the one as the CN and gNB, while the second serves as a UE with a SDR in soft-modem configuration 

Below the following sections will explain implantation as well as document the creation of the network.
## Hardware 
For this project, the focus will be using a series of SDRs from Ettus to create the network.
* The gNB will consist of a X410 SDR which is capable of up to 7Ghz center frequency 
* For the UEs a series of B210s SDR will be used to test the network
## Core Network
Since the CN is the heart of the architecture the first step is to design a CN that is capable of doing a simple deployment. 
OAI contains multiple versions for 5G-Core software that is able to be implemented. The focus for this project is the basic-deployment-vpp system due to allowing quick tests using gNB sim and future application development. 
![](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nrf/-/wikis/images/all_roadmap_v2_global.png)
The CN is made of multiple functions of which are covered more in-depth at this portion of the wiki [components](https://github.com/bearclaw2126/OAI-CN/wiki/Components)

### CN setup 
Prototyping the initial CN is based on using a prebuilt image from OAI and modifying the configuration files to suit our equipment and functions.
The focused will be on utilizing Docker a program designed around containers which allow the ability to create isolated environments inside a host machine this allows an ease of use to deploy different programs within a single host without interfering with each other. 
Docker images will be built and hosted at this repository for ease of deployment on any PC running Ubuntu. Docker containers will be prebuilt using a docker-compose file which deploys with all the necessary containers. 

The host machine will host the CN network as well as the gNB, the two will be separated using either a virtual machine or a docker container running a simplified Linux Operating System. This allows to reduce the use of three PCs down to two and since the B210 contains a OS itself future updates will involve stand-alone UEs without soft-modem methods.

## gNB 
The gNB for this case is a X410 sdr, by 3GPP standards the gNB will handle all communications with the UE as well as Radio Resource Management. Due to the resources required to handle the gNB processing the X410 must be configured in a soft modem configuration. Initial plans for the X410 are to use a wired connection with the B210 in a series of attenuators to process the signal across the wire, this simplified model allows to eliminate over the air issues until the system is built properly. Once done a later implementation will involve the use of wireless transmission as the final goal.

