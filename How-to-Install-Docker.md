## Introduction
All sample CI services are designed to run in Docker containers.  This is a list of links to good documentations for Docker.

## Docker Documentation
* [Introduction to Docker](https://docs.docker.com/)

### Install Docker
![](http://cl.ly/aFm4/small_h-trans.png)

There are good documents for each platform at Docker web site:

* [Mac OS X](https://docs.docker.com/installation/mac/)
* [Windows](https://docs.docker.com/installation/windows/)
* [Ubuntu (Linux)](https://docs.docker.com/installation/ubuntulinux/)

#### Video
* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) - First few sections are free.  _Highly recommended_

After you install Docker (and boot2docker if necessary), make sure you can run the sample container on your machine:

For Windows / Mac Users (Boot2docker)
```
docker run -i -t ubuntu /bin/bash
```

For Linux Users
```
sudo docker run -i -t ubuntu /bin/bash
```

If you can run some shell commands, like _ls_, now you are ready to go!

  
----
[Back to Home](https://github.com/idekerlab/ci-reference-impl/wiki)
