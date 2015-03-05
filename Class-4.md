## Python II.

Class material can be found in [Lecture 1](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Lecture_1.ipynb) and [Lecture 2](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Lecture_2.ipynb).

### Loops

* `for` loop: walk through something (typically: `list`) and do something at each step
* `while` loop: repeat something as long as a condition is `True`
* `break`: if a `break` statement is reached, the loop terminates
* `continue`: ignore the rest of the indented loop-block and continue with the next iteration

### List comprehensions

* a compact way to generate new lists and dictionaries from existing ones
* `[do_something_with(x) for x in existing_list if (x satisfies some condition)]`
  * similarly, dictionaries can be created `{here come the generating statements}`

### String methods

* strings behave like lists of characters: for example, you can iterate on them
* concatenate with `+`, check substring with `in`
* `split`: if `s` is a string, `s.split()` splits it to a list of strings on spaces
  * you can use other character(s) to split on (e.g., `s.split("_")`)
* `join`: take a list of strings `l_strings`, take a string `s` and concatenate the strings in the list using `s`
  * example: `a = "--".join(["A", "B", "C"])`, then `a` has the value `"A--B--C"`

### Import statements

* import libraries with the `import library_name` syntax
* use functions with the `library_name.function_name` syntax
  * example:

  ```
  import random
  a = random.randint(0, 100)
  ```
* abbreviate with `as`: example: `import numpy as np`
  * use functions like `np.mean`
* import specific functions only: `from numpy import mean, sqrt`

### Functions

* user-defined functions schema:

```
def name_of_function(argument1, argument2, ...):
    """
    docstring
    """
    code block
    return something
```
* flexible
  * may have zero, one or multiple inputs
  * may or may not have a return value
    * execution stops when first `return` statement is reached
  * indentation! after the first line, ending in `:`
* variables in the function only exist within the function
  * whatever value you want to get out of the function, you have to return
* return multiple values: using `tuples`

### File input/output

* in IPython, check current directory with `pwd`, change directory with `cd`
* write a file with `open(filename, "w")`, read with `open(filename, "r")`
  * when a file is open, you can iterate on it line-by-line
* relative paths work in Python

### Homework

You find the solutions to Homework 1 [here](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/practice-examples/Homework_1_solutions.ipynb).

You find the next set of exercises, Homework 2 [here](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/practice-examples/Homework_2.ipynb). Don't worry that it's long! I try to give detailed instructions to lead you.