# Using Docker Machine as your Host Manager

When you develop services, you need use at least two types of environments: development and production.  You can manually manage those, but you can use [Docker Machine] instead for seamless integration between development and production environments.

* [Introduction to Docker Machine](https://docs.docker.com/machine/)

## Installation
Installation is simple; you can simply copy one of the binaries available [here](https://docs.docker.com/machine/#installation) for your target platform.  Then add the binary file to your PATH.

Check installation:
```bash
~ ❯❯❯ docker-machine -v
docker-machine version 0.2.0 (8b9eaf2)
```