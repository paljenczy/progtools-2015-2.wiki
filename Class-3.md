## How to code?

* [Some advice by us](https://www.slideshare.net/secret/j6byOCZ4WcuNEx)
* [Additional advice by Gentzkow and Shapiro](http://faculty.chicagobooth.edu/matthew.gentzkow/research/CodeAndData.pdf) - we highly recommend to read this piece

## IPython Notebook: Lecture 1

[Here](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Lecture_1.ipynb) you can view and download an IPython notebook covering material we discussed.

### Basic variable types

* integers(`int`), floating point numbers (`float`), strings (`str`), Booleans (`bool`)

### Data containers

* lists
  * defined by square brackets `[1, 2, 3]`, commas separate values stored
  * function: `len` gives legth
  * method: `.append(a)` elements the value of variable `a`

* tuples
  * similar to lists, round brackets `(1, 2, 3)`
  * compactly define two variables: `a, b = (1, 2)`

* dictionaries
  * collection of key-value pairs
  * not ordered, lookup table: `d[key]` gives the value corresponding to `key`
  * methods: `.get(key, default_value)`, `.has_key`, `.keys()`, `.values()`, `.items()`

#### Indexation

For lists and tuples
* zero-based: first element of list `a` is `a[0]`
* slicing: get the first `n` element: `a[:n]`, last `n` element: `a[-n:]`
* get list from `n`th to `m-1`th element: `a[n:m]`

### Conditional execution

* anything that evaluates to a Boolean: `True` or `False`
* combine conditions with `and`, `or`; negate with `not`
* if-elif-else

```
    if condition1 is true:
        execute block of code that is indented 4 spaces
```
  * `elif` and `else` are optional
  * if the condition after `if` is false, jump to next `elif`. If that is also false, jump to next `elif`, etc. If all of the conditions are false, execute the `else` part
    
### Homework

1. Install [Anaconda](http://continuum.io/downloads) on your home computer.
2. Go through the relevant parts of [Lecture 1](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Lecture_1.ipynb).
2. Try to solve [Homework 1](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/practice-examples/Homework_1.ipynb).


