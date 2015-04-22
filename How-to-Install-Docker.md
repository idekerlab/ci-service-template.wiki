## Introduction
All sample CI services are designed to run in Docker containers.  Installing docker is straightforward, and Docker official website has really good documents.  I strongly recommend read its introduction:

* [Introduction to Docker](https://docs.docker.com/)

If you prefer video instructions, these are excellent resources to learn basics of Docker:

* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) - First few sections are free.  __Highly recommended!__
* [DOCKER TUTORIAL 1 – INSTALLING DOCKER](https://blog.docker.com/2015/03/docker-tutorial-1-installing-docker/) 

## Installing Docker
![](http://cl.ly/aFm4/small_h-trans.png)

There are good documents for each platform at Docker web site:

* [Mac OS X](https://docs.docker.com/installation/mac/)
    * If you really need GUI, you can use [this GUI client](https://kitematic.com/)
    * [Step-by-Step instruction for Mac users](Install-Docker-on-your-Mac)
* [Windows](https://docs.docker.com/installation/windows/)
* [Ubuntu (Linux)](https://docs.docker.com/installation/ubuntulinux/)

After you install Docker, make sure you can run the sample container on your machine:

For Windows / Mac Users (Boot2docker)
```
docker run -i -t ubuntu /bin/bash
```

For Linux Users
```
sudo docker run -i -t ubuntu /bin/bash
```

If you can run some shell commands, like _ls_, now you are ready to go!

## Basic Docker Commands
Once you can use your machine as a Docker container host, you need to learn some basic commands, such as start/stop/remove containers, check system status. etc.  There are tons of great documents and books for learning Docker basic commands, and here is a list of those.

### Official Documents
* [First steps with Docker](http://docs.docker.com/articles/basics/)
* [Official Docker Command Reference](https://docs.docker.com/reference/commandline/cli/)

### Books
* [Docker Cookbook](http://shop.oreilly.com/product/0636920036791.do)
* [Using Docker](http://shop.oreilly.com/product/0636920035671.do)
* [Docker in Action](http://www.manning.com/nickoloff/)

----
[Back to Home](Home)
