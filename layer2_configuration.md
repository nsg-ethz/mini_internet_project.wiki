# Layer-2 configuration

You can define one or more layer-2 networks inside every AS.
You can do this through three configuration files that describe these layer-2 networks.
These configuration files are applied on one or more ASes, according to the `AS_config.txt` file.
In the following, we explain each configuration file and give an example.

## [`l2_switches.txt`](https://github.com/nsg-ethz/mini_internet_project/tree/master/platform/config/l2_switches.txt)

This file lists the switches in the layer-2 networks included in an AS.
The following table shows an example of this configuration file. 

```
C1     C2     C3           C4          C5
------------------------------------------
DCN    S1    ZURI   11:11:11:11:11:11   1
DCN    S2    BASE   22:22:22:22:22:22   2
DCN    S3    N/A    33:33:33:33:33:33   3
DCS    S4    GENE   44:44:44:44:44:44   4
```

Below is the description of each column.

```
C1: Name of the layer-2 networks. Here DCN (resp. DCS) means Data Center North (resp. South). 
C2: Name of all the layer-2 switches.
C3: Router to which every layer-2 switch is connected to.
C4: The MAC address to use on every the switch and that will serve as an 'ID'.
C5: The bridge ID to use for every switch in the spanning tree computation.
```

Note that a router can only be connected to one L2 network, but a layer 2 network can be connected to one or more routers.

:information_source: When a switch is connected to a router, it must also be indicated in the third column of the `l3_router.txt` configuration file,
which list the L3 routers. In the `l3_router.txt` configuration file, the name of the L2 network must always be preceded by `L2-`.

## [`l2_hosts.txt`

The first column indicates the name of the L2 network. The second line indicates the name of the switch. By default, there are three switches (CERN, ETHZ and EPFL). The third column indicates whether one switch is connected to a L3 router, here by default CERN is connected to the router GENE and ETHZ is connected to the router ZURI. The fourth column indicates the MAC address used as an 'ID' to configure the switch. Finally, the fifth column indicates the bridge ID used in the Spanning Tree computation. 
information_source Whenever you want to configure your own topology with your custom L2 network, you must follow the same naming convention. We recommend you to look into the directory examples/config_l2 for more details.

layer2_links_config.txt: This file indicates how the l2 switches are interconnected. For instance by default ETHZ is connected to CERN and EPFL, etc. The last two columns indicate the throughput and the delay of the link, respectively. The first and third columns indicate the name of the L2 network in which the switches in the second and fourth columns are, respectively. The L2 names should be identical since it is not possible to connect two switches that are in two different L2 network.

layer2_hosts_config.txt: This file indicates the hosts that are in the layer 2 network, the docker image they are running and to which switch they are directly connected to. For instance the host student_1 is by default in the L2 network named UNIV, runs the docker image thomahol/d_host and is connected to CERN. The next two columns indicate the throughout and delay, respectively. The last column indicates the VLAN the host belongs to. Observe that a host can be a VPN server, in which case it must start with "vpn_".


