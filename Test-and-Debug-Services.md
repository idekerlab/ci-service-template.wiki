# Testing and Debugging
Testing is an essential part of your service development.  However, not many scientists write tests for their code.  Although writing tests for services takes some time, it saves a lot of your debugging time in the long run.

In this section, you will learn how to write tests for your services. 

## Writing test code
For your convenience, there are several sample unit tests in the ___tests___ directory:

```
~/p/c/c/ciservice git:develop ❯❯❯ tree -L 2
.
├── Dockerfile
├── __init__.py
├── apiv1
│   ├── __init__.py
│   ├── queue
│   ├── resource_base.py
│   ├── resource_example_on_memory.py
│   ├── resource_hello.py
│   ├── resource_return_as_file.py
│   ├── resource_version.py
│   ├── services
│   └── utils
├── run.sh
├── service.py
└── tests
    ├── __init__.py
    ├── __pycache__
    ├── test_graph_analysis_algorithms.py
    ├── test_graph_factory.py
    ├── test_hello.py
    └── test_resource_base.py

6 directories, 15 files
```

In general, you should write unit tests at least for your service code, like the ones under ___apiv1/services___.  Writing test cases is simple, because they are pure Python code and you do not have to worry about layers above.   

This is a toy test example to test the _hello_ service, which takes _name_ as an input parameter, and return greet message as JSON.

```python
import unittest

class TestBaseService(unittest.TestCase):
    def test_say_hello(self):
        from ..apiv1.services.hello import HelloService

        data = {
            'name': 'John Doe'
        }

        result = HelloService.say_hello(data)
        message = result['message']
        self.assertIsNotNone(message)
        self.assertEqual(message, 'Hello John Doe!')
```

In this example, the test class import the _hello_ service module, and call _say_hello_ function to get the result.  Then you need to compare actual output and expected value.  That's all.
 
## Running test code
If you are using IDEs such as [PyCharm}(https://www.jetbrains.com/pycharm/), usually, they have built-in test runners to execute your unite tests.  If you need to run those tests locally (without Docker container), you can run them from your terminal by using [pytest](http://pytest.org/latest/) library.

### Install Test Tools
From your terminal, install tools for testing:
 
```
pip install pep8 pytest pytest-pep8
```

### Check your code style
PEP8 is a Python coding standards and it is recommended to follow when you write Python code.

```bash
cd ciservice
py.test -v --pep8
```

This checks all of your service code and runs all tests in _tests_ directory.

### Further Readings

* [Testing Your Code](http://docs.python-guide.org/en/latest/writing/tests/)

## Debugging your services
(TBD)
It is not recommended to test your service code running in the Docker container.  