# Installing Docker on your Mac
This is a step-by-step instruction how to install Docker on your Mac.

## Basic Setup
1. [Download Installer](https://github.com/boot2docker/osx-installer/releases)
1. Double-click to install
1. Open terminal
1. Make sure ___boot2docker___ is available on your system:

```bash
~  ᐅ boot2docker -v version
Boot2Docker-cli version: v1.5.0
Git commit: ccd9032
```

## Initialize boot2docker
1. Type: ```boot2docker init```
1. Type: ```boot2docker start```

```bash
~  ᐅ boot2docker start
Waiting for VM and Docker daemon to start...
....................................ooooooooooooooooooooooo
Started.
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

Now you can display the environment variables you need to export with the following command:

```bash
~  ᐅ boot2docker shellinit
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

The following variables are required to run boot2docker:

```bash
export DOCKER_HOST=tcp://192.168.59.103:2376
export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
export DOCKER_TLS_VERIFY=1
```

## Export Variables
1. Export the variables via _eval_ command

```bash
~  ᐅ eval "$(boot2docker shellinit)"
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem
```

OR you can add ___export___ instructions to your RC file (.bashrc/.zshrc etc)

__Sample .zshrc__
```bash
# For boot2docker
export DOCKER_HOST=tcp://192.168.59.103:2376
export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
export DOCKER_TLS_VERIFY=1
```

And then reload it:

```bash
source ~/.zshrc
```

## Run Sample Image
1. Try the sample image (_hello-world_)

```bash
~  ᐅ docker run hello-world
Unable to find image 'hello-world:latest' locally
511136ea3c5a: Pull complete
31cbccb51277: Pull complete
e45a5af57b00: Pull complete
hello-world:latest: The image you are pulling has been verified. Important: image verification is a tech preview feature and should not be relied on to provide security.
Status: Downloaded newer image for hello-world:latest
Hello from Docker.
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (Assuming it was not already locally available.)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

For more examples and ideas, visit:
 http://docs.docker.com/userguide/
```

1. Try more image.  Let's try to run ubuntu image and run bash shell

```bash
~  ᐅ docker run -it ubuntu bash
Unable to find image 'ubuntu:latest' locally
f3c84ac3a053: Pull complete
f3c84ac3a053: Download complete
a1a958a24818: Download complete
9fec74352904: Download complete
d0955f21bf24: Download complete
511136ea3c5a: Download complete
Status: Downloaded newer image for ubuntu:latest
root@36eff74b2887:/#
```

Now you can type any UNIX command to test.

## Check Status of Containers
Now you are running two containers.  To check the status of your machine, type the following commands:

```bash
~  ᐅ docker ps -a
CONTAINER ID        IMAGE                COMMAND             CREATED             STATUS                      PORTS               NAMES
36eff74b2887        ubuntu:14.04         "bash"              10 minutes ago      Exited (0) 10 seconds ago                       goofy_pike
3318231507fc        hello-world:latest   "/hello"            14 minutes ago      Exited (0) 14 minutes ago                       sharp_bell
```

### Remove Containers

```bash
~  ᐅ docker rm 36eff74b2887
36eff74b2887
```

```bash
~  ᐅ docker ps -a
CONTAINER ID        IMAGE                COMMAND             CREATED             STATUS                      PORTS               NAMES
3318231507fc        hello-world:latest   "/hello"            17 minutes ago      Exited (0) 17 minutes ago                       sharp_bell
```