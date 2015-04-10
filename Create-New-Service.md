# Create Your Own Service

## Reading Actual Service Code
First, let's read the actual code segment of the sample service.  All service code is in ___ci-service___ directory:

```bash
~/prog/ci/ci-service-template/ci-service (master ✔) ᐅ tree
.
├── Dockerfile
├── api_v1
│   ├── __init__.py
│   ├── graph_analysis.py
│   ├── job.py
│   ├── jobs.py
│   └── version.py
├── common
│   └── __init__.py
├── run.sh
└── service.py

2 directories, 9 files
```

This directory structure is a typical example of Flask-based RESTful API.  In this template, there is a python module implementing simple graph analysis algorithms, such as [PageRank](http://en.wikipedia.org/wiki/PageRank).  Here is the code to accept the __POST__ requests from clients:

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



## Further readings
* [RQ (Redis Queue)](http://python-rq.org/)
* [Flask-RESTful](https://flask-restful.readthedocs.org/)