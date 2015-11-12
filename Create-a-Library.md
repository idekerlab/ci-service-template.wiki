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



## Tips for Specific Programming Languages


### Python 



## Summary
* You can write your tool or library in any programming languages
* The code should be completely independent from this CI template
* Writing your service as a UNIX command line tool is a good idea
* Build your code as an standard format for the language
    * Python users - Deploy your package to PyPI
    * Java users - Pack everything into a single JAR
    * JavaScript users - Package your code as a npm
    * Go users - make it callable from command line 
        * [This](https://github.com/codegangsta/cli) is a great template to write stand-alone command line tool in Go