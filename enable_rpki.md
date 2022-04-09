# Enable RPKI

The mini-Internet can run the RPKI infrastructure so that routers can perform route origin validation. 
While in the actual Internet RPKI uses several root Certificate Authorities (CA) and relies on a hierarchy of CAs with multiple layers (e.g., using delegated RPKI), our mini-Internet uses a rather simple RPKI: there is only one root CA and then each AS has its own CA that is a child of the root CA. The CA of an AS runs in a host located in its AS. One AS hosts the root CA. 
To implement RPKI in the mini-Internet, we use krill and its test environment, which means that there is a single publication server that runs in host 
running the CA.

## Configuring RPKI

We now explain how to activate RPKI in the mini-Internet.

### Turn on the RPKI option in FRR

In the `config/daemons` configuration file used by the FRRouting, we need to activate RPKI by adding the `-M rpki` option:
```
bgpd_options="   -A 127.0.0.1 -M rpki"
```
Note that this is the default configuration.

### Activating the Certificate Authority

To activate the CA, we need configure one host within the mini-Internet to be the krill host.
To do that, in the `l3_routers.txt` file, the value in C3 before the colon should be `krill`.
For instance, in the default configuration that we provide, the host connected to the router `ZURI` in AS1 hosts krill.

:exclamation: For now, the implementation allows only one CA within the mini-Internet. We ensure this by using different `l3_routers.txt`, 
one for AS1 that includes the CA, and other ones without the CA for the other ASes.

The CA comes preconfigured, there is nothing else do that but updating the `l3_routers.txt` configuration file. The publication server will also be automatically created.

### Activating the Validator

RPKI Validators are needed to fetch Route Origin Authorizations (ROAs) from the publication server and verify their signatures.
As the CA, the validators can run in the hosts of the mini-Internet. This is configurable in the `l3_routers.txt` configuration file, 
buy using the keyword `routinator` for the value in C3 before the colon. 

In the default configuration files, there is one validator in each AS. In the transit ASes, they run in the hosts connected to `LUGA`.
As for the CA, everything comes preconfigured: the validator listens on port 3323 for new connections with the routers.

