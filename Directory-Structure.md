## General structure

Each new directory should have the following contents

```
/code/
/output/
/temp/
readme.txt
```

The readme.txt should describe what the directory does, and what are the outputs.

The /temp/ directory is not checked in to Github; this is where you should store anything you want to save during your work in the directory but is not a final output of the code.

## File naming

In most languages, scripts can be saved with a number at the beginning (e.g. State, Python). You should save files with number prefixes in the order they should be run. For example, a cleaning directory might contain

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


