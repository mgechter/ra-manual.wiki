## Use relative paths

Always use relative paths so that scripts can run across team members' machines. Where possible use forward slashes `/` since this are compatible across *nix and windows.

## Use locals, not globals

In programs such as Matlab and Stata, it is possible to store variables/numbers/strings in both locals and globals. Using globals allows the programmer to access a variable that hasn't been defined in a string. For example, suppose we have a Matlab script `function_1` that defines a global variable `x` and calls `function_2` which uses `x`. Then `function_2` would not have to list `x` as an input, since it is available globally to all functions called from `function_1`. However, this is messy as it gets hard to keep track of what has been defined where and thus makes the code more error prone. So be sure to always explicitly give functions the list of all inputs that it requires (in this case, `function_2(x)`).