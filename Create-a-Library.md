## Introduction
Once you define the goal of your service, the next step is implementing it as a stand-alone tool or a library.  The good news is you can use _ANY_ programming languages of your choice to do this task.  Again, this part is also completely independent from CI template.  The point is, first, __you need to write a code to work nicely as an independent tool/library.__

## Best Practices

You can learn a lot from old UNIX command line tools.

### Example: wc
___wc___ is a tool to read stream of texts and display number of word, line, character, and bytes.  Here is the output of _man_ for the command: 

```
WC(1)                     BSD General Commands Manual                    WC(1)

NAME
     wc -- word, line, character, and byte count

SYNOPSIS
     wc [-clmw] [file ...]

DESCRIPTION
     The wc utility displays the number of lines, words, and bytes contained in each input file, or standard input (if no file is specified) to the standard output.  A line is defined as a string of characters delimited by a <newline> character.  Characters
     beyond the final <newline> character will not be included in the line count.
```

__Your function or tool should work like this, i.e., it should take a simple input, and returns a result.__


```bash
❯❯❯ wc README.md
      16      76     536 README.md
```

* Input - Text file location (file name)
* Output - Line, word, and byte counts

Your service code should work like this.  Let's see some examples in more realistic, language specific ones.


## Tips for Specific Programming Languages
Again, you can use ___any___ programming language of your choice, but there are some differences between Java/Python and others:

* If you use Java or Python, you have two choices; you can write your code as a library to be embedded into CI worker template, __OR__ write as a stand-alone command line tool
* If you use other languages, you need to write your code as an independent command line tool 

(As of Nov. 2015.  More language templates will be available later) 

At this point, you don't have to worry about this.  All you have to do is write your service code as a reusable library.

### Python 
The standard way to write Python tool is packing your functions as a PyPI-installable package.  Once you publish it to [PyPI repository](https://pypi.python.org/pypi), all Python users can install your tool with one command.  Unfortunately, many Python coders simply write ad-hoc scripts and leave them in their repos.  Please stop doing it and follow the great standards!

__If you write your service code in Python, you should deploy your package to PyPI first.  Until then, forget about CI template.  It is too early to think about how to embed your code into CI.__  You should make sure there is no dependency to the CI template, and it should be re-usable in other situations.  

If you are not familiar with PyPI, you can read these instructions:

* [The Hitchhiker’s Guide to Packaging](https://the-hitchhikers-guide-to-packaging.readthedocs.org/en/latest/)
    * __A MUST READ for the first time package developers!__
* [How to submit a package to PyPI](http://peterdowns.com/posts/first-time-with-pypi.html)


#### Example: Heat Diffusion Tool
This is an example service called in the CI template.  The first task I've done was create a reusable Python library from existing code base.

* [hdsubnetfinder 0.2.2](https://pypi.python.org/pypi/hdsubnetfinder)
* [hdsubnetfinder Source Code](https://github.com/idekerlab/hdsubnetfinder)

As you can see, there is absolutely NO relationship between this library and CI template.  This is the most important idea you need to understand.  __Writing a service for Cytoscape CI DOES NOT mean write CI-depednent service code.__  At the beginning, the most important thing you need to do is writing a clean, simple library for your problem.

Here is an example code for using this HD finder library:
```python
from hdsubnetfinder.kernel.kernel_generator import KernelGenerator
from hdsubnetfinder.subnetwork.sub_network_finder import SubNetworkFinder
from hdsubnetfinder.kernel import kernel_util

# Sample network file in SIF format
network_file = 'http://chianti.ucsd.edu/~kono/ci/data/HumanNet.v1.symbol.sif'

# Create a kernel generator
generator = KernelGenerator()

# Create Kernel Object from the sample network
kernel = generator.create_kernel(network_file)

# If necessary you can save it in a file
kernel_util.write_kernel(kernel, 'human_net.kernel.symbol.txt')
```

As you can see, this library works as an independent tool to compute a kernel from given network file in SIF and there is absolutely no relationship between this and CI.  This is what you need to do as the first step to create CI service.

Please write your Python service code as a standard PyPI package.  Then it can be used in many situations.  Calling it from CI template is just one use case among all possible use cases of your library.

### Java
(TBD)

### All Others
Although we have only two CI templates (Python and Java), you can use all kinds of other languages.  Why?

#### Calling a service as an external process
Python and other programming languages has functions to call external applications as child processes:

* [subprocess — Subprocess management](https://docs.python.org/3.5/library/subprocess.html)

CI template uses this mechanism to call existing applications to  

The point is, __if you implement your service as a UNIX command-line tool, it call be called from the template.__  For example, if you want to use ___wc___ command discussed above, you can write a shell script to call it:

```line_count.sh``` - Script to display number of lines for the given text file

```bash
#!/usr/bin/env bash

wc -l $1 | awk '{print $1}'
```

And you can do same thing for your service.  If you have a command line tool to convert [CX]() JSON stream into [Cytoscape.js]() JSON file, your caller script can be something like:

```bash
#!/usr/bin/env bash
input_cx_file=$1
target_cytoscapejs_file=$2

cx2cytoscapejs $input_cx_file > $target_cytoscapejs_file
```

The point is, make sure your program can be called as a command line tool.  Then it is easy to embed your service code into CI template.

More details will be discussed later. 


## Summary
* __FORGET ABOUT CI TEMPLATE.  IT IS TOO EARLY TO WORRY ABOUT IT!!!__
* __DO NOT touch CI template code yet__
* Write your code as a reusable component
    * It should work as an independent library or command line tool
* You can write your tool or library in any programming languages
* The code should be completely independent from this CI template
* Writing your service as a UNIX command line tool is a good idea
* Build your code as an standard format for the language
    * Python users - Deploy your package to PyPI
    * Java users - Pack everything into a single JAR
    * JavaScript users - Package your code as a npm
    * Go users - make it callable from command line 
        * [This](https://github.com/codegangsta/cli) is a great template to write stand-alone command line tool in Go