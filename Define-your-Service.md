## Define goal of your service
The goal of this project is providing an easy way to build services for bioinformatics from existing tools written in all kinds of programming languages.  This means you should have some tools or functions which you want to call as an language agnostic, RESTful API ___BEFORE___ using this template.  

If you want to write a good (micro) service, you need to define your goal first before start coding.

### ___Do One Thing and Do It Well___
This is a very old philosophy of UNIX tools.


### _f(x) = y_ 
Good service is a stateless, and has no side-effect.  You should write a function to return same result always for the same input.   

```python
def add(x, y):
    return x+y
```