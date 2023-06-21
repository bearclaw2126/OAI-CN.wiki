# Introduction
This page contains all the information regarding the modules and functions contained in the CN, along with in-depth explanations of each element for reference to the project. Bottom section contains testing and validation methods.

![](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nrf/-/wikis/images/all_roadmap_v2_global.png)

## AMF
The Access and Mobility Management Function (AMF) is a key component of the 5G core network. It is responsible for managing the access and mobility-related aspects of user devices and sessions. Some of the key functions performed by the AMF include: 

* Registration and authentication of user devices: The AMF handles the initial registration and authentication process when a device connects to the 5G network. It verifies the identity of the device and establishes a secure connection.

* Mobility management: The AMF manages the mobility of devices as they move across different network areas or connect to different access points. It handles tasks such as tracking the location of devices, handovers between base stations, and managing session continuity.
## SMF
Session Managment Function forms the network functions that manages user sessions in the 5G network as well as session related services.

## UPF
UPF stands for User Plane Function in a 5G core network. It is a key network function responsible for handling the user plane data traffic in the 5G network. The UPF is primarily responsible for the routing, forwarding, and processing of user data packets between the 5G core network and the user equipment (UE). In short it handles connection to the RAN and sending the correct packets to the internet. 



## NRF
NRF (Network Repository Function):
The Network Repository Function (NRF) is an important component of the 5G Service-Based Architecture (SBA). It serves as a central repository for storing and distributing information about network functions and services within the 5G core network. The NRF performs the following functions:

* Service discovery and registration: The NRF provides a registry where network functions can advertise their services and capabilities. It enables other network functions to discover and register with the appropriate services based on their needs.

* Service binding and selection: When a network function needs to communicate with another function, the NRF helps in selecting the appropriate instance of that function based on factors such as availability, location, and performance.

* Load balancing and scalability: The NRF assists in load balancing across multiple instances of network functions, ensuring efficient resource utilization and scalability within the 5G core network.

