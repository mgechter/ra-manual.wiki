#  Large files

## Problem
Github cannot store /output/ files larger than 50MBs. In order for the downstream users to be able to use these large files without reproducing them locally, we share these large files using the following Box directory: /Indian Slums/large_files/. 

## Creating and Using Large Files

### Structure of the Large Files Directory
Structure of the Large Files Directory, /Indian Slums/large_files/, should mirror that of the Github directory. For example, the file "/slums-india/GIS/city_blocks/output/basic_char/distance_table.csv", which is a large file and cannot be committed to Github, should be stored in the Box folder as: "/Indian Slums/large_files/GIS/city_blocks/output/basic_char/distance_table.csv".

### Producing the Large Files  
Copying to the Large Files Directory should be done from within the code to ensure that we always have up-to-date files in the Large Files directory. 

When producing or using large files, we specify large files and Github directories at the beginning of the code and then construct all the manipulations in the code relative to these paths.

Code example for Python for user "ndogh" is:

```
if getpass.getuser()=='ndogh':
    working_dir = 'C:/Users/ndogh/Documents/slums-india'
    box_dir='C:/Users/ndogh/Box/Indian Slums/large_files'
```


Code example for Stata for user "ndogh" is:

```
if "`c(username)'"=="ndogh" {
	cd "C:/Users/ndogh/Documents/slums-india/cleaning/spatial_characteristics/code"
	global large_files_dir "C:/Users/ndogh/Box/Indian Slums/large_files"
                               }
```

The readme file of the directory, producing large files should explicitly indicate the list of large files and where they can be found.

### Syncing the Large Files
The producers and users of the Large files will have to download the desktop app Box Drive and set it up so that the large files are synced automatically.

### Sourcing the large files
Sourcing should explicitly be done from the Large Files directory in order for all the team members to be able to run the code.