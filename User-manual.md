 # BananaPi-R4 (Work in Progress)
 
 Initial OCP OPF firmware distribution software is targeting the low cost entry level bananapi-r4 router ([more info (ext)](https://wiki.banana-pi.org/Banana_Pi_BPI-R4)). It is configuring the router into a managed switch mode, and doesn't provide specific routing capabilities by default. As to be managed, the switch is going to issue a DHCP request during its boot process and will gather all switch ports into a single switch entity. Virtually any ports could be used to create uplink connectivity except 10G SFP LAN port which is dedicated to cluster heartbeat features and DRBD synchronization process when activated in cluster mode.

We do recommend to use the 10G SFP WAN port as uplink, through an SFP+ connectivity or by using an RJ45 adapter leaving remaining RJ45 ports for BMC boots.

 ## Storage configuration

The Bananapi-R4 router can support an nvme M2 drive. We do recommend to install one with a minimum size of 128GB. The drive will be used to host the OpenBMC images, ROM images and all firmware images and revisions which will be distributed through the switch to the client.

 ### Performance considerations

Even if it is possible to use exclusively a microSD card to run the O/S and storage area of the device, it is recommended to use the nvme setup as to enhance performances. The iSCSI targets are going to be created into the available r/w storage area within the /var/lib/iscsi_disks mount point. If no nvme are detected all clients are going to read and write from the microSD card leading to poor I/O performances and increased wear of the device.

 ## Prepare the SD card

Download a pre-compiled image [bpi-r4_jammy_6.8.0.img.gz](https://github.com/opencomputeproject/OCP-OPF-Backend/releases/download/v1/bpi-r4_jammy_6.8.0.img.gz) to a system with an microSD card reader. Install into the reader a microSD card which has a minimum size of 16GB (The current image is around 7GB) and issue the following commands after having identified the device number of your SD card reader (into our example rdisk2). 

`gunzip bpi-r4_jammy_6.8.0.img.gz`
`dd bs=4M status=progress conv=notrunc,fsync if=bpi-r4_jammy_6.8.0.img of=/dev/rdisk2`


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