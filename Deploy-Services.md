# Deployment Options
Once your services are ready, you have to deploy it to the production environment to make it accessible from real users.  There are several options to do this.

# Install docker-machine
[Docker Machine](https://docs.docker.com/machine/) is a new utility from Docker to easily create docker hosts to various environments including AWS, GCE, private servers, or even your laptops.  This product is in beta, but still useful to deploy your service outside of your development machine.

### Install Docker Machine
* [Install Docker Machine](https://docs.docker.com/machine/#installation)  

## Bare-Metal Ubuntu Box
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


## Virtual Machines

## Cloud Services
### Amazon EC2

#### Caution: We assume you know basics of AWS.  If you don't know what you are doing, please don't try!
 
#### EC2
You can easily create a new EC2 instance as a Docker host with [Docker Machine]().

Here is how to do it:

1. Make sure you have all required information to create a new container:

* A user with full EC2 access
    * __Access Key__ for the user
    * __Secret Key__ for the user
* Region to create your Docker host
* Zone of your new host
* Name of the instance

2. Execute the _create_ command to create a new host.  By default, micro instance with 16GB of disk space will be created.
  
```
docker-machine create --driver amazonec2 --amazonec2-access-key UPIR_KEY --amazonec2-secret-key YOUR_SECRET_KEY --amazonec2-vpc-id YOUR_VPC_ID --amazonec2-region us-west-2 --amazonec2-zone c INSTANCE_NAME
```

#### EC2 Container Service
(TBD)

### [Google Compute Engine](https://cloud.google.com/compute/?hl=en)

