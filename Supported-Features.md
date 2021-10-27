# Supported Features
The application creates one or more UE with a stable data connection to a 5G core network. The following features are supported:

Application:
* gNodeB component with NGAP and GTPU
  * Tested with Open5GS, Amarisoft and Free5GC
* multiple independent UE
  * Connecting to Core Network via gNodeB component
  * IP interface
  * Per-UE USIM configuration
  * Full-rate bidirectional data transfer
 
5G NAS Procedures:
* Registration procedure
* Deregistration procedure
* PDU Session establishment procedure
* Authentication procedure
* Identification procedure

NGAP Procedures:
* NGAP Setup procedure 
* Initial Context Setup procedure
* UE Context Modification procedure
* PDU Session Resource Setup procedure

Configuration:
+ `corescope.conf` Configure gNodeB parameters and general settings

# Limitations 
User Plane:
* Only IPv4 is currently supported 

Network Slicing (Not supported yet):
* SST = 1 and SD = 0 is the default configuration for PDU session requests