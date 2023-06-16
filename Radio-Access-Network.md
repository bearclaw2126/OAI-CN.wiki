# RAN
The RAN handles mainly sending and receiving packets from the Mobile Core to a set of UEs. In does so by management and scheduling of a radio spectrum

 ## Packet Processing Pipeline
These are a set of protocols of how it handles incoming packets from the Mobile Core and what is required to send off to a specific UE.
![](https://5g.systemsapproach.org/_images/Slide110.png)
The above picture describes the services utilized by the pipeline as a protocol stack.

1. Radio Resource Control (RRC) This serves to configure the policy aspects of the pipeline.
2. Packet Data Convergence Protocol(PDCP) Compression and decompression of IP headers, ciphering and deciphering.
3. Radio Link Control (RLC) Does segmentation and reassembly of packets as well a point of error correction using automatic repeat request. 
4. Media Access Control (MAC) Handles buffering, multiplexing, demultiplexing segments also handles what segments are sent and when
5. Physical (PHY) Handles coding and modulation 

