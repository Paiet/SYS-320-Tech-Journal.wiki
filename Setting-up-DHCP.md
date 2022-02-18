How to set up DHCP in packet tracer.
------------------------------------

1.  Go into the server you wish to make a DHCP server --> Services tab --> DHCP
2.  Name the pool the name of the VLAN this will supply IPs to
3.  The default gateway is the router IP for the VLAN of choice
4.  DNS stays at 0.0.0.0
5.  Start IP fourth octet can be anything (use 10 or 100)
6.  Subnet mask for specific VLAN -- very important to get correct
7.  Set max users 50 above the required users for the VLAN
8.  When finished, click "Add"

Configuring a DHCP relay:
------------------------------------------------------------------------------------------------------------------------------------

1.  Open the router for your current vlan's cli
2.  "enable"
3.  "config t"
4.  "interface vlan xxx"
5.  "ip helper-address xxx.xxx.xxx.xxx" -- address of dhcp server
6.  "exit"
7.  repeat for all vlan's using dhcp

Go through and enable DHCP on all machines connected to these routers
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------