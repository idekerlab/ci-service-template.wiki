# Deploy to Ubuntu Box
Since Docker Engine is a Linux application (or middleware), it is relatively easy if you can use bare-metal Linux box to deploy your services.  In this example, we are going to use only one physical machine to 

To run a Docker host, you need a Linux box.  This means if you want to use a physical server, you need to install any flavor of Linux to run your containers.

In this example, we use Ubuntu to deploy your CI services. 

### Install latest version of Docker
Well-written documentation is available from Docker web site:

* [Installing Docker on Ubuntu](http://docs.docker.com/installation/ubuntulinux/)

We recommend to use latest version of Ubuntu if possible.

### Install Git
Git is required since we assume you are managing your source code in GitHub repository.  Make sure your Ubuntu box has latest version of git:

```bash
git --version
```

If git is not available, install it:

```bash
apt-get update
apt-get install git
```

### Clone your repository

```bash
git clone YOUR_REPO_LOCATION
```