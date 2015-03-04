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

### Conditional execution

* anything that evaluates to a Boolean: `True` or `False`
* combine conditions with `and`, `or`; negate with `not`
* if-elif-else
  * ```
    if condition is true:
        [4s]execute block of code
    ```


