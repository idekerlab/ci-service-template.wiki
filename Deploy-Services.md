# Deployment Options
Once your services are ready, you have to deploy it to the production environment to make it accessible from real users.  There are several options to do this.

## Bare-Metal Linux Box

## Virtual Machines

## Cloud Services
### Amazon EC2

#### EC2
```
docker-machine create --driver amazonec2 --amazonec2-access-key UPIR_KEY --amazonec2-secret-key YOUR_SECRET_KEY --amazonec2-vpc-id YOUR_VPC_ID --amazonec2-region us-west-2 --amazonec2-zone c INSTANCE_NAME
```

#### EC2 Container Service
(TBD)

### [Google Compute Engine](https://cloud.google.com/compute/?hl=en)

