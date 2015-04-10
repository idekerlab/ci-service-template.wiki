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

## Step 2: Check Software Packages
To run the service, you need the following software:

* Docker
* Docker-Compose

### Check Docker Installation
### Install Docker-Compose
