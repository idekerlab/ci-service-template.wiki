# Deployment Options
Once your services are ready, you have to deploy it to the production environment to make it accessible from real users.  There are several options to do this.

# Install docker-machine
[Docker Machine](https://docs.docker.com/machine/) is a new utility from Docker to easily create docker hosts to various environments including AWS, GCE, private servers, or even your laptops.  This product is in beta, but still useful to deploy your service outside of your development machine.

### Install Docker Machine
* [Install Docker Machine](https://docs.docker.com/machine/#installation)  

## Bare-Metal Ubuntu Box
To run Docker, you need a Linux box.  In this example, we will use Ubuntu machine to deploy your CI services. 




## Virtual Machines

## Cloud Services
### Amazon EC2
#### Caution: We assume you know basics of AWS.  If you don't know what you are doing, please don't try!
 
#### EC2
```
docker-machine create --driver amazonec2 --amazonec2-access-key UPIR_KEY --amazonec2-secret-key YOUR_SECRET_KEY --amazonec2-vpc-id YOUR_VPC_ID --amazonec2-region us-west-2 --amazonec2-zone c INSTANCE_NAME
```

#### EC2 Container Service
(TBD)

### [Google Compute Engine](https://cloud.google.com/compute/?hl=en)

