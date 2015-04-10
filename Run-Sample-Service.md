# Deploy Sample Service
Template code in this repository is designed to run in Docker containers.  This means you can run the service virtually anywhere: your laptop, private servers, or AWS.

## Step 1: Fork and Clone Repository
Since this is just a template, please fork this repository first to your own GitHub account.  Once you clone repository, the directory looks like the following:

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ tree
.
├── LICENSE
├── README.md
├── ci-service
│   ├── Dockerfile
│   ├── api_v1
│   │   ├── __init__.py
│   │   ├── graph_analysis.py
│   │   ├── job.py
│   │   ├── jobs.py
│   │   └── version.py
│   ├── common
│   │   └── __init__.py
│   ├── run.sh
│   └── service.py
├── docker-compose.yml
└── sample-notebooks
    └── task_caller.ipynb

4 directories, 13 files
```

### ci-service
This is the directory including actual RESTful service code.  To deploy your own service, you need to add your code here.

### sample-notebook
This directory contains sample service consumer code as IPython Notebooks.

### docker-compose.yml
Setting file to run actual services.

## Step 2: Check Software Packages
To run the service, you need the following software:

* Docker
* Docker-Compose

### Check Docker Installation
#### For Windows/Mac users only
Since Docker requires Linux OS, Docker distribution installs boot2docker virtual machine for Mac/Windows.  To start the VM, type the following command:

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ boot2docker init
~/prog/ci/ci-service-template (master ✔) ᐅ boot2docker up
Waiting for VM and Docker daemon to start...
.....................ooooooooooooooooo
Started.
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.104:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

#### Test Docker Instance
Now you need to test Docker is actually running or not.  If you are Linux user, add _sudo_ before the commands.

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

OK, now you are ready to use Docker.

### Install Docker-Compose
[Docker Compose](https://docs.docker.com/compose/) (formerly called _fig_) is a tool to setup an application running on multiple containers.  For example, this sample service uses [Redis]() database to manage task queue.  To run the service, you need to run both Redis and your own service server (RESTful API Server implemented with Flask).  With Docker Compose, you can define a multi-container application in a single file.

Please follow [this](https://docs.docker.com/compose/install/) instruction to install Compose to your machine.  Then check the installation:

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ docker-compose --version
docker-compose 1.1.0
```

## Step 3: Run the Service
Once your machine is ready, running the actual service is easy.  Simply type the following command:

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ docker-compose up
Creating ciservicetemplate_redis_1...
Pulling image redis:latest...
511136ea3c5a: Pull complete
4f903438061c: Pull complete
1265e16d0c28: Pull complete
33b9d52d008c: Pull complete

...


```

