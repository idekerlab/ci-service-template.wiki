## Introduction
All sample CI services are designed to run in Docker containers.  Installing docker is straightforward, and Docker official website has really good documents.  I strongly recommend read its introduction:

* [Introduction to Docker](https://docs.docker.com/)

If you prefer video instructions, these are excellent resources to learn basics of Docker:

* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) - First few sections are free.  __Highly recommended!__
* [DOCKER TUTORIAL 1 – INSTALLING DOCKER](https://blog.docker.com/2015/03/docker-tutorial-1-installing-docker/) 

## Installing Docker
![](http://cl.ly/aFm4/small_h-trans.png)

----

Docker officially released ___Docker Toolbox___, a collection of useful Docker-related tools in a single package.  We strongly recommend to use it to set up your system.

* [Docker Toolbox](https://www.docker.com/toolbox)

----

There are good documents for each platform at Docker web site:

* Mac OS X
    * [Step-by-Step instruction](Install-Docker-on-your-Mac)
    * [Official Document by Docker](https://docs.docker.com/installation/mac/)
        * If you really need GUI, you can use [this GUI client](https://kitematic.com/)
* [Windows](https://docs.docker.com/installation/windows/)
* [Ubuntu (Linux)](https://docs.docker.com/installation/ubuntulinux/)

Once Docker is installed, make sure you can run the sample container on your machine:

For Windows / Mac Users (Boot2docker)
```
docker run -i -t ubuntu /bin/bash
```

For Linux Users
```
sudo docker run -i -t ubuntu /bin/bash
```
If you can run some shell commands, like _ls_, now you are ready to go!

## FAQ
* ___Q. When I run docker commands, Docker returns cryptic error message:___
```bash
~  ᐅ docker ps -a
FATA[0000] Get http:///var/run/docker.sock/v1.18/containers/json?all=1: dial unix /var/run/docker.sock: no such file or directory. Are you trying to connect to a TLS-enabled daemon without TLS?
```

* __A. You forgot to export environment variables for Docker.__
When you run ```boot2docker up``` command, you should get the following message:
```
~/prog/ci/ci-service-template (master ✔) ᐅ boot2docker up
Waiting for VM and Docker daemon to start...
.........................oooooooooooooo
Started.
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
``` 

This means you need to set some [environment variables](http://en.wikipedia.org/wiki/Environment_variable) to tell docker clinet which machine you will use as Docker host.  Type the following command to show those variables again:

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ boot2docker shellinit
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

You can export these by typing:

```bash
$(boot2docker shellinit)
```

Of course, this is valid only for the current terminal session.  To make this permanent, you need to add export statements to your rc file (.bashrc, .zshrc, etc.  This depends on your system).  If you don't know what .rc files are, now is a great time to learn. 


## Basic Docker Commands
Once you can use your machine as a Docker container host, you need to learn some basic commands, such as start/stop/remove containers, check system status. etc.  There are tons of great documents and books for learning Docker basic commands, and here is a list of those.

### Official Documents
* [First steps with Docker](http://docs.docker.com/articles/basics/)
* [Official Docker Command Reference](https://docs.docker.com/reference/commandline/cli/)

### Books
* [Docker Cookbook](http://shop.oreilly.com/product/0636920036791.do)
* [Using Docker](http://shop.oreilly.com/product/0636920035671.do)
* [Docker in Action](http://www.manning.com/nickoloff/)

## Useful Docker Idioms

##### Check status of all containers
```
docker ps -a
```

##### Stop all containers
```
docker stop $(docker ps -a -q)
```

##### Force to remove ALL running containers
```bash
docker rm -f $(docker ps -a -q)
```
----
[Back to Home](Home)
