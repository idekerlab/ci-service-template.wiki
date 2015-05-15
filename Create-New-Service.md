# Create Your Own Services

## Reading Actual Service Code
First, let's read the actual code segment of the sample service.  All service code is in ___ci-service___ directory:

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

This directory structure is a typical example of Flask-based RESTful API.  In this template, there is a python module implementing simple graph analysis algorithms, such as [PageRank](http://en.wikipedia.org/wiki/PageRank).  Here is the code to accept the __POST__ requests from clients:

__resource_example_on_memory.py__
```python
# -*- coding: utf-8 -*-
import logging

from flask.ext.restful import Resource
from resource_base import MemoryResultResource, RESULT_MEMORY

from services.graph_analysis_algorithms import GraphAnalysisAlgorithms, Betweenness, PageRank

# Actual instance of services
algorithms = GraphAnalysisAlgorithms()
algorithms.register(Betweenness())
algorithms.register(PageRank())


class GraphAlgorithmResource(Resource):
    """
    List of all available algorithms
    """

    def get(self):
        return algorithms.get_all_algorithm_names()


class MemoryResultExampleResource(MemoryResultResource):

    def post(self, algorithm_name):
        """
        Create and submit a new graph analysis job in the queue.
        :return:
        """
        self.parse_args()
        data = self.parser.parse_args()
        data['algorithm_name'] = algorithm_name
        return self.submit(self.run_service, data, result_type=RESULT_MEMORY), 202

    def parse_args(self):
        self.parser.add_argument('elements', type=dict, required=True, help='Elements')
        self.parser.add_argument('data', type=dict, required=True, help='Network Attr')

    def run_service(self, data):
        """
        Directly return statistics as list

        :param data: Must contain algorithm name, and Cytoscape.js style graph object

        :return: List of statistics
        """
        algorithm_name = data['algorithm_name']
        algorithm = algorithms.get_algorithm(algorithm_name)

        logging.getLogger(__name__).debug('Calculating ' + algorithm_name)

        return algorithm.calculate(data)
```
__graph_analysys.py__
```python
def post(self):
    self.__parser.add_argument('elements', type=dict, help='Elements')
    self.__parser.add_argument('data', type=dict, help='Network Attr')
    graph = self.__parser.parse_args()

    # Send the time-consuming job to workers
    job = q.enqueue_call(func=self.calculate, args=(graph, {}), result_ttl=RESULT_TIME_TO_LIVE)
    job_list.append(job.get_id())

    result = {
        'job_id': job.get_id(),
        'status': job.get_status(),
        'url': 'http://192.168.59.103/v1/jobs/' + job.get_id()
    }

    return result, 202
```

The most important line is:

```python
job = q.enqueue_call(func=self.calculate, args=(graph, {}), result_ttl=RESULT_TIME_TO_LIVE)
```

This line of code actually submits your job to the queue.
 
* ___func___ - Actual function to be submitted to the task queue
* ___args___ - parameters passed to the function
* ___result_ttl___ - Time-to-live.  If you set this number to __n__, result will be saved for __n__ seconds. 

In general,　__implementing new service means simply add new Class extending restful.Resource and submit new job to the queue__.


## Step 1: Develop a service 

```bash
~/p/c/c/c/a/services git:develop ❯❯❯ tree                                                                             ⬆
.
├── __init__.py
├── graph_analysis_algorithms.py
├── graph_factory.py
└── hello.py

0 directories, 4 files
```
Here is a toy example how to add new API as a python module:

__hello.py__
```python



from flask.ext import restful
from jobs import q, job_list
import time


class HelloService(restful.Resource):
    """
    Toy example to learn how to implement yo
    """

    def post(self):
        # Send the time-consuming job to workers
        name = 'John'
        job = q.enqueue_call(func=self.greet, args=(name,), result_ttl=6000)
        job_list.append(job.get_id())

        result = {
            'job_id': job.get_id(),
            'status': job.get_status()
        }

        return result, 202

    # Essentially, implementing new service means adding function like this.
    def greet(self, name):
        """
        Returns greeting message after 20 seconds.

        :param name: Name of the person
        :return: Greeting message
        """

        # Sleep for 20 seconds to emulate long-running task
        time.sleep(20)
        return 'Hello ' + name + '!'
```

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