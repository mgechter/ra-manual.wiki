## Be a good code citizen

Team members should take the time to improve code they are modifying or extending even if they did not write it themselves. A core of good code plus a long series of edits and accretions equals bad code. The problem is that the logical structure that made sense for the program when it was small no longer makes sense as it grows. It is critical to regularly look at the program as a whole and improve the logical structure through reorganization and abstraction. Programmers call this “refactoring.” Even if your immediate task only requires modifying a small part of a program, we encourage you to take the time to improve the program more broadly. At a minimum, you should guarantee that the code quality of the program overall is at least as good as it was when you started.

## Keep it short

No line of code should be more than 100 characters long. All languages we work in allow you to break a logical line across multiple lines on the page (e.g, using `///` in Stata or `...` in Matlab). You may want to set your editor to show a “margin” at 100 characters.

Functions should not typically be longer than 200 lines. If your function is much larger than this, consider breaking it into two scripts if appropriate in the context.

## Use whitespace and indents to make code scannable

Carriage returns should separate blocks of related commands. Major sections of code can be separated with two carriage returns.

Use spaces rather than tab characters to indent. Many editors automatically insert spaces when you press tab. Others allow this as an option.

Commands inside functions or loops should be indented four spaces.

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