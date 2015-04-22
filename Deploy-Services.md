# Deployment Options
Once your services are ready, you have to deploy it to the production environment to make it accessible from real users.  There are several options to do this.

# Install docker-machine
[Docker Machine](https://docs.docker.com/machine/) is a new utility from Docker to easily create docker hosts to various environments including AWS, GCE, private servers, or even your laptops.  This product is in beta, but still useful to deploy your service outside of your development machine.

### Install Docker Machine
* [Install Docker Machine](https://docs.docker.com/machine/#installation)  

# Platforms
## Physical Linux Box 
* [Bare-Metal Ubuntu Box]()

## Cloud Services

### Amazon Web Service (AWS)
#### Caution: We assume you know basics of AWS.  If you don't know what you are doing, please don't try!
* [Deploy to EC2 with Docker Machine]()
* [Deploy to ECS (TBD)]() 


 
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

```
~/prog/ci/ci-service-template (master ✔) ᐅ dm ls
NAME       ACTIVE   DRIVER       STATE     URL                         SWARM
dev                 virtualbox   Running   tcp://192.168.99.100:2376
notebook   *        amazonec2    Running   tcp://54.148.xxx.xxx:2376
```
#### EC2 Container Service
(TBD)

### [Google Compute Engine](https://cloud.google.com/compute/?hl=en)

