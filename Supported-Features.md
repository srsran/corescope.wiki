# Supported Features
The application creates one or more UE with a stable data connection to a 5G core network. The following features are supported:

Application:
* gNodeB component with NGAP and GTPU
  * connects to Core Network tested with Open5Gs
* multiple independent UE
  * connecting to Core Network via gNodeB component
  * IP interface
  * per-UE USIM configuration
  * full-rate bidirectional data transfer
 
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

{TO DO}