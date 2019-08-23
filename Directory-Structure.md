## General structure

Each new directory should have the following contents

```
/code/
/output/
/supp/
/temp/
readme.txt
```

The /temp/ directory is not checked in to Github; this is where you should store anything you want to save during your work in the directory but is not a final output of the code. To ensure nothing in the directory is checked in, when you create /temp/, put a `.gitignore` file inside it with the text:

```
*
```

If either /code/ or /output/ are empty, please make sure these are committed by adding a `.gitignore` file inside it with the text:

```
*
!.gitignore
```

In cases where there are dependent functions, e.g. in Matlab, these should be stored in /code/depends/. It's perfectly fine to make multiple subdirectories in /depends/ if it makes things clearer.

Folder names should not include spaces since this may create difficulties when coding. Use underscore, "_", when needed.

## Readme
The readme.txt should contain (i) a description section that provides a heuristic description of what a directory does and what are its outputs and (ii) a notes section that provides a list of the files contained and a brief one sentence or less description. If there are many files and the program names in /code/ and sub-folder names in /output/ are immediately understandable, the notes section can be shortened or omitted.

A (fairly detailed) example:

```
DESCRIPTION
====================================================================
This directory runs employment and firm count regressions using the

1)city blocks as units of observation. 
2)election wards as units of observation.
3)RR subzones as units of observation.

This is the final step in the 

Employment regressions pipeline:
--------------------------------
/GIS/EC/; /GIS/city_blocks/; /GIS/Ready_Reckoner/; /GIS/Election_Wards/;
==>
/cleaning/spatial_characteristics/
==>
/cleaning/ec/2_ec_microdata/
==>
/analysis/ec_regressions/

NOTES
====================================================================
/code/1_employment_regressions_city_blocks.do: 
		Goal: Run employment regressions, using city blocks geography.	
		Source: /cleaning/ec/2_ec_microdata/output/
		Output: log files and tex tables are stored in /output/	
			
/code/2_employment_regressions_election_wards.do: 
		Goal: Run employment regressions, using election wards geography.		
		Source: /cleaning/ec/2_ec_microdata/output/
		Output: log files and tex tables are stored in /output/	
		
/code/3_employment_regressions_RR_subzones.do: 
		Goal: Run employment regressions, using RR subzones geography.		
		Source: /cleaning/ec/2_ec_microdata/output/
		Output: log files and tex tables are stored in /output/
```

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

## Contents of /supp/
Anything that is not /code/ or /output/ should be placed in /supp/. For example, you might digitize some GIS data in Google Earth by hand that's saved in a kml file.

## Contents of /code/
In some work you will have submit scripts to submit to computing clusters. These should go in /code/submit. A brief summary should be included in the readme to explain how to use those scripts to submit jobs.

## Directory trees
Use as many folders within /output/ and /supp/ so as to make its contents immediately readable. For example, suppose a project involves locating manufacturing plants and computing some statistics of where they're located across space and the total number of output files is 60. If all are placed in /output/ that makes it very difficult to the reader to quickly scan the directory and understand at a glance what's produced. Instead, if /output/ contains two folders called /location_shapefiles/ and /factory_summary_stats/, it's immediate at a glance what's being produced. 

## File naming

In most languages, scripts can be saved with a number at the beginning (e.g. Stata, Python with [a caveat for modules](Python#modules)). You should save files with number prefixes in the order they should be run. For example, a cleaning directory might contain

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

In this example, the functions solve_model.m and play_results.m should be stored in /code/depends/. Anything other than dependent code should be placed in /supp/.