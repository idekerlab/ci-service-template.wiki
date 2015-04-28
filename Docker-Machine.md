## Using Docker Machine to Switch between Environments
When you develop your own services, you need use at least two types of environments: development and production.  You can manually manage those, but you can use [Docker Machine] instead for seamless integration of development and production environments.

* [Introduction to Docker Machine](https://docs.docker.com/machine/)

## Installation
Installation is straightforward; you can simply copy one of the binaries available [here](https://docs.docker.com/machine/#installation) for your target platform.  Then add the binary file to your PATH.

### Check Installation

```bash
~ ❯❯❯ docker-machine -v
docker-machine version 0.2.0 (8b9eaf2)
```

## Create Docker Hosts with Machine
__Note: My machine has the following alias in rc file.  I recommend to do it for save typing...__

```bash
alias dm='docker-machine'
```

### Create local host with VirtualBox
For development, you can use a VM running on your local machine.  Essentially, this is same as creating VM with boot2docker.
 
```bash
~ ❯❯❯ dm create --driver virtualbox dev
INFO[0000] Creating SSH key...
INFO[0000] Creating VirtualBox VM...
INFO[0005] Starting VirtualBox VM...
INFO[0006] Waiting for VM to start...
INFO[0048] "dev" has been created and is now the active machine.
INFO[0048] To point your Docker client at it, run this in your shell: eval "$(docker-machine env dev)"
```

And check its status:
```
~ ❯❯❯ dm ls
NAME   ACTIVE   DRIVER       STATE     URL                         SWARM
dev    *        virtualbox   Running   tcp://192.168.99.100:2376
```

### Export Environment Variables
Now you need to point to the correct host to use docker client:

```bash
eval "$(docker-machine env dev)"
```

Test docker command to make sure it is working:
```
docker ps -a
```

## Run the Services with Development Environment
Now you can run your containers just as if you are using boot2docker.  Simply type

```
docker-compose up
```

to start your services.

## Create EC2 instance from Machine
(TBD)
