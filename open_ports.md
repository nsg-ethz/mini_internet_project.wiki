# Open ports

In this section we list all the ports that the mini-Internet uses for various purposes.

More generally, we recommend to use a firewall such as `ufw` and close all ports but the one 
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
These ports must be open. The script `utils/ssh/port_forwarding.sh`, that is used to [make the SSH tunnels](port_forwarding)
also opens these ports using `ufw`.

## Ports for VPN access

Students can also access the mini-Internet using VPN servers that are running within the mini-Internet.
To do that, one port per VPN server must be opened. 

You can find the ports of the VPN servers by looking at their configuration file, which is 
available in the `groups` directory. For instance, for group X and the VPN server Y, the port
is indicated in the file `groups/gX/vpn/vpn_Y/server.conf`. 
Basically, the scheme that we follow to allocate the ports for the VPN servers is the following:
we start at port 10000 and iterate over all the groups and VPN servers. We just increment by one the port number at every iteration.   


## Ports for the Website

When the mini-Internet starts, it runs two webservers: the main one and one for krill.
However, we use a proxy container to access these two servers from outside.
The port `443` (resp. `80`) is used to direct HTTPS (resp. HTTP) traffic to the main webserver wheres
port `3080` is used to direct HTTP or HTTPS traffic to the krill webserver.
