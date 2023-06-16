# RAN
The RAN handles mainly sending and receiving packets from the Mobile Core to a set of UEs. In effect it requires a broad control of aradio spectrum to due so.

 ## Packet Processing Pipeline
These are a set of protocols of how it handles incoming packets from the Mobile Core and what is required to send off to a specfic UE.
![](https://5g.systemsapproach.org/_images/Slide110.png)
The above picture describes the services utilized by the pipeline as a protocol stack.

. Radio Resource Control (RRC) This serves to confiure the policy aspects of the pipeline
. Packet Data Convergence Protocol(PDCP) Compression and decompression of IP headers, ciphering and deciphering.
. Radio Link Control (RLC) Does segmenation and ressaembly of packets as well a point of error corrrection using automatic repeat request 
. Media Access Control (MAC) Handles buffering, multiplexing, demultiplexing segments also handles what segments are sent and when.
. Physical (PHY) Handles coding and modulation 