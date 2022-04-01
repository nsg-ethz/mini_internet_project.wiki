## Prerequisite

To build the mini-Internet, you need to install the following software on the server which hosts the mini-Internet.

#### Install the Docker Engine

To run all the different components in the mini-Internet (hosts, switches, routers, ...) we use Docker containers.

Follow this [installation guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/) to install docker.
In the directory `docker_images` you can find all the Dockerfile and docker-start files used to build the containers.
In case you want to add some functionalities into some of the docker containers, you can
update these files and build you own docker images:

```
docker build --tag=your_tag your_dir/
```

Then, you have to manually update the scripts in the `setup` directory and run
your custom docker images instead of the ones we provide by default.


#### Install Open vSwitch

We use the Open vSwitch framework in two ways: (i) to build the L2 component of the mini-Internet and (ii) to connect Docker containers together.

```
sudo apt-get install openvswitch-switch
```

For further information, see the [installation guide](http://docs.openvswitch.org/en/latest/intro/install/).

#### Install OpenVPN

Finally, we also need Open VPN which allows the students to connect their own devices to the mini-Internet.

```
sudo apt-get install openvpn
```

#### Install OpenSSL

You must have OpenSSL installed with `SECLEVEL`<=2 (that should be the case by default).