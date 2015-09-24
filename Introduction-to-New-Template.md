## Introduction

There is a major change in architecture between last version and current development version.  This is a quick introduction how to use sample services (heat diffusion based sub network finder) using Docker.

## Quick Start
1. Make sure you have all required software packages (Docker, docker-compose, etc.) on your machine.

1. Build and run services:

    ```
git clone git@github.com:idekerlab/ci-service-template.git
cd ci-service-template
git checkout develop
docker-compose build
docker-compose up -d
```
Note: the docker-compose build action can take as much as 20 minutes to complete.

1. Run Jupyter Notebook server to run samples
    ```
cd ../sample-notebooks
jupyter notebook
```

1. Open notebook __Heat_Diffusion_Example__
  - Make sure you have IP address of the Docker host and replace the __IP__ variable


## Full Documentation

1. Background
1. 

## Full REST API Document
(TBD)