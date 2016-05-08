# Wing for embedded devices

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

    git clone git://github.com/rriggio/openwrt.git
    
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

## License

Code is released under a BSD license.