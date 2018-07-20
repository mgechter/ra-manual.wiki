#  Large files

## Problem
When creating /output/ files, larger than 50MBs, they cannot be committed to Github. In order for the downstream users to be able to use these large files without reproducing them locally, we share these large files using the following Box directory: /Indian Slums/large_files/. 

## Creating and Using Large Files

### Structure of the Large Files Directory
Structure of the Large Files Directory, /Indian Slums/large_files/, should mirror that of the Github directory. For example, the file "/slums-india/GIS/city_blocks/output/basic_char/distance_table.csv", which is a large file and could not be committed to Github, should be stored in the Box folder as: "/Indian Slums/large_files/GIS/city_blocks/output/basic_char/distance_table.csv".

### Producing the Large Files  
Copying to the Large Files Directory should be done from within the code to ensure that we always have up-to-date files in the Large files directory. The readme file of the directory, producing large files should explicitly indicate the list of large files and where they can be found.

### Syncing the Large Files
The producers and users of the Large files will have to download the desktop app Box Drive and set it up so that the large files are synced automatically.

### Sourcing the large files
Sourcing should explicitly be done from the Large Files directory in order for all the team members to be able to run the code.