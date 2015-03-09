### Topics covered in Notebook format

[Lecture 2](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Lecture_2.ipynb) contains file IO, [Modules for data retrieval](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Modules_for_data_retrieval.ipynb) covers the other topics discussed in class 5.

### File input-output

* `with open(filename, "w" or "r") as f:` spares us having to close the opened file (both for reading and writing)
* the `csv` module makes it easy to read/write `.csv` files
* read a `.csv` file as rows being dictionaries with `csv.DictReader(filename, delimiter=",")`
* write a list of dictionaries with `csv.DictWriter(filename, delimiter=",", fieldnames=[field1, field2, ...])` where `fieldnames` equals a list of strings that are the keys of the dictionaries to be written

### Regular expressions

Regular expressions are used to detect patterns in texts.
Good source of learning: [Dive into Python](http://www.diveintopython.net/), Chapter 7.

Basic usage:
```
import re

pattern = re.compile("^\d{2,3}-\d{3}-\d{3}$")
match = pattern.search(text)
```

* `^`: beginning of text, `$`: end of text
* `\d`: match numeric character, `\w`: numeric or alphabetic, `[A-z]`: only alphabetic
* `+`: one or more occurence, `*`: zero or more occurence
* `{n}`: exactly `n` occurence, `{m,n}`: no less than `m`, no more than `n` occurence
* `(a|b)`: `a` or `b`
* `(x)` means a group: if there is a match, the object returned by `search` has a `.groups()` function with which you can get the groups from the matched pattern.
  * example: `"800-123-345"` matches the pattern `"^(\d{3})-(\d{3})-\d{3}"` and if we call the `.groups()` method on the object returned by `.search`, we get a tuple `('800', '123')` as a result, as we used two groupings `()` in the pattern

### Requests

* `import requests`
* download a webpage as an HTML text with `requests.get(link).content`

### Beautiful Soup
* `from bs4 import BeautifulSoup`
* having an HTML text `html_text`, `soup = BeautifulSoup(html_text)` creates a variable `soup` that contains the HTML as a searchable object
* use `soup.find_all(tag_name, attribute=re.compile(pattern_string))` to find all HTML tags that have the name `tag_name` and have an attribute `attribute` matching the regular expression
  * result is an object that you can iterate on (like a list, iterate with a `for` loop for example)
  * for each element, use the `.get_text()` method to get the text contained in the HTML tag
* to infer what to look for, use your browser: Right click -> Inspect element
  * the element gets highlighted in a viewer that shows the HTML file
  * this way you see what kind of tag it is enclosed in and what attributes the tag has
  * example: `<span class="listing-price blocker">$2,950,000</span>`
    * tag type: `span`, attribute: `class` with value `"listing-price blocker"`
    * search for this type with BeautifulSoup: `soup.find_all("span", class_=re.compile("listing-price blocker")`
      * `class` is a reserved word in Python so that's why we have to use the underscore (`class_`) when searching for it in 

### Homework

The solutions to Homework 2 can be found [here](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/practice-examples/Homework_2_solution.ipynb).