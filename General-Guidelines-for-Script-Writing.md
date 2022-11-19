## Introduction
This document is intended to provide the guidelines for writing scripts intended for use in the lab.

## Table of Contents
* [Python Versions](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#python-versions)
* [Commonly Used Modules](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#commonly-used-modules)
* [Don't Be Too Clever; Focus on Readability](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#dont-be-too-clever-focus-on-readability)
* [Docstrings](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#docstrings)
* [Guidelines for Commenting](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#guidelines-for-commenting)
* [Functions, Type Hints, and Returns](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#functions-type-hints-and-returns)
* [Importing](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#importing)
* [Guidelines for Handling Exceptions](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#guidelines-for-handling-exceptions)
* [`argparse`](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#argparse)
* [`pathlib`](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Script-Writing#pathlib)

## Python Versions
The target version of Python that we develop for the latest version of 3.11. The end of support for 3.11 is October 2025. Only change the version of Python if programs in your pipeline do not support 3.11. Ensure that any script that requires a different version of Python specifies it in the script docstring.


## Commonly Used Modules
There are four modules in the standard library that are commonly used in the lab: 
1. `argparse`: argument handling for command-line applications
2. `pathlib`: OS-agnostic path handling library
3. `csv`: library for reading and writing delimited files
4. `time`: library for interacting with OS time
 
There are two third-party libraries that are commonly used: 
1. `pandas`: data analysis library
2. `Biopython`: library for handling sequencing and other biological data

Refer to the user guides and documentation for each of these libraries for more information on how to implement them in your own code. The only libraries that will be discussed in this guidelines document are `argparse` and `pathlib`, due to their ubiquity in most scripts and programs.

## Don't Be Too Clever; Focus on Readability
The value of working in python is that the language is more readable than others. For transparency, focus on writing with readability in mind. This allows the code to be understood by non-programmers of the lab. We are not programmers; we are data scientists. This is most notable, apparently, with Erick's nested list comprehensions.

This is a worked example showing the difference in readability.
```
# This is a two-dimensional matrix
matrix = [[0, 1, 2],
          [0, 1, 2],
          [0, 1, 2]]
```

There are a few ways to extract each value into a single list. Directly below is an implementation using a for-loop. Notice the readability. It first iterates over each row in the matrix, then for each row, it iterates over each value and adds it to the list of matrix elements.

```
# To extract elements with readability, use a for-loop
matrix_elements = []
for row in matrix:
    for n in row:
        matrix_elements.append(n)
```

This solution below uses a nested list comprehension. Note that while it efficiently uses just 1 line instead of 4, it may be difficult to decipher what is being performed.
```
# Erick likes this better.
matrix_elements = [n for row in matrix for n in row]
```

Regardless of cleverness, it is important that everything is properly commented so that the next user understands the purpose of the code, even if they may not understand your implementation. Use your discretion.
 
Verbosity can improve the readability of code. Try not to use single letter variables and be descriptive with variable naming and function naming. Again, use your discretion for what is appropriate. 

## Docstrings
Docstrings are a special type of built-in string that can be accessed by the `help()` command in the terminal. Docstrings are the primary in-code method of documenting modules, classes, and functions. According to `PEP 257`, docstrings are 
 
The module/script docstring needs to contain five components: 
1.	Description of the module. Should not exceed a couple of sentences. Make note of any dependencies. 
2.	One-line summaries of classes, exceptions, and functions that the module/script has. 
3.	Author name
4.	Version number
5.	Date last modified
 
A class docstring should summarize its purpose and behaviour, then provide a brief descriptions of public methods and class properties. 
 
A function docstring should summarize its purpose and behaviour, and provide brief descriptions of its parameters and return. 
 
Docstrings do not need to include detailed information on the implementation; that should be reserved for in-line comments. 

## Guidelines for Commenting
Comments should be used judiciously. 
Comments are not needed when the code itself is self-explanatory. 

```
#BAD COMMENT: CODE IS OBVIOUS
#Creating string bob with value 'Hello'
bob = 'Hello'
```

Comments are not a replacement for terse code and poorly named variables. 
```
#BAD COMMENT: POOR NOMENCLATURE
#list of people and the number of spoons they own
x = [
    ('Bob', 5),
    ('Sarah', 6)
]
#for each person in the list
for i in x: 
    #print their name
    print(x[0])
```
```
#GOOD: BETTER NOMENCLATURE
spoons_owned = {
    'Bob':5,
    'Sarah':6,
}
for person in spoons_owned.keys():
    print(spoons_owned[person])
```

What comments should be used for is providing context and explanation of the implementation of code that is more complex and difficult to understand. It is also recommended that comments are used to plan out code (e.g. writing pseudocode version of process). 
 
Three comment tags are protected: 
1. `TODO`: indicates that there is a task that must be completed at that part of the code
2. `FIXME`, `BUG`: indicates specifically that there is a documented issue at that part of the code
These tags should be placed at the site of where the changes need to be made. 
Note that these tags are picked up by the code highlighter of Visual Studio Code. 
 
Refer to https://realpython.com/python-comments-guide/ for more information; this is where most of the guidelines are from. 

## Functions, Type Hints, and Returns
Whenever a function is created, type hints should be provided for both the parameters and the returned object. Since type hints are used, the docstrings accompanying the function do not necessarily need to specify the types of parameters and returned objects. Note that even if a function does not return anything, it should still have 'return none' for clarity. 

```
def example_function(parameter1 : int) -> None: 
    """Prints the supplied parameter"""
    print(str(parameter1))
    return None
```

## Importing
Some of our scripts are intended to be packaged. While dry imports will be resolved when compiled, it is recommended not to perform dry imports to be aware of what methods and classes are actually being imported. 
```
# this is not a dry import; maybe do this when applicable
from pathlib import Path

# this is a dry import; maybe don't do this all the time
import pathlib
```
It is, however, recognized that there are cases where retaining the module is valuable for clarity. Use your discretion as to what to do best. 
```
# in this case, this method is too broadly named and makes more sense to include the module for clarity
from csv import writer
writer(csv_file)
 
# this is more clear
import csv
csv.writer(csv_file)
```

## Guidelines for Handling Exceptions
When raising errors, try to use built-in exceptions rather than exceptions from modules. Something about the rationale that the error should be something that is caught at the level of written code rather than a deeper error that exists only in the module or something.
 
Some thing about how you shouldn't try to raise `SeqRecord` errors if a built-in `KeyError` makes more sense?
 
#TODO: Finish this section


## argparse
For CLI argument handling, use the argparse module. 
Example of its implementation: 
```
from argparse import ArgumentParser
 
def parse_args(): 
    # Create ArgumentParser object; main entry point
    parser = ArgumentParser('This is an argument parser.', epilog='V0.1')
    
# Adding arguments
    parser.add_argument(
        'positional_argument',
        type=int,
        action='store',
        help='This is a positional argument.'
    )
    parser.add_argument(
        '-o', '--optional_argument',
        dest='optional_argument',
        action='store_true',
        help='This is an optional argument',
    )
 
    # Read the arguments
    args = parser.parse_args()
 
    # To access the arguments, use dot operator
    positional_argument = args.positional_argument
 
    # The name of optional arguments is the string provided to dest
    optional_argument = args.optional_argument
 
    return args
```
Refer to the following resources for additional information: 
https://realpython.com/command-line-interfaces-python-argparse/
https://docs.python.org/3/library/argparse.html

## pathlib
pathlib is a relatively new standard library that replaces old methods of handling file and directory paths in Python. Core to the pathlib library are `Path` objects, which represent the full path to a file or directory. Relative paths are parsed according to the user's own path system -- i.e. `PosixPath` vs `WindowsPath`. 

```
import pathlib
# Creating a Path object
input_path = pathlib.Path('C:/example_directory/example_item.txt')
 
# Relatively, while working in example_directory
relative_path = pathlib.Path('example_item.txt').resolve()
# this will create an object that is identical to input_path
 
# Getting parts of the file name; these are str type
filename = input_path.name # output : example_item.txt
filename_noext = input_path.stem # output : example_item
ext = input_path.suffix # output : .txt
 
# Getting only the directory
directory_path = input_path.parent # output : C:/example_directory/
 
# Getting all files in a directory with specific pattern in filename
for file_path in directory_path.glob('*.txt'): 
    print(file_path)
 
# Joining paths; directory to file
new_path = directory_path.joinpath('new_example_item.txt')
 
# Checking for type
new_path.is_dir()
new_path.is_file()
```
Refer to the following resources for additional information: 
https://realpython.com/python-pathlib/
https://docs.python.org/3/library/pathlib.html

## Changelog
* 1.0.1 (August 31 2022): Handling Exceptions
* 1.0.0 (August 26 2022): Initial draft of document
