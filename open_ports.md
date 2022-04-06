# Open ports

In this section we will list all the ports that the mini-Internet uses for various purposes.
We also explain how to use these ports with the platform.

More generally, we recommend that use a firewall such as `ufw` and close all ports but the one 
used by SSH and the ones used for the mini-Internet.

In a nutshell:
```
2000+: for the SSH port forwarding.
10000+: for the VPN servers.
443: for the web server access with HTTPS.
80: for the web server access with HTTP.
3080: for krill.
```

## Ports for SSH access

Students access their devices from a proxy container that is accessible via SSH.
SSH port forwarding must be used within the server hosting the mini-Internet
to tunnel ssh connections for a particular port to 
the proxy container of one particular group. A port number is thus 
assigned to every group.

By default, we adopt the following scheme for the mapping port to group number: `2000+group_number`.
These port must be open. The script `utils/ssh/port_forwarding.sh`, that is used to [make the SSH tunnels](port_forwarding)
also opens these ports using `ufw`.

## Ports for VPN access

Students can also access the mini-Internet VPN servers that are running within the mini-Internet.
To do that, one port per VPN server must be opened. 

You can find the port of the VPN servers by looking at their configuration file, which is 
available in the `groups` directory. For instance, for group X and the VPN server Y, the port
is indicated in the file `groups/gX/vpn/vpn_Y/server.conf`. 
Basically, the scheme that we follow to allocate the ports for the VPN server is the following:
we start at port 10000 and iterate over all the groups and VPN servers. We just increment the port number at every iteration.   


## Ports for the Website

When the mini-Internet starts, it runs a webserver (in a container) that listens on port `443`.
If krill is running, then the krill webserver is accessible from outside using port `3080`.
