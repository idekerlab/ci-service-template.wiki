5/15/2015: Under construction.  Updating for 0.2.0...

# Implementing RESTful Services

## Reading Sample Service Code
First, let's read some sample code segment of the service.  All service code is in ___ci-service___ directory:

```bash
~/p/c/c/ciservice git:develop ❯❯❯ tree
.
├── Dockerfile
├── __init__.py
├── apiv1
│   ├── __init__.py
│   ├── queue
│   │   ├── __init__.py
│   │   ├── job.py
│   │   ├── jobs.py
│   │   └── result.py
│   ├── resource_base.py
│   ├── resource_example_on_memory.py
│   ├── resource_hello.py
│   ├── resource_return_as_file.py
│   ├── resource_version.py
│   ├── services
│   │   ├── __init__.py
│   │   ├── graph_analysis_algorithms.py
│   │   ├── graph_factory.py
│   │   └── hello.py
│   └── utils
│       ├── __init__.py
│       ├── file_util.py
│       ├── job_util.py
│       └── results
├── run.sh
├── service.py
└── tests
    ├── __init__.py
    ├── __pycache__
    ├── test_graph_analysis_algorithms.py
    ├── test_graph_factory.py
    ├── test_hello.py
    └── test_resource_base.py

7 directories, 26 files
```

This directory structure is a typical example of Flask-based RESTful API application.  In this template, there are several sample services, and let's start with the simplest one:

__resource_hello.py__
```python
# -*- coding: utf-8 -*-
from resource_base import MemoryResultResource
from services.hello import HelloService


class HelloResource(MemoryResultResource):
    """
    Task example: Return posted data after 10 seconds.
    """

    def parse_args(self):
        self.parser.add_argument('name', type=str, required=True, help='Your name')

    def run_service(self, data):
        return HelloService.say_hello(data)
```

[Resource](https://flask-restful.readthedocs.org/en/0.3.2/api.html#flask.ext.restful.Resource) is the base class in Flask-Restful library.  To implement your own RESTful API with it, you need to write your own Resources.  Instead of implement everything from scratch, you can use base Resource classes in this template.  There are two types of template Resource: ___MemoryResultResource___ and ___FileResultResource___.  In this _hello_ example, it uses ___MemoryResultResource___ which keep result in memory.  To add your own service, you need to call it from __run_service__ method.  In this toy example, actual task is implemented in ___services/hello.py___:

__hello.py__
```python
import logging
import time


class HelloService():

    @staticmethod
    def say_hello(data):
        """
        Example service to return greet massage using
        'name' text in the data object

        :param data: data object contains name
        :return: greet message as dict
        """
        logging.debug('Hello service start...')

        # Sleep for 10 seconds to emulate long-running task
        time.sleep(10)

        greet = {
            'message': 'Hello ' + data['name'] + '!'
        }
        return greet
```

This is a simple Python function to perform some data processing for given input (well, this _hello_ example do nothing but wait 10 seconds, but you can add any function calls in it) and returns the result as dictionary.  In general,　__implementing new service means simply add your own Python Class to do some data processing, and call it from run_service method__.

# Build Your Own Services

## Step 1: Develop your service module
The definition of a __service__ in this text is a simple function processing some input _x_ and returns result _y_:

```
f(x) = y
```

The simplest service module is something like this: 

__add_one.py__
```python
def add_one(data):
    # Extract value from data dictionary
    x = data['x']
    return x + 1 
```

That's it.  This is a minimalistic example (simply add one to the number _X_) but you can do whatever you want to the the given parameters.  As long as the return value is JSON serializable, you can return any data.

## Step 2: Make it RESTful API


Once new service module is ready, you need to add the actual service URL in _service.py_:

__service.py__
```python
api.add_resource(HelloService, '/v1/hello')
```

Now you can call your service:

```python
import requests
import json

BASE = 'http://192.168.59.103/v1/'
HEADERS = {'Content-Type': 'application/json'}

url_hello = BASE + 'hello'
res = requests.post(url_hello, data=None, headers=HEADERS)
print(json.dumps(res.json(), indent=4))
```

__JSON example:__
```json
{
    "status": "queued", 
    "job_id": "65f8eea1-1932-49c0-8510-bcb328f253d7"
}
```

and you can check job queue status with the following code:

```python
url_jobs =  BASE + 'jobs'
print(url_jobs)

res = requests.get(url_jobs)
print(json.dumps(res.json(), indent=4))
```

__Return value:__
```json
[
    {
        "status": "finished", 
        "job_id": "dafda728-dfbe-43bb-b385-3f324a7151e5"
    }, 
    {
        "status": "finished", 
        "job_id": "c042d2fe-6821-4e4f-931b-4c36e021713a"
    }, 
    {
        "status": "finished", 
        "job_id": "756c858b-c0ea-4c1f-9582-35061315aac7"
    }, 
    {
        "status": "started", 
        "job_id": "2f59c3fd-99fd-4fa6-ad63-bb1669a04024"
    }, 
    {
        "status": "started", 
        "job_id": "d732b132-7d38-46f8-82cf-be85adbbdc6d"
    }, 
    {
        "status": "started", 
        "job_id": "65f8eea1-1932-49c0-8510-bcb328f253d7"
    }
]
```

#### Get the result from the queue
```
http://192.168.59.103/v1/jobs/dafda728-dfbe-43bb-b385-3f324a7151e5
```

__Result:__
```
"Hello John!"
```

## Restart Services
Once you update your code, you need to rebuild your container to apply those changes.  You can do it by:

```
docker-compose stop
docker-compose build
docker-compose up
```
This creates a new container with your new service code, and restart the services again.

## Optional: Modify Dockerfile for Development
Tired of rebuilding containers?  You can avoid the _stop-build-up_ process by updating Docker settings.

1. Open Dockerfile in ___ci-service___ directory
1. Comment out the following line and save:
  ```dockerfile
ADD . /api
```

1. Open ___docker-compose.yml___ file in the top level directory
1. Add the following command under the _service_ section:
  ```yml
  volumes:
    - ci-service:/api
```

1. Now rebuild and start the containers
1. Edit your service code and save
1. It automatically detects the change and restart the application:

  ```
service_1 |  * Detected change in '/api/api_v1/graph_generator.py', reloading
service_1 |  * Restarting with stat
  ```

Note that this is for development only.  For deployment, you need to use the original Dockerfile to include all of your application source code in the system.


#### Dockerfile for development

```dockerfile
FROM continuumio/miniconda

RUN apt-get update && apt-get install -y \
		g++ build-essential graphviz libgraphviz-dev pkg-config libxml2-dev
RUN conda update conda
RUN conda install scipy numpy networkx
RUN pip install Flask flask-restful py2cytoscape pygraphviz python-igraph redis rq

RUN mkdir /api
WORKDIR /api
#ADD . /api

EXPOSE 5000

ENTRYPOINT ["/api/run.sh"]
```

#### docker-compose.yml for development

```yml
redis:
  image: redis
  ports:
    - "6379:6379"

service:
  build: ci-service
  volumes:
    - ci-service:/api
  links:
    - redis
  ports:
    - "80:5000"
```

## Further readings
* [RQ (Redis Queue)](http://python-rq.org/)
* [Flask-RESTful](https://flask-restful.readthedocs.org/)

----
[Back to Home](Home)