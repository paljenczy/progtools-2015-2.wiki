## Stata II.

### Variables

* The most obvious building block for coding is the variable
* Stata has two types of it: data variables (take values for each observation for the data loaded in the memory) and local variables

#### Data variables

* see previous [class](https://github.com/paljenczy/progtools-2015-2/wiki/Class-1)

#### Local variables

* Different from data variables: data variables have a value (string or numeric) for each observation in the dataset, whereas local variables have just one values which can by anything
* You can define local variable by `local myvar anything`
* You can refer to your local later by ``myvar'`
* When Stata sees a local variables, it substitutes it values into it so ``myvar'` becomes `anything`
* Useful in lots of settings, see example do file [here](https://github.com/paljenczy/progtools-2015-2/blob/master/code/intro_local_variables.do)

### Loops

* Makes automation of similar tasks really easy
* Most straightforward loop: for loop
* See example do files [here](https://github.com/paljenczy/progtools-2015-2/blob/master/code/foreach.do), [here](https://github.com/paljenczy/progtools-2015-2/blob/master/code/sum_of_first_1000_numbers.do), and [here](https://github.com/paljenczy/progtools-2015-2/blob/master/code/append_trade_files.do).

### Useful commands for working on a project

* `graph export`: save graphs as images (e.g. in `.png`)
* `esttab`: store regression results, report in nicely formatted table, save in `.csv`, `.rtf` or `.tex`
    * provided by a user-written package (written by Ben Jann, Institute of Sociology, University of Bern); you need to install first (`ssc install` or `findit esttab` and click on install)
    * lots of options, more about this command [here](http://repec.org/bocode/e/estout/esttab.html)
* use relative paths instead of absolute paths
    * e.g. `cd ../../data`: goes up two levels from current directory, and goes into the data folder which is found there
    * makes it easier to share projects: you only need to have the same directory structure within the project folder, it does not matter where you store the project folder (whether it is at `c://Users/...` or `/home/divenyijanos/...`) 
    * always use `/` to separate folders as it is understood by all operating systems whereas the `\` which is the default at Windows throws an error in Unix-based machines (like Mac and Linux).


## Practice Examples

We recommend to look at [these tasks](https://github.com/paljenczy/progtools-2015-2/blob/master/practice-examples/practice2.do) and try to solve them to make your final project easier.