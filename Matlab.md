Some Matlab relevant sections of the general principles are:
- [Keep it short](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#keep-it-short) Make sure that programs are short, split into multiple functions if necessary. If a piece of code is long, or is repeated, write a sub-function (stored in /depends/) to perform that block of code.
- [Use locals not globals](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#use-locals-not-globals) Make sure that all inputs to functions are passed to it explicitly. [Store each input as a variable](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#save-long-strings-as-variables) not by writing in the function directly. For example
``` 
function_1(1, 0, x);
```
is not clear but
```
opt_play_results = 1;
opt_sim_results  = 0;
theta_hat        = x; % parameter estimate
function_1(opt_play_results, opt_sim_results, theta_hat);
```
is much better.
- [File Naming](https://github.com/mgechter/ra-manual/wiki/Directory-Structure#file-naming) Matlab doesn't allow programs to start with numbers, so prefer a number with "m" for example

```
m1_readData.m
m2_estimateModel.m
m3_simulateModel.m
```
- [Dependent Directory](https://github.com/mgechter/ra-manual/wiki/Directory-Structure#dependent-directory) Matlab often requires the use of multiple auxiliary functions that are called within main programs. Save them in /code/depends/