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
