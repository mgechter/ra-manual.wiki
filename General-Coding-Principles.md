## Be a good code citizen

Team members should take the time to improve code they are modifying or extending even if they did not write it themselves. A core of good code plus a long series of edits and accretions equals bad code. The problem is that the logical structure that made sense for the program when it was small no longer makes sense as it grows. It is critical to regularly look at the program as a whole and improve the logical structure through reorganization and abstraction. Programmers call this “refactoring.” Even if your immediate task only requires modifying a small part of a program, we encourage you to take the time to improve the program more broadly. At a minimum, you should guarantee that the code quality of the program overall is at least as good as it was when you started.

## Keep it short

No line of code should be more than 100 characters long. All languages we work in allow you to break a logical line across multiple lines on the page (e.g, using `///` in Stata or `...` in Matlab). You may want to set your editor to show a “margin” at 100 characters.

Functions should not typically be longer than 200 lines. If your function is much larger than this, consider breaking it into two scripts if appropriate in the context.

## Use whitespace and indents to make code scannable

Carriage returns should separate blocks of related commands. Major sections of code can be separated with two carriage returns.

Use spaces rather than tab characters to indent. Many editors automatically insert spaces when you press tab. Others allow this as an option.

Commands inside functions or loops should be indented using one tab.

The first row of every function definition should start at zero indent. Do not use indents to indicate levels of the functional hierarchy (functions, sub-functions, sub-sub-functions, etc.)

Logical lines broken across multiple rows (e.g, using `///` in Stata or `...` in Matlab) should be indented two spaces and aligned vertically for clarity. E.g., 

```
function [data, options] = format_raw_data(input_1, input_2,...
                                           input_3, input_4);
```

Equals signs, arithmetic operators, etc. should be padded with spaces where it improves clarity. Function arguments should be separated with a space after the comma:

```
my_function(x, y, z)
```

A large number of related commands that suggests a tabular format should be aligned vertically for easy scanning. E.g.,

```
cats                  = 10;
dogs                  = 4;
tyrannosaurus_rexes   = 1;
pigeons               = 2;
pigs                  = 8
dragons               = 25;
other_animals         = 5;
```

## Order functions for linear reading

Remember to order functions for linear reading. E.g.,

```
function main
    [code that calls func_I and func_II]
function func_I
    [code that calls func_1]
function func_1
    [...]
function func_II
    [code that calls func_2]
function func_2
    [...]
```

This means the reader can quickly scan the code to see what's happening

## Use relative paths

Always use relative paths so that scripts can run across team members' machines. Where possible use forward slashes `/` since this are compatible across *nix and windows.

## Define path locations at the top of a script

In many cases (e.g. Stata and Python) we will repeatedly make calls to bring in files from other directories. For examples, in a Stata program in /cleaning/ we may call in multiple datasets from /raw/. At the top of the program, store these locations as globals (this is the one exception where we allow globals!). For example, suppose in our cleaning script we have 

```
import delimited using ../../../../raw/SECC/Maharashtra.csv, clear
[More code]
import delimited using ../../../../GIS/processed/distance_to_mills.csv, clear
[More code]
```

These lines are hard to read, so instead at the top of the program we define 

```
global raw_dir "../../../../raw"
global GIS_dir "../../../../GIS"

import delimited using "$raw_dir/SECC/Maharashtra.csv", clear
```

This will make the script easier to read, especially by giving the directories intuitive names.

These same principles are equally important across languages, especially in ArcPy where we will use many references to file directories.

## Use locals, not globals

In programs such as Matlab and Stata, it is possible to store variables/numbers/strings in both locals and globals. Using globals allows the programmer to access a variable that hasn't been defined in a string. For example, suppose we have a Matlab script `function_1` that defines a global variable `x` and calls `function_2` which uses `x`. Then `function_2` would not have to list `x` as an input, since it is available globally to all functions called from `function_1`. However, this is messy as it gets hard to keep track of what has been defined where and thus makes the code more error prone. So be sure to always explicitly give functions the list of all inputs that it requires (in this case, `function_2(x)`).

## Save long strings as variables

Often in highly functional languages such as Python and Matlab you will pass arguments to subfunctions, which in many cases will be strings. For example,

```
geocode_addresses("../../raw/addresses/address_list_cleaned.csv", "../output/address_geocoded.csv",1)
``` 

This is really hard to understand at a glance what's going on. What are these long strings? What is the option 1? Instead you should store the inputs to the function as local variables whose names immediately indicate what the input is:

```
input_addresses   = "../../raw/addresses/address_list_cleaned.csv"
output_addresses  = "../output/address_geocoded.csv"
use_google_places = 1
geocode_addresses(input_addresses, output_addresses, use_google_places)
```

Much better.

When the inputs to a function exceed 100 characters, you should break over lines e.g.

```
geocode_addresses(input_addresses1, input_addresses2, input_addresses3, 
                  output_addresses, use_google_places)
```


## Commenting at the top of programs

At the top of main programs (that is, not sub functions in /depends/), you should add a 4-line block of comment line beginnings and include on the 2nd line a brief description of the script. For example, in Stata

```
*
* 1_ReadRawData.do: This script reads in raw data and 
*                   prepares them for analysis
*
```

## Functional vs Linear Format

A linear format of programming works as follows (using a Stata example)

```
*****************************
* Prepare data
*****************************
* Format X variables
... 
* Format Y variables
... 
*****************************
* Run regressions
*****************************
... 
*****************************
* Output tables
*****************************
 ...
```

A functional format works instead as 

```
* PROGRAMS

program main
    prepare_data
    run_regressions
    output_tables
end

program prepare_data
    X = format_x_vars
    Y = format_y_vars
    ...
end

program format_x_vars
    ...
end

program format_y_vars
    ...
end

program run_regressions
    ...
end

program output_tables
    ...
end

* EXECUTE
main
```

The main difference is that the functional format has a "master" function called main that contains subprograms that run each element of the code. When it is called at the end, it runs each sub-program in turn and thus achieves the same output as the linear output which writes all the raw code down in a linear fashion, identifying what each code block does by comments.

Wherever possible (mostly in Stata and Python), we prefer the functional format since it makes the code easily scannable. For example, in this case the ready can simply read the main function to see what the program is doing. Moreover, the use of other nested functions in prepare_data means that that program will remain short and readable. So by separating out into various subfunction, it is also immediate what each block of code is doing.

Finally, make sure to give each program an intuitive name separating by underscores to improve readability.