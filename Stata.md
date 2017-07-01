## Functional vs Linear Format

Always use the functional format (see [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#functional-vs-linear-format))

## Define relative paths at the beginning of a script

As noted in [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#define-path-locations-at-the-top-of-a-script) you should define relative paths at the top of a script. So for example, we might have 

```
*
* 1_ReadRawData.do: This script reads in raw employment data, merges with spatial data 
*                   and saves it
*

** Define globals
global raw_dir "../../../../raw"
global GIS_dir "../../../../GIS"
global emp_dir "../../../../raw/EC/"

prog main
    read_employment_data
    read_spatial_data
    combine_and_clean
    save_output
end

prog read_employment_data
   import delimited using "$emp_dir/SECC/Maharashtra.csv", clear
end

prog read_spatial_data

end

prog combine_and_clean

end

prog save_output

end

* EXECUTE
main
```

## Commenting

The use of functional writing obviates the need for much commenting, but it may still be helpful in a longer function. 

You can use double asterisks `**` and single asterisks `*` if you have many comments in a script to denote precedence.

You can also comment including numbers to make things even clearer in a longer function, for example

```
prog merge_spatial_characteristics
    ** (1) Read in raw data for merge, save in /temp/
    ...
    ** (2) Merge, and keep _m==3 observations
    ...
    ** (3) Save output
end
```

In short scripts (such as this example) it may not be necessary to comment (in particular, to comment using numbers), but you will often encounter settings where this increases clarity.