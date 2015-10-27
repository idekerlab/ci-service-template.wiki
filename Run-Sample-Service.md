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

### ci-service
This is the directory including actual RESTful service code.  To deploy your own service, you need to add your code here.

### sample-notebook
This directory contains sample service consumer code as IPython Notebooks.

### docker-compose.yml
Setting file to run actual services.

### tests
Unit tests.

### docs
(TBD) Document directory for Sphinx.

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

Make sure to add ___export___ statements to your .rc file.  If not, add add three export statements to your rc file.  Or, you can run the following command to export them temporarily.

```bash
$(boot2docker shellinit)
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
~  ᐅ docker-compose --version
docker-compose 1.2.0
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

Successfully built a66d20d3f3a2
Attaching to ciservicetemplate_redis_1, ciservicetemplate_service_1
redis_1   | 1:C 10 Apr 21:27:37.018 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
redis_1   |                 _._
redis_1   |            _.-``__ ''-._
redis_1   |       _.-``    `.  `_.  ''-._           Redis 3.0.0 (00000000/0) 64 bit
redis_1   |   .-`` .-```.  ```\/    _.,_ ''-._
redis_1   |  (    '      ,       .-`  | `,    )     Running in standalone mode
redis_1   |  |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
redis_1   |  |    `-._   `._    /     _.-'    |     PID: 1
redis_1   |   `-._    `-._  `-./  _.-'    _.-'
redis_1   |  |`-._`-._    `-.__.-'    _.-'_.-'|
redis_1   |  |    `-._`-._        _.-'_.-'    |           http://redis.io
redis_1   |   `-._    `-._`-.__.-'_.-'    _.-'
redis_1   |  |`-._`-._    `-.__.-'    _.-'_.-'|
redis_1   |  |    `-._`-._        _.-'_.-'    |
redis_1   |   `-._    `-._`-.__.-'_.-'    _.-'
redis_1   |       `-._    `-.__.-'    _.-'
redis_1   |           `-._        _.-'
redis_1   |               `-.__.-'
redis_1   |
redis_1   | 1:M 10 Apr 21:27:37.019 # Server started, Redis version 3.0.0
redis_1   | 1:M 10 Apr 21:27:37.019 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
redis_1   | 1:M 10 Apr 21:27:37.019 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
redis_1   | 1:M 10 Apr 21:27:37.019 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
redis_1   | 1:M 10 Apr 21:27:37.019 * The server is now ready to accept connections on port 6379
service_1 | 21:34:18 RQ worker started, version 0.5.1
service_1 | 21:34:18 RQ worker started, version 0.5.1
service_1 | 21:34:18 RQ worker started, version 0.5.1
service_1 | 21:34:18 RQ worker started, version 0.5.1
service_1 | 21:34:18
service_1 | 21:34:18
service_1 | 21:34:18
service_1 | 21:34:18 *** Listening on default...
service_1 | 21:34:18 *** Listening on default...
service_1 | 21:34:18 *** Listening on default...
service_1 | 21:34:18
service_1 | 21:34:18 *** Listening on default...
service_1 |  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
service_1 |  * Restarting with stat
```

Note that this commands downloads tons of files over the network and takes long time.  __Make sure you have stable internet connection when you run this command__.

Furthermore, please be aware that the first time this is run there might be an error message ("Hijack is incompatible with use of CloseNotifier" or something similar), but this is not expected to affect the service's functionality. The second time it is run, this error message should not re-appear.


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