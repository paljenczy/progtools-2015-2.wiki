
## Why code?

See the motivational slides [here](https://www.slideshare.net/secret/8zz0Xe2EpoAvGB).

## Stata I.

### Usage

* for interactive analysis: use the Command Window
    * `PgUp` and `PgDn` lets you navigate between previous commands
    * `Tab` auto-completes variables names
* for other projects: use do file editor (to be able to reproduce the results later by simply running the do file again)

### Variables

* The most obvious building block for coding is the variable
* Stata has two types of it: data variables (take values for each observation for the data loaded in the memory) and local variables

#### Data variables

* Numerical variables
    * stored as byte, int, long, double (from least precise to most precise, from most memory-efficient to least memory-efficient)
    * may have value labels (saves memory relative to strings, and make the handling of categorical variables easier)
    * missing values are stored as `.` which is understood by the largest possible value
    * lots of commands (like `summarize`)  and functions (like `sqrt()`) may be called onto them
    * dates are also stored as numerical values, displaying the days or milliseconds passed after the reference date (1960jan1 00:00:00).

* String variables
    * missing values are stored as `""`
    * lots of functions (like `word()`) may be called onto them
    * there are functions which make possible to create date variables from dates stored as strings (such as `date()` and `clock()`)

Illustration of the material among with other useful commands can be seen [here](https://github.com/paljenczy/progtools-2015-2/blob/master/code/intro_data_variables.do).

## Practice Examples

We recommend to look at [these tasks](https://github.com/paljenczy/progtools-2015-2/blob/master/practice-examples/practice1.do) and try to solve them to make your final project easier.