## Use relative paths

Always use relative paths so that scripts can run across team members' machines. Where possible use forward slashes `/` since this are compatible across *nix and windows.

A relative path locates a file from the perspective of 1) the directory in which a script is located or 2) the directory you cloned the `slums-india` repository into.

For example, from the perspective of the directory you cloned `slums-india` into:

```
GIS/EC/output/gridcity_blocks_ec_totals.csv
```


## Do not use absolute paths

Absolute paths locate files so that they can be found from anywhere on *your* computer. However, they will not work on anyone else's computer. For example:

```
C:/slums-india/GIS/EC/output
```

