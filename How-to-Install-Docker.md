## Introduction
All sample CI services are designed to run in Docker containers.  Installing docker is straightforward, and Docker official website has really good documents.  I strongly recommend read its introduction:

* [Introduction to Docker](https://docs.docker.com/)

If you prefer video instructions, these are excellent resources to learn basics of Docker:

* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) - First few sections are free.  __Highly recommended!__
* [DOCKER TUTORIAL 1 – INSTALLING DOCKER](https://blog.docker.com/2015/03/docker-tutorial-1-installing-docker/) 

## Installing Docker
![](http://cl.ly/aFm4/small_h-trans.png)

### Docker Toolbox
Docker officially released ___Docker Toolbox___, a collection of useful Docker-related tools in a single package.  We strongly recommend to use it to set up your system.

* [Docker Toolbox](https://www.docker.com/toolbox)

There is a step-by-step instruction for each platform at Docker web site:

* [Mac OS X](https://docs.docker.com/installation/mac/)
* [Windows](https://docs.docker.com/installation/windows/)
* [Ubuntu (Linux)](https://docs.docker.com/installation/ubuntulinux/)

Once Docker is installed, make sure you can run the sample container on your machine:

For Windows/Mac Users
```
docker run -i -t ubuntu /bin/bash
```

For Linux Users
```
sudo docker run -i -t ubuntu /bin/bash
```
If you can run some shell commands, like _ls_, now you are ready to go!

## Troubleshooting
As of September 2015, Docker is still a bleeding edge technology, and is evolving pretty quickly.  We recommend to visit Docker Toolbox page frequently and update your system if necessary.

* [Docker Toolbox](https://www.docker.com/toolbox)

### For VirtualBox Users

#### Out of Memory Problem
If you run memory-hungry applications, the Docker host needs more memory to run your application.  If you are using VirtualBox, you can edit it from VirtualBox's GUI.  Before editing machine setting, don't forget to stop the existing VM first. 

```
docker-machine stop default
```

#### Disk Space
If you need to use a lot of disk space in the containers, you may need to increase the default disk space for the VM by passing parameters:

Set disk space to 40GB:

```
docker-machine create -d virtualbox --virtualbox-disk-size 40000 default
```

You can provide machine settings as parameters for __docker-machine create__ command.  Please read official document:

* https://docs.docker.com/machine/drivers/virtualbox/

### Starting from Scratch...
In some cases you may get unclear error messages from Docker and some of them may not be reproducible.  In that case, you can start from clean slate by running these commands:

#### 1. Delete all running containers
This commands remove all containers from current host:

```
docker rm -f $(docker ps -a -q)
```

#### 2. Delete all local images
If you want to remove all cached Docker images, and download/build everything from scratch, you can remove all local images:

```
docker rmi -f $(d images -a -q)
```

#### 3. Delete The Docker Host
If you need to use new VM, you can remove current one with this command:

```
docker-machine rm default
```

Then you can create new VM with ___create___ command.

In general, once you finish #2 and #3, you can start from a clean environment.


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