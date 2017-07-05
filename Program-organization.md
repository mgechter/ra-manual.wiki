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

## Keep it short

No line of code should be more than 100 characters long. All languages we work in allow you to break a logical line across multiple lines on the page (e.g, using `///` in Stata or `...` in Matlab). You may want to set your editor to show a “margin” at 100 characters.

Functions should not typically be longer than 200 lines. If your function is much larger than this, consider breaking it into two scripts if appropriate in the context.

## Commenting at the top of programs

At the top of main programs (that is, not sub functions in /depends/), you should add a 4-line block of comment line beginnings and include on the 2nd line a brief description of the script. For example, in Stata

```
*
* 1_ReadRawData.do: This script reads in raw data and 
*                   prepares them for analysis
*
```