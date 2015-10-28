# Running Sample Services
Template code in this repository is designed to run in Docker containers.  This means you can run the services virtually anywhere: your laptop, private servers, or commercial cloud services such as AWS.

In this section, you will learn how to run sample services in the example code.

## Step 0: Install Software
You need git to clone this repository.  Please install Git client of your choice.

## Step 1: Fork and Clone Repository
Since this template is hosted in our public repository, please fork this it first to your own GitHub account.  Once you clone the repository (for example with `git clone https://github.com/myname/ci-service-template`), make sure you are on __master__ branch.  Its directory structure looks like the following:

```bash
❯❯❯ tree -L 2
.
├── LICENSE
├── README.md
├── aws-create.sh
├── ciservice
│   ├── Dockerfile
│   ├── __init__.py
│   ├── __init__.pyc
│   ├── apiv1
│   ├── run.sh
│   ├── service.py
│   └── tests
├── collector
│   ├── Dockerfile
│   ├── jobs
│   ├── run.sh
│   └── zmqrouter
├── conda_environment.yml
├── docker-compose.yml
├── docs
│   ├── Makefile
│   ├── _build
│   ├── _static
│   ├── _templates
│   ├── conf.py
│   ├── index.rst
│   ├── make.bat
│   └── quickstart.rst
├── file-server
│   ├── Dockerfile
│   ├── data
│   ├── package.json
│   ├── run.sh
│   └── server.js
├── sample-notebooks
│   ├── Heat_Diffusion_Example.ipynb
│   ├── Hello_worker_sample.ipynb
│   ├── Humannet_util.ipynb
│   ├── Simple_worker.ipynb
│   ├── java_worker_1.ipynb
│   ├── sender.ipynb
│   ├── server.ipynb
│   └── task_caller.ipynb
└── workers
    ├── java-worker
    ├── python-worker
    └── r-worker

17 directories, 29 files
```

### What's Inside?
#### ciservice
This is the directory for actual RESTful service code.  In general, you don't have to modify code in this directory.

#### sample-notebook
This directory contains sample service consumer code as IPython/Jupyter Notebooks.

#### docker-compose.yml
Backend service setting file to run actual services.

#### docs
(TBD)

#### workers
__This is the directory you need to work on to deploy new services.__

## Step 2: Check Software Packages
To run the backend services, you need the following software:

* Docker
* Docker Machine
* Docker-Compose

All of these can be installed by using [Docker Toolbox](https://www.docker.com/docker-toolbox).

### Check Docker Installation
```bash
❯❯❯ docker -v
Docker version 1.8.3, build f4bf5c7

❯❯❯ docker-compose -v
docker-compose version: 1.4.2

❯❯❯ docker-machine -v
docker-machine version 0.4.1 (e2c88d6)
```

#### Run a machine for Docker
If you use Linux as your workstation, you can skip this section.  To run Docker, you need to prepare at least one Linux machine for running Docker.  You can do it by using Docker.

##### Local VM
Please follow this instruction to run a new VM:

* [Get started with Docker Machine and a local VM](https://docs.docker.com/machine/get-started/)

##### Amazon Web Service
If you are familier with AWS, you can use AWS as deployment target.  The file __aws-create.sh__ is my personal shell script to create a new AWS instance for Docker.  You can modify it for your AWS account. 

* [Docker Machine driver for AWS](https://docs.docker.com/machine/drivers/aws/)

#### Test Docker Instance
Now you need to test Docker is actually running or not.  If you are Linux user, add _sudo_ before the commands.

```bash
~/prog/ci/ci-service-template (master ✔) ᐅ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

OK, now you are ready to use Docker.

## Step 3: Run the Services
Once your machine is ready, running the actual service is easy.  You can simply type the following commands:

__Build the containers__

```bash
❯❯❯ docker-compose build
redis uses an image, skipping
Building kernelserver...
Step 0 : FROM node:latest
 ---> 2251df231555
Step 1 : MAINTAINER Keiichiro Ono <kono@ucsd.edu>
 ---> Using cache
 ---> 2f576a2d516a
.
.
.
Step 8 : ENTRYPOINT /workers/run.sh
 ---> Using cache
 ---> 970992a4ed72
Successfully built 970992a4ed72
```

__Run the services__

```bash
❯❯❯ docker-compose up
Starting ciservicetemplate_redis_1...
Starting ciservicetemplate_kernelserver_1...
Starting ciservicetemplate_dataserver_1...
Starting ciservicetemplate_resultserver_1...
Starting ciservicetemplate_collector_1...
Starting ciservicetemplate_service_1...
Starting ciservicetemplate_heatdiff_1...
Starting ciservicetemplate_java_1...
Starting ciservicetemplate_hello_1...
Attaching to ciservicetemplate_redis_1, ciservicetemplate_kernelserver_1, ciservicetemplate_dataserver_1, ciservicetemplate_resultserver_1, ciservicetemplate_collector_1, ciservicetemplate_service_1, ciservicetemplate_heatdiff_1, ciservicetemplate_java_1, ciservicetemplate_hello_1
redis_1        | 1:C 27 Oct 23:23:23.401 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
redis_1        |                 _._
redis_1        |            _.-``__ ''-._
redis_1        |       _.-``    `.  `_.  ''-._           Redis 3.0.5 (00000000/0) 64 bit
redis_1        |   .-`` .-```.  ```\/    _.,_ ''-._
redis_1        |  (    '      ,       .-`  | `,    )     Running in standalone mode
redis_1        |  |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
redis_1        |  |    `-._   `._    /     _.-'    |     PID: 1
redis_1        |   `-._    `-._  `-./  _.-'    _.-'
redis_1        |  |`-._`-._    `-.__.-'    _.-'_.-'|
redis_1        |  |    `-._`-._        _.-'_.-'    |           http://redis.io
redis_1        |   `-._    `-._`-.__.-'_.-'    _.-'
redis_1        |  |`-._`-._    `-.__.-'    _.-'_.-'|
redis_1        |  |    `-._`-._        _.-'_.-'    |
redis_1        |   `-._    `-._`-.__.-'_.-'    _.-'
redis_1        |       `-._    `-.__.-'    _.-'
redis_1        |           `-._        _.-'
redis_1        |               `-.__.-'
redis_1        |
.
.
.
```

Note that this commands downloads tons of files over the network and takes long time when you run it for the first time.  __Make sure you have stable internet connection when you run this command__.

## Step 4: Using the services
The template contains several sample services written in Python and Java (more language support coming soon).

### Sample Workflow in Jupyter Notebook
Sample workflow code is stored in __sample-notebooks__ directory.  Change your working directory and run jupyter (ipython) notebook.

Open ___Hello_worker_sample___ notebook to test-drive sample services.

## Step 5: Writing your own services

## Step 6: Writing new language support


----
## The following section is obsolete and need to be updated

### What's happening under the hood?
```docker-compose up``` command builds and runs containers by executing instructions in __docker-compose.yml__ file.

```yml
redis:
  image: redis
  ports:
    - "6379:6379"

service:
  build: ci-service
  links:
    - redis
  ports:
    - "80:5000"
```

In this example, it simply runs two containers: one for [Redis](http://redis.io/), and one for CI service using Flask. Redis container is used for running task queue, and _ci-service_ container is the one running actual CI service.

#### CI-service Container
The service container is defined under __ci-service__ directory:

```bash
~/p/c/c/ci-service git:develop ❯❯❯ tree                                                                               ⬆
.
├── Dockerfile
├── __init__.py
├── api_v1
│   ├── __init__.py
│   ├── job.py
│   ├── jobs.py
│   ├── resource_base.py
│   ├── resource_example_on_memory.py
│   ├── resource_hello.py
│   ├── resource_return_as_file.py
│   ├── resource_version.py
│   ├── result.py
│   ├── services
│   │   ├── __init__.py
│   │   ├── graph_analysis_algorithms.py
│   │   ├── graph_factory.py
│   │   └── hello.py
│   └── utils
│       ├── __init__.py
│       ├── file_util.py
│       └── job_util.py
├── run.sh
└── service.py

3 directories, 20 files
```

And container is defined in __Dockerfile__:

```dockerfile
FROM continuumio/miniconda

RUN apt-get update && apt-get install -y \
		g++ build-essential graphviz libgraphviz-dev pkg-config libxml2-dev
RUN conda update conda
RUN conda install scipy numpy networkx
RUN pip install Flask flask-restful py2cytoscape pygraphviz python-igraph redis rq

RUN mkdir /api
WORKDIR /api
ADD . /api

EXPOSE 5000

ENTRYPOINT ["/api/run.sh"]
```

The important command is the last one: 
```dockerfile
ENTRYPOINT ["/api/run.sh"]
```

[ENTRYPOINT](https://docs.docker.com/reference/builder/#entrypoint) command executes the actual run script to start your services.

Other important line is:

```dockerfile
ADD . /api
```

This command copies all of the source code in the directory to the container.  This is why you can run your own application in the Docker container.

If you are interested in creating your own Dockerfile, you can read [Docker official reference](https://docs.docker.com/reference/builder/) for more details.

__run.sh__
```bash
#!/bin/bash

# Run worker threads: In this example, running 4 workers.
num_workers=4

for ((i=1; i<=$num_workers; i++)) {
	rqworker --url redis://redis:6379/ &
}

# Create temp result file directory
mkdir api_v1/utils/results

# Run REST API server
python service.py
```

This shell script creates four [workers](http://python-rq.org/docs/workers/) for the task queue.  __If you want to add more workers, you can call them in this script.__

## Step 4: Test the Service
* From Web Browser
    * Simply open this URL: http://192.168.59.103/v1
    * IP address may be different. You can check boot2docker's IP address by: ```boot2docker ip```

* From command-line

```bash
~  ᐅ curl -v http://192.168.59.103/v1
* Hostname was NOT found in DNS cache
*   Trying 192.168.59.103...
* Connected to 192.168.59.103 (192.168.59.103) port 80 (#0)
> GET /v1 HTTP/1.1
> User-Agent: curl/7.37.1
> Host: 192.168.59.103
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Content-Type: application/json
< Content-Length: 80
< Server: Werkzeug/0.10.1 Python/2.7.9
< Date: Fri, 10 Apr 2015 21:51:30 GMT
<
{
    "serviceName": "Cytoscape CI template service",
    "version": "0.1.0"
}
* Closing connection 0
```

Once you can get the following JSON data, the sample service is actually working!

```json
{
    "serviceName": "Cytoscape CI template service", 
    "version": "0.1.0"
}
```

## Step 5: Use API
This is a RESTful API and you can access it from virtually any clients.  For your convenience, you can try some of the functions from IPython Notebook.  It is in ___sample-notebooks___ directory.

* [Sample Notebook (Rendered on nbviewer)](http://nbviewer.ipython.org/github/idekerlab/ci-service-template/blob/master/sample-notebooks/task_caller.ipynb)
* [nbviewer: A simple way to share Jupyter Notebooks](http://nbviewer.ipython.org/)

----
[Back to Home](Home)