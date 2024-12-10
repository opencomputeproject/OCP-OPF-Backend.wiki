 # BananaPi-R4 (Work in Progress)
 
 Initial OCP OPF firmware distribution software is targeting the low cost entry level bananapi-r4 router ([more info (ext)](https://wiki.banana-pi.org/Banana_Pi_BPI-R4)). It is configuring the router into a managed switch mode, and doesn't provide specific routing capabilities by default. As to be managed, the switch is going to issue a DHCP request during its boot process and will gather all switch ports into a single switch entity. Virtually any ports could be used to create uplink connectivity except 10G SFP LAN port which is dedicated to cluster heartbeat features and DRBD synchronization process when activated in cluster mode.

We do recommend to use the 10G SFP WAN port as uplink, through an SFP+ connectivity or by using an RJ45 adapter leaving remaining RJ45 ports for BMC boots.

 ## First boot

The first boot is requiring initial configuration and needs the serial port of the switch to be connected to a terminal as to provide basic setup parameters. The questions asked covers cluster mode, and HTTP Proxy requirement into the network to which the switch is connected to.

 ## Configuration

 ### OpenBMC Tarball
 #### Tarball format
 #### Injecting OpenBMC tarball
 #### Selecting default OpenBMC Image
 #### Removing OpenBMC Image 

 ### ROM 
 ### OCP Test and Validation pre-built images
 
 ### clients
 #### Starting client
 #### Removing client 