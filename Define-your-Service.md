## Define goal of your service
The goal of this project is providing an easy way to build services for bioinformatics from existing tools written in all kinds of programming languages.  This means you should have some tools or functions which you want to call as an language agnostic, RESTful API ___BEFORE___ using this template.  

If you want to write a good (micro) service, you need to define your goal first before start coding.

### ___Do One Thing and Do It Well___
This is a very [old philosophy of UNIX tools](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well) and this concept is getting more and more important as biologists need to handle complex data analysis pipelines.  When you create a new tool, it should handle only one small task, and it should do it very well.  Examples of the _small tasks_ are the following:

* Convert a CSV file into specific JSON format
* Compute centralities of nodes for a given network matrix file
* Generate a histogram as a SVG file from given text file (CSV or TSV)
* Find submodules in a network from a given network file in SIF and set of parameters  

Here is a good reading why this is important for bioinformatics tools:

* [THE SMALL TOOLS MANIFESTO FOR BIOINFORMATICS](https://github.com/pjotrp/bioinformatics)

### _f(x) = y_ 
Good service is stateless, and has no side-effect.  You should write a function to return the same result for an input.  Simplest example is something like:   

```python
def add(x, y):
    return x+y
```

This always return a sum of x and y whenever you call it.  Of course, your function is much more complex, but should follow this to make your service stable and scalable.  The concept is really simple; for a specific set of parameters (inputs), your tool should return always the same result.


## Summary
* __DO NOT start writing your code in the CI template__
* Define the purpose of your tool
  * What is your input?
    * Name of a CSV file
    * URL of an external service
    * etc. 
  * What is your output?
    * a number (length of an AA sequence, global clustering coefficient of a network, etc.)
    * A numeric matrix file as a tab-delimited text file
    * JSON stream which can be piped into other UNIX command line tool