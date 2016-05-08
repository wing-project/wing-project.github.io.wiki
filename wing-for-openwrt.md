# Wing for OpenWRT

This page describes how to obtain and run Wing on one of the supported platforms. Other hardware platforms may require some adaptations. The WING SDK currently supports (officially) the following platforms:

*  PCEngines ALIX (should work also on the Soekris net55xx boards)
*  Gateworks Cambria GW2358-4 

[OpenWRT](http://openwrt.org/) has been selected as Operating system for our testbed. 

OpenWRT is a minimalist BusyBox/Linux distribution released under a GPL license. It provides an automated system for downloading the source code for both the kernel and the userspace tools, and compiling it to work on any supported platform. 

Moreover, OpenWRT is also characterized by a small memory and disk footprint which makes it suitable for a wide rage of networking devices and provides an hardware configuration and maintenance abstraction through a custom system and package configuration facility called UCI (Universal Configuration Interface)

## Using a pre-built firmware

The easiest way to run Wing is to download a pre-compiled firmware image, flash it on a compact flash, and plug it in a supported wireless router. Pre-build firmwares can be downloaded from the [Downloads](Downloads) page.

Please note that, like the default OpenWrt images, our firmware does not sets a default password. It is then necessary to telnet into the router using the serial interface and set a password. After this step is completed it will be possible to remotely access the router using ssh. The default LAN IP is 10.0.0.1.


## Building the firmware from scratch

A clone of the official OpenWRT repository can be checked out using

    git clone https://github.com/wing-project/wing-openwrt.git
    
This repository includes the Wing packages feed and a set of patches for the wireless drivers (tested only on the ath5k and ath9k drivers) adding support for frame injection at arbitrary rates in both 11abg and 11n modes.

Let $OPENWRT_HOME be the directory where the sources have been checked out, switch to the OpenWRT directory:

    cd $OPENWRT_HOME

Update the wing packages feed and install the ''wing'' package:

    ./scripts/feeds update
    ./scripts/feeds install -p wing wing

Configure the build process:

    make menuconfig

Select the ''wing'' package that can be found into the ''Network'' section. Then leave the configuration interface selecting ''Yes'' when prompted if you want to save the configuration.

Finally run:

    make defconfig && make

When the build process is finished, the resulting firmwares and packages will be available in the ''$OPENWRT_HOME/bin'' directory.
## Installation

### PCEngines ans Soekris boards

A pre-built image can be transfered to a compact flash card using the ''dd'' command available in any GNU/Linux distribution, e.g.the following command will overwrite whatever is present on the /dev/sdb device:

    dd if=wing-x86-alix_madwifi-nightly-jffs2-128k.img of=/dev/sdb

If you built the firmware from scratch following the instruction provided above you can use the ''dd'' from the $WING_HOME directory and provide the full path to the image:

    dd if=bin/releases/nightly/x86/wing-x86-alix_madwifi-nightly-jffs2-128k.img

Alternatively you can use the compact flash programming utility included in the repository:

    sudo ./willitrun -t XA-100 -d /dev/sdc

The previous command will overwrite wathever device is plugged at ''/dev/sdc'' with a firmware suitable for a PC Alix platform equipped with WiFi cards supported by the Madwifi driver. Please refer to [Downloads](software/downloads) section for a list of the available product codes.

After rebooting the router the mesh should be up and running. 

### Gateworks Cambria boards

In order to install the WING firmware (or any other firmware) on a Gateworks Cambria, you must satisfy the following prerequisites:

 1.  Install a tftp server and configure it to listen at the 192.168.3.1/24 address.
 2.  Obtain both the kernel and the root partition images. A pre-compiled version of both images can be found in the [Downloads](software/downloads) section.
 3.  Save the two images in the root directory of the tftp server.
 4.  Connect the tftp server and Cambria board using a crossover Ethernet cable (port 1).
 5.  Connect the Cambria board and the server using a 9-pin M/F null modem cable.
 6.  From the server, configure a terminal emulation program (e.g. minicom) using the following parameters: 115200 baud, 8 data bits, 1 stop bit, no parity, and no flow control.
	
At this point you can run the terminal emulator, power on the node, and press CTRL+C to access the bootloader CLI. Note that the factory network configuration for the Gateworks boards is the following:


*  IP Address: 192.168.3.2/24

*  Gateway: 0.0.0.0

*  Default server: 192.168.3.1

The default configuration can be changed using the ''fconfig'' command. 

The factory flash memory configuration is the following: 

| Name           | FLASH addr | Mem addr   | Length     | Entry point | 
| ----           | ---------- | --------   | ------     | ----------- | 
| RedBoot        | 0x50000000 | 0x50000000 | 0x00080000 | 0x00000000  | 
| FIS directory  | 0x51FE0000 | 0x51FE0000 | 0x0001F000 | 0x00000000  | 
| RedBoot config | 0x51FFF000 | 0x51FFF000 | 0x00001000 | 0x00000000  | 

The first partition contains the bootloader program (redboot), the last two partitions contain configuration parameters. As you can notice, flash memory starting from address 0x50080000 to address 0x51FD9999 is free and can be used for the OpenWRT operating system.

The following commands will create two new partitions on the flash memory, linux and rootfs. The first one contains the OpenWRT kernel, while the second one contains the OpenWRT root file system. If something goes wrong, the flash memory can be restore to the factory configuration by using command ''fis init''.

    fis unlock -f 0x50000000 -l 0x2000000
    fis init

    load -r -v -b 0x00800000 wing-ixp4xx-cambria_madwifi-nightly-zImage
    fis create linux

    load -r -v -b 0x00800000 wing-ixp4xx-cambria_madwifi-nightly-squashfs.img
    fis create rootfs

After successfully executing these commands, OpenWRT can be loaded by entering:

    fis load linux
    exec


## Configuration

### Network section

This package adds support for the *wing* protocol type in the interface section of the network configuration. This protocol type does not need an ifname option set in the interface section. The interface name is derived from the section name, e.g. config interface *mesh* would result in an interface named *wing-mesh*. The IP address is automatically generated by the initialization scripts using the last 3 bytes of the first wireless interface used to build the mesh backhaul. Network interfaces using the *wing* protocol are associated to a Tap interface which is configured as $prefix.X.X.X and uses multi-hop routing. 

    config 'interface' 'mesh'           
    	option 'proto' 'wing'       
    	option 'profile' 'bulk'     
    	option 'rc' 'minstrel'   
    	option 'ls' 'fcfs'
    	option 'metric' 'wcett'       
    	option 'prefix' '6'           
    	option 'period' '10000'           
    	option 'tau' '100000'           
    	option 'debug' 'true'

| Option  | Type    | Mandatory | Default  | Description                                                                                        | 
| ------  | ----    | --------- | -------  | -----------                                                                                        | 
| profile | String  | No        | bulk     | Click modular router's configuration template (only *bulk* is available at the moment).          | 
| rc      | String  | No        | minstrel | Rate control algorithm (//static//, *madwifi*, *autoratefallback*, *probetx*, *minstrel*). | 
| ls      | String  | No        | fcfs     | Link scheduling algorithm (only *fcfs* is available at the moment).                              | 
| metric  | String  | No        | wcett    | Link metric (//hopcount//, *etx*, *ett*, *wcett*).                                           | 
| prefix  | Integer | No        | 6        | First byte of the mesh interface's IP address.                                                     | 
| period  | Integer | No        | 10000    | Probing period.                                                                                    | 
| tau     | Integer | No        | 100000   | Smoothing window.                                                                                  | 
| debug   | Boolean | No        | True     | Enable verbose debug. Logs are saved at */var/log/wing-$ifname.log*.                             | 

### Wireless section

In order to build the mesh backhaul, the *wing* protocol exploits wireless interfaces operating in monitor mode. At least one of such interfaces must be defined in */etc/config/wireless*, as for example, in case of a Wireless NIC supported by the madwifi driver:

    config 'wifi-device' 'wifi0'
    	option 'type' 'atheros'
    	option 'hwmode' '11g'
    	option 'channel' '1'

    config 'wifi-iface'
    	option 'device' 'wifi0'
    	option 'mode' 'monitor'

Likewise, in case of a Wireless NIC supported by the mac80211 stack:

    config 'wifi-device' 'phy0'
      option 'phy' 'phy0'
      option 'type' 'mac80211'
      option 'channel' '40'
      option 'hwmode' '11na'

    config 'wifi-iface'
      option 'device' 'phy0'
      option 'mode' 'monitor'

All the wireless interfaces operating in monitor mode define in */etc/config/wireless* are automatically used by the wing protocol. Note that both the *hwmode* and the *channel* options are mandatory.

## Usage

The mesh interface can be brought up and down using the standard OpenWRT commands:

    ifup mesh

and

    ifdown mesh

Wing should be able to automatically detect if the node is supposed to act as mesh gateway or rather as mesh router. In particular the node will advertise itself as a default gateway for the mesh network if a default route that is not using the ''wing-mesh'' device is active, i.e. if the ''route -n command'', produces an output similar to (notice the last line starting with ''0.0.0.0''):

    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    192.168.9.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0
    6.0.0.0         0.0.0.0         255.0.0.0       U     0      0        0 wing-mesh
    10.0.0.0        0.0.0.0         255.0.0.0       U     0      0        0 br-lan
    0.0.0.0         192.168.9.254   0.0.0.0         UG    0      0        0 eth0

In this case Wing will start sending out Network Association (HNA) messages for the default route. HNA messages are used by the mesh router to inject external routing information into the mesh network. Each HNA specifies that a certain Host/Network can be reached trough a particular node. The list of currently advertised HNAs can be obtained with the following command:

    read_handler wr/gw.hnas

which, for a mesh gateway, should produce an output similar to:

    0.0.0.0 0.0.0.0 6.35.170.123

This line means that the host ''6.35.170.123'' is a suitable gateway for the default route (''0.0.0.0/0.0.0.0''). Multiple gateways can be active at the same time for a certain same route. Mesh routers in the network will then use the closest gateway for a particular network.

## Handlers

Being implemented using the Click modular router, the routing daemon exports a number of handlers that can be used to interact with the router, here follows a short list of some of the supported handlers:

| Handler                                  | Access     | Comments                                                                                                                                              | 
| -------                                  | ------     | --------                                                                                                                                              | 
| lt.hosts                                | Read-only  | Lists the hosts currently known to the router. For each host, the list of supported wireless interfaces is provided.                                  | 
| lt.routes | Read-only  | Lists the routes currently known to the mesh router. For each destination, the list of hops and the corresponding link metrics are provided.         
| lt.links   | Read-only  | Lists the links currently known to the router.                                                                                                        | 
| arp.table | Read-only  | Prints the ARP Table.                                                                                                                                 | 
| wr/es/es_$1.bcast_stats                  | Read-only  | Prints the link probing statistics for interface ''$1''. Replace $1 with the id of the interface from which you want to print the probing statistics. | 
| wr/querier.static_routes                 | Read-only  | Prints the currently defined static routes.                                                                                                           | 
| wr/querier.add_static_route              | Write-only | Adds a new static route.                                                                                                                              | 
| wr/querier.del_static_route              | Write-only | Removes an existing static route.                                                                                                                     | 
| wr/gw.gateway_stats                      | Read-only  | Lists the gateways currently available on the network.                                                                                                | 
| wr/gw.hnas                               | Read-only  | List the HNAs (Host-Network Associations) currently broadcasted by the router.                                                                        | 
| wr/gw.hna_add                            | Write-only | Create a new entry in the HNA (Host-Network Associations) Table.                                                                                      | 
| wr/gw.hna_del                            | Write-only | Remove an existing entry from the HNA (Host-Network Associations) Table.                                                                              | 
| wr/gw.hna_clear                          | Write-only | Remove all the entries from the HNA (Host-Network Associations) Table.                                                                                | 

Read-only handlers can be queried using the *read_handler* shell script using the following syntax:

    read_handler `<handler>`

Writable handlers can be polled using the *write_handler* shell script using the following syntax:

    write_handler `<handler>` `<value>`

### lt.hosts

Lists the hosts currently known by the local node.

    read_handler lt.hosts

Each entry consists of both the host's IP address and the interface id separated by a colon '':''. The interface id ''0'' refers to the node itself.

    6.35.170.122:0
    6.35.170.122:1
    6.35.170.122:2
    6.35.170.123:1
    6.35.170.123:2
    6.35.170.123:0
    6.35.170.152:1
    6.35.170.152:2
    6.35.170.152:0

### lt.links

Lists the link currently known to the local node.

    read_handler lt.links

Each entry consist in the source/destination interfaces followed by the link metric and frequency. The remaining two integers are respectively the link sequence number and the link age.

    6.35.170.152:1 6.35.170.122:1 768 2412 1302466661 3
    6.35.170.122:1 6.35.170.152:1 768 2412 1302466661 3
    6.35.170.122:0 6.35.170.122:1 1 1 1302466661 3
    6.35.170.122:1 6.35.170.122:0 1 1 1302466661 3
    6.35.170.123:1 6.35.170.122:1 1262 2412 1302466661 3
    6.35.170.122:1 6.35.170.123:1 1323 2412 1302466661 3
    6.35.170.123:0 6.35.170.123:1 1 1 1302466661 3
    6.35.170.123:1 6.35.170.123:0 1 1 1302466661 3
    6.35.170.152:0 6.35.170.152:1 1 1 1302466661 3
    6.35.170.152:1 6.35.170.152:0 1 1 1302466661 3

### lt.routes

Lists the routes currently known to the local node.

    read_handler lt.routes

Each entry is a route (WING uses source routing). The first column is the destination followed by the number of hops and by the route metric. The rest of the line is the actual path followed by the packet. For each hop, both the link metric and frequency are reported. Each route starts and ends with the interface id zero. 

    6.35.170.122 hops 1 metric 2833 0:6.35.170.123:1 (2833, 2412) 1:6.35.170.122:0
    6.35.170.152 hops 2 metric 3661 0:6.35.170.123:1 (2833, 2412) 1:6.35.170.122:1 (828, 2412) 1:6.35.170.152:0

For example the first line refers to a single hop path from the first interface of node 6.35.170.123 to the first interface of node 6.35.170.122. The link metric, computed using ETT, is equal to ''2833'' usec while the link is operating on channel 1 (2412 MHz).

### arp.table

Dumps the arp table.

    read_handler arp.table

Each entry reports the mapping between an interface and its MAC address. The integer that follows the MAC address is the amount of time (in seconds) since the last time a packet was received from that interface.

    6.35.170.123:1 1 06-0C-42-23-AA-7B 0.865000 
    6.35.170.122:1 1 06-0C-42-23-AA-7A 0.755000
    6.35.170.123:2 1 00-0C-42-23-AA-70 0.118000


## License

Code is released under a BSD license.