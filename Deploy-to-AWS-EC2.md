# Deploy to EC2
In this section, you will learn how to deploy your services to Amazon EC2 using docker machine.

Note: this document is for simple service only.  Complex, large scale services require more advanced knowledge for the AWS.  For such use cases, I'll write new instruction using ECS.

## Requirements
* Basic knowledge of AWS
  * Create AWS account
  * Create users and groups
* Docker Machine

## Install AWS CLI
AWS is fully programmable and can be controlled from command line.  Please install AWS CLI tool first:

* [AWS CLI](http://aws.amazon.com/cli/?nc2=h_ls)

Once it's ready, make sure it is properly installed:

```bash
~/prog/ci/ci-service-template (develop ✘)✹ ᐅ aws --version
aws-cli/1.7.11 Python/2.7.9 Darwin/14.3.0
```

Now configure with your user credentials:

```
aws configure
```

Now you are ready to use AWS EC2 as your production server.

## Create new host with Docker Machine
You can easily create a new EC2 instance as a Docker host with Docker Machine.

### Create new machine
Make sure you have all required information to create a new container:

* A user with full EC2 access
    * __Access Key__ for the user
    * __Secret Key__ for the user
* Region to create your Docker host
* Zone of your new host
* Name of the instance
* __Security group setting with HTTP/S access from outside__

#### Use AWS CLI to get required parameters
AWS CLI is handy to check required parameters to create new docker hosts with Machine.

##### Access Keys
Your keys are stored in ```~/.aws/credentials```.  Make sure they are not publicly available!

##### Available Regions
```bash
~/prog/ci/ci-service-template (develop ✘)✹ ᐅ aws ec2 describe-regions
REGIONS	ec2.eu-central-1.amazonaws.com	eu-central-1
REGIONS	ec2.sa-east-1.amazonaws.com	sa-east-1
REGIONS	ec2.ap-northeast-1.amazonaws.com	ap-northeast-1
REGIONS	ec2.eu-west-1.amazonaws.com	eu-west-1
REGIONS	ec2.us-east-1.amazonaws.com	us-east-1
REGIONS	ec2.us-west-1.amazonaws.com	us-west-1
REGIONS	ec2.us-west-2.amazonaws.com	us-west-2
REGIONS	ec2.ap-southeast-2.amazonaws.com	ap-southeast-2
REGIONS	ec2.ap-southeast-1.amazonaws.com	ap-southeast-1
```

##### Virtual Private Clouds (VPC)
```bash
~/prog/ci/ci-service-template (develop ✘)✹ ᐅ aws ec2 describe-vpcs
VPCS	172.31.0.0/16	dopt-160d0474	default	True	available	vpc-zzzzzzzz
VPCS	10.0.0.0/16	dopt-160d0474	default	False	available	vpc-xxxxxxxx
TAGS	Name	CI-VPC
```

#### Run
Execute the following ___create___ command to create a new host.  By default, micro instance with 16GB of disk space will be created.
  
```
docker-machine create --driver amazonec2 --amazonec2-access-key UPIR_KEY --amazonec2-secret-key YOUR_SECRET_KEY --amazonec2-vpc-id YOUR_VPC_ID -_amazonec2-security-group GROUP_ID --amazonec2-region us-west-2 --amazonec2-zone c MACHINE_NAME
```

Full options for AWS Driver is available [here](http://docs.docker.com/machine/#amazon-web-services).  Now you need to tell Docker client where the new machine is.  Execute the following command to export new environment variables:

```bash
eval "$(docker-machine env YOUR_AWS_MACHINE_NAME)"
```

where __YOUR_AWS_MACHINE_NAME__ is your machine name you specified in create command.

#### Check Status of AWS Host

```
~/prog/ci/ci-service-template (master ✔) ᐅ dm ls
NAME       ACTIVE   DRIVER       STATE     URL                         SWARM
dev                 virtualbox   Running   tcp://192.168.99.100:2376
notebook   *        amazonec2    Running   tcp://54.148.xxx.xxx:2376
```

## Run CI Services in the new host
There is no difference between local and remote.  To run services, simply type:

```
docker-compose up -d
```

And then open the address with your browser (http://54.148.xxx.xxx/v1) to make sure remote service is actually up and running.  If you forget your machine's IP address, type the following command:

```
docker-machine ip
```

## Dispose the host on EC2 instance

Check the list of EC2 instances:
```
aws ec2 describe-instances
```

Delete host:
```
dm stop MACHINE_NAME
dm rm MACHINE_NAME
```

Make sure the instance is actually removed.