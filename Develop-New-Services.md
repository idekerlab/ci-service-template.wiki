## Introduction
This document is an introduction for CI service developers using this template.

## Overview (TBD)

![](http://cl.ly/image/1y051S0k0428/ci_overview.png)

([Full size image](http://cl.ly/image/1y051S0k0428/ci_overview.png))

## Setup

### Requirements

* GitHub account
* Editor or IDE
* Terminal

__You can install all of the following software from this all-in-one installer:__

* [Docker Toolbox](https://www.docker.com/toolbox) 

1. Docker Engine
1. Docker Compose
1. Docker Machine

### Optional Software
These are optional, but we strongly recommend to use these tools for service development:

* Python 2.7/3.4+
* [Jupyter Notebook](https://jupyter.org/)


## Try Sample Services
1. __Fork this repository__
  Since this is a template, you need to fork and edit this code in your own repository.

1. __Clone your forked repository into your local disk__
1. Go into the directory
1. Run ```docker-compose build```
1. Run ```docker-compose up```
1. Open new terminal
1. Go into the example notebook directory
1. Run Jupyter Notebook server: ```jupyter notebook```
1. Try ___Heat_Diffusion_Example.ipynb___

If the sample notebook runs fine, now you are ready to write your own services.

## Writing new service

### Directory Structure
```bash
~/p/c/ci-service-template git:master ❯❯❯ tree -L 2
.
├── LICENSE
├── README.md
├── __init__.py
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
│   ├── Humannet_util.ipynb
│   ├── sender.ipynb
│   ├── server.ipynb
│   └── task_caller.ipynb
└── workers
    ├── R
    ├── __init__.py
    ├── python
    ├── python2
    └── pyworker
```

### Workers
___Workers___ directory is a collection of sample services.  You can add your new services here. 

#### Python
* Extend base worker class


 

