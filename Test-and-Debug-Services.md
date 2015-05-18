# Testing and Debugging
Testing is an essential part of your service development.  However, not many scientists write tests for their code.  Although writing tests for services takes some time, it saves a lot of your debugging time in the long run.

In this section, you will learn how to write tests for your services. 

## Writing test code
For your convenience, there are several sample unite tests in the ___tests___ directory:

```
~/p/c/ci-service-template git:develop ❯❯❯ tree -L 2
.
├── LICENSE
├── README.md
├── ci-service
│   ├── Dockerfile
│   ├── __init__.py
│   ├── api_v1
│   ├── run.sh
│   └── service.py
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
├── sample-notebooks
│   └── task_caller.ipynb
└── tests
    ├── __init__.py
    ├── test_graph_analysis_algorithms.py
    ├── test_graph_factory.py
    ├── test_hello.py
    └── test_resource_base.py

8 directories, 18 files
```



```python
import unittest

class TestBaseService(unittest.TestCase):

    def test_say_hello(self):
        from api_v1.services.hello import HelloService
        data = {
            'name': 'John Doe'
        }

        result = HelloService.say_hello(data)
        message = result['message']
        self.assertIsNotNone(message)
        self.assertEqual(message, 'Hello John Doe!')
```

## Debugging your services

It is not recommended to test your service code running in the Docker container.  