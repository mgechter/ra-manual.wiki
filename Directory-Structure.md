## General structure

Each new directory should have the following contents

```
/code/
/output/
/temp/
readme.txt
```

The readme.txt should describe what the directory does, and what are the outputs.

The /temp/ directory is not checked in to Github; this is where you should store anything you want to save during your work in the directory but is not a final output of the code. To ensure nothing in the directory is checked in, when you create /temp/, put a `.gitignore` file inside it with the text:

```
*
```

In cases where there are dependent functions, e.g. in Matlab, these should be stored in /code/depends/. It's perfectly fine to make multiple subdirectories in /depends/ if it makes things clearer.

Folder names should not include spaces since this may create difficulties when coding. Use underscore, "_", when needed.

## Contents of /output/

It's key that the contents of /output/ is easily scannable. We don't want output folders with huge numbers of files with unclear names. So:
- Use as many subfolders in /output/ as needed to make things as clear as possible. For example, you might have for an analysis directory

```
/output/figures/employment/initial_period/
/output/figures/employment/growth/
/output/figures/employment/pretrends/
/output/figures/population/
...
/output/tables/employment/
/output/tables/population/
```
The aim is to make it readable and scannable.
- Use intuitive names when naming output. `Regression_output1.tex` is bad but `EmploymentRegression_Main.tex` is good.
## File naming

In most languages, scripts can be saved with a number at the beginning (e.g. Stata, Python). You should save files with number prefixes in the order they should be run. For example, a cleaning directory might contain

```
1_readRawInputs.do
2_cleanFirmData.do
3_cleanPopData.do
4_cleanSpatialData.do
```

Then it is immediately apparent what the directory is doing, both in the ordering and the clear naming of scripts.

Always be sure to give scripts (and functions) clear, intuitive names indicating what they do. The purpose of scripts/functions should be apparent without the need for explanation through comments.

## Dependent directory

In some languages, such as Matlab, you may need somewhere to save dependent programs that are called during the main functions in /code/. For example, you may have a function `m1_simulate_model.m` that calls two functions within it called 
```
results = solve_model(data, param)
play_results(results)
```

In this example, the functions solve_model.m and play_results.m should be stored in /depends/.

