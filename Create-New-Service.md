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

__In short, for given _x_, your service can do whatever you want and return the result _y_.__  That is the only requirement.  The simplest service module is something like this: 

__add_one.py__
```python
def add_one(data):
    # Extract value from data dictionary
    x = data['x']
    return {"my_result": x + 1} 
```

That's it.  As long as the return value is JSON serializable, you can return any data.  In general it is recommended to return your result as [Python dictionary](https://docs.python.org/2/tutorial/datastructures.html#dictionaries) object, then Flask automatically convert it into JSON.

## Step 2: Make it a RESTful Resource
Once your service code is ready and is [tested](Test-and-Debug-Services), you can deploy it as a RESTful API using Flask.  To save your time, there are two classes you can use to publish your result as RESTful API.

* __MemoryResultResource__ - If you want to use on-memory database to store your result, you can use this option
* __FileResultResource__ - If your result is too big for memory, you can use this for storing your result as temporary file.

Here is a typical Resource code to publish your service using on-memory queue:

__add_one.py__
```python
from resource_base import MemoryResultResource
from services.add_one import add_one

class AddOneResource(MemoryResultResource):

    def parse_args(self):
        self.parser.add_argument('x', type=int, required=True,
                                 help='An integer X')

    def run_service(self, data):
        return add_one(data)
```

The __parse_args()__ method is the function to extract parameters from POST operation.  In this example, you need to get an integer _x_ from POST request body.  For more information, please read [Flask-Restful documents](https://flask-restful.readthedocs.org/en/0.3.2/reqparse.html).

And __run_service()__ is the function to call your service.  ___data___ object always contains all parsed parameters from the POST request.


## Step 3: Define Resource URI
Now you need to specify the URI for your service.  All service URIs are defined in ___service.py___ module.

You can add your service by inserting the following code segment:

```python
from apiv1.resource_add_one import AddOneResource

api.add_resource(AddOneResource, '/addone')
```

Where _AddOneResource_ is your service resource class and _/addone_ is the URI.  Make sure there is no conflict with other URIs.

Now your project directory should look like this:

```bash
~/p/c/c/ciservice git:develop ❯❯❯ tree                                                                                                   ✱ ◼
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
│   ├── resource_add_one.py
│   ├── resource_base.py
│   ├── resource_example_on_memory.py
│   ├── resource_hello.py
│   ├── resource_return_as_file.py
│   ├── resource_version.py
│   ├── services
│   │   ├── __init__.py
│   │   ├── add_one.py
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

7 directories, 28 files
```

## Step 4: Call your service from sample client

Now you can try your service.  Run the container and call it from simple client code.  There is a sample IPython Notebook in _sample-notebooks_ directory.
 
```python
import requests
import json

# This is your container's IP address
BASE = 'http://192.168.59.103/v1/'
HEADERS = {'Content-Type': 'application/json'}

url_add = BASE + 'addone'
post_data = {
    'x' : 7
}
res = requests.post(url_add, data=json.dumps(post_data), headers=HEADERS)
print(res.content)
```

__Status JSON example:__
```json
{
    "job_id": "0d9040ba-43e5-4511-a7a9-a193398a2a65", 
    "result_type": "memory", 
    "status": "queued", 
    "url": "queue/0d9040ba-43e5-4511-a7a9-a193398a2a65"
}
```

and you can check the result from the job queue API:

__/v1/jobs/0d9040ba-43e5-4511-a7a9-a193398a2a65/result__
```json
{
    "my_result": 8
}
```

## Summary of Service Development
In summary, service development can be done in 3 steps:

1. Implement a Python module in _services_ directory
1. Call it from _Resource_ class 
1. Add URI to _service.py_ module

The most important part is Step 1.  It is the core of your service and you should test it throughly.

----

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