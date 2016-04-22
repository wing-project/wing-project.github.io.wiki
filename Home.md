# WING - Wireless Mesh Network for Next-Generation Internet

WING started as a 3 years research project on Wireless Mesh Networks, sponsored by the Italian Ministry of University and Research and led by CREATE-NET and Technion. The project aimed at fostering the scientific cooperation between CREATE-NET and the Technion through the creation of a top-level international research team in the area of algorithms and protocols for wireless networking, able to stay at the forefront of technological and scientific research through the integration of the different competences owned by the two proposing institutions. 

Part of the developed software is built on top of [Roofnet](http://pdos.csail.mit.edu/roofnet/doku.php), an experimental 802.11b/g mesh network developed by the [MIT CSAIL](http://csail.mit.edu/). WING extends the original project by adding support for multiple radio interfaces, WCETT routing metric, and autonomic channel assignment. All the developed software modules have been released under a BSD License and are made fully available to the research community.


*  [System design and features](design/testbed). A detailed description of the system architecture and components.

*  [Wing for OpenWRT](software/embedded): How to build and run WING on an embedded platform using [OpenWRT](http://openwrt.org/). 

*  [Wing for desktop Linux](software/notebook): How to build and run Wing on a generic Linux machine (e.g. your laptop). You will need a set a PCs each of them equipped with a WiFi card supported by the [madwifi](http://madwifi-project.org/wiki/Compatibility) driver.

*  [Click modular router](software/click). Packages for the Click Modular Router.

*  [OpenWRT](software/openwrt). Packages for OpenWRT (Development branch).

*  [Downloads](software/downloads). Software released by the Wing project.

*  [Links on wireless mesh networking](links). Misc links on wireless mesh networking.

## Research directions


*  [Adaptive traffic aggregation](directions/traffic_aggregation): A packet concatenation scheme capable of boosting the voice capacity of the network.

*  [Opportunistic scheduling](directions/opportunistic_scheduling): An opportunistic scheduler addressing the *IEEE 802.11 performance anomaly*.

*  [QoS Provisioning](directions/qos_provisioning): A DiffServ framework providing soft QoS bounds over wireless mesh networks.

*  [TBMGA](directions/tbmga): Tree-Based Routing in Multi-Gateway-Association based Wireless Mesh Networks.

*  [Multi-radio](directions/channel_assignment): An interference and traffic aware channel assignment (ITACA) scheme.

*  [TUNEGreen](directions/power_consumption): A Distributed Energy Consumption Monitor for Wireless Networks.

*  [Publications](publications): Papers describing the achieved results.

## Main Features


*  **Multi-radio support.** Multiple radio interfaces support delivers improved spatial reuse and enhanced system throughput. An interference and traffic aware channel assignment algorithm is used in order to dynamically assign the operating frequencies.

*  **Auto-configuration.** No need of configuration, mesh boxes works out of the box. WING nodes automatically detect whether they are relays or gateways. The node auto-configures itself as gateway if an IP address can be obtained using DHCP over one of its interfaces. 

*  **Three-tiers architecture.** Internet connectivity is provided by the Mesh Gateways using either wired or wireless links. This is useful in three-tiers architectures where the gateways are connected to a bandwidth aggregation point using point-to-multipoint wireless links, Currently supported technologies are: WiFi, WiMax, and UMTS.

*  **QoS Support.** WING implements several QoS enhancements aimed at improving the voice capacity of the system and at providing performance isolation among competing flows in noisy environments. Traffic differentiation is provided by means of a multi-queue system based on the DiffServ framework.

## Scenarios


*  **Increased coverage in outdoor WiMAX networks.** An hybrid WiMAX/Wi-Fi mesh architecture can decrease the number of WiMAX base stations needed to obtain good coverage. 

*  **Reduced dead zones in Enterprise Indoor Wi-Fi networks.** A hybrid WiMAX/WiFi mesh architecture can provide ubiquitous indoor coverage for office/business environments.

*  **Embedded CPE.** WING imposes no additional hardware/software requirements on the client-side, making it possible to leverage the entire WiFi installed base. In dual-interface setups, the second wireless interface can be configured to serve a standard WiFi Access Point providing end-user with Internet connectivity.

*  **Fast provisioning.** The self-configuring mesh backhaul allows for drop-in network coverage only when/where needed. In case of a fully outdoor deployment, no additional equipment needs to be installed on the end-user side. WING is an excellent plug-in solution in existing and less reliable WiFi deployments.

*  **Embedded VoIP service.** WING supports out of the box VoIP functionalities that can be exploited by the end-users using any VoIP client (mobile handsets with WiFi capabilities are also supported, e.g., Nokia E-Series, RIM Blackberry, and Apples iPhone). 
 
## Mailing lists


*  [wing](http://diana.create-net-ml.org/cgi-bin/mailman/listinfo/wing), for both users and developers.

## Contacts


*  [Daniele Miorandi](daniele.miorandi@create-net.org) (Project Manager)

*  [Tinku Rasheed](tinku.rasheed@create-net.org)

*  [Roberto Riggio](roberto.riggio@create-net.org)

*  [Karina Gomez](karina.gomez@create-net.org)

