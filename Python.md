## Functional vs Linear Format

Wherever possible, use the functional format (see [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#functional-vs-linear-format)). The only main exception will be in Python code for use in ArcMap, where we allow for linear programming since code is often entered manually in the Python console within ArcMap for trial and error to explore output as it is produced. More on this below.

## Saving inputs as locals

Always store inputs to functions as local variables rather than writing them out in full. See the example on [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#save-long-strings-as-variables).

## Modules

Python allows you to run scripts starting with a number (example: `2a_save_text_2002.py`) from the command line. However, importing scripts or functions of scripts that start with a number is a headache. If you need to import a numbered script, it is better to prefix its name with the letter `p` (e.g. `depends/p2_save_text.py` instead of `depends/2_save_text.py` leading to the import command `from depends.p2_save_text import save_text`).


# Python and ArcMap

## Programming format

When using Python in ArcMap, it is often useful to use the console in ArcMap since this allows you to enter commands and explore the output as it is produced. This tends to speed us debugging.

In this format, it may be easier to use the linear format since code can be copy and pasted in from a Python script (e.g. open in Sublime Text). However, in this case it becomes extra important to adhere to the principles we've laid out in [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles) to make sure the program remains clear. In particular:

- Keep the program short, split into multiple scripts if it exceeds 200 lines
- Add double returns between blocks of code
- Include extra commenting to make code blocks immediately distinct
- Keep each code block as short as possible, split into many well-commented blocks if necessary (see e.g. below).

## Commenting in linear programs

Make sure to add clear comments making it clear what each code block does. For example, 

```
#
# (1) Read firm directory
#
...

#
# (2) Join coordinates to pixel map
#
...

#
# (3) Save output
#
...
```

This helps clarify what each part of the script is doing.

## Saving inputs as locals

For general example, see [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#save-long-strings-as-variables). However it's worth reiterating with an Arcpy-specific example here, because much Arcpy code contains lots of long strings as inputs.

For example, consider the code block

```
#
## (2) Merge EC 5 points with wards
#

# (i) Load points
gdbDir = '/GIS/EC/working_gdbs/'
gdbName = 'firms_to_ward'
gdbPath = gdbDir + gdbName + '.gdb'
firm_table = '/cleaning/ec/output/final_after_changes/ec5_geolocated.csv'
in_x_field = 'lon'
in_y_field = 'lat'
out_layer = 'firm_locations'
saved_layer = gdbPath + '/firm_locations_5'
if arcpy.Exists(out_layer):
	arcpy.Delete_management(out_layer)
arcpy.MakeXYEventLayer_management(firm_table, in_x_field, in_y_field, out_layer)
if arcpy.Exists(saved_layer):
	arcpy.Delete_management(saved_layer)
arcpy.CopyFeatures_management(out_layer, saved_layer)
```

This is easy to read, since each input to the functions are short and have intuitive names that tell the reader what each part is. Compare this to the alternative of 

```
if arcpy.Exists('firm_locations'):
	arcpy.Delete_management('firm_locations')
arcpy.MakeXYEventLayer_management('/cleaning/ec/output/final_after_changes/ec5_geolocated.csv', 'lon', 'lat',           
                                  'firm_locations')
if arcpy.Exists('/GIS/EC/working_gdbs/firms_to_ward.gdb/firm_locations_5'):
	arcpy.Delete_management('/GIS/EC/working_gdbs/firms_to_ward.gdb/firm_locations_5')
arcpy.CopyFeatures_management('firm_locations', '/GIS/EC/working_gdbs/firms_to_ward.gdb/firm_locations_5')
```

The first option is a lot clearer.

Note that you can also change the cwd in Arcpy using `arcpy.env.workspace` e.g.

```
import arcpy, os
arcpy.env.workspace = "X:\\Data\\Colombia\\Map\\MR_0615.gdb\\HistoricalMaps_Project"
```

## Using loops instead of functions to reduce redundancy

While the advantage of working with linear programming in Arcpy is that it allows you to copy and paste code into the console to explore and debug what's happening in real time, one disadvantage is that it introduces the opportunity for redundancy.

For example, suppose we're trying to compute the distance between firms in two datasets (EC 5 and EC 6) and some spatial feature classes (such as roads and the CBD):

```
#
## (1) Distance from EC 5 establishments to roads
#
in_features    = 'firms_ec5_proj'
near_features  = 'OSM_roads_proj'
fields_to_save = ['firm_id','NEAR_DIST']
outfile        = '../output/near/firms_ec5_roads.txt'
try:
    os.remove(outfile)
except OSError:
    pass
arcpy.Near_analysis(in_features, near_features, "", "NO_LOCATION", "NO_ANGLE", "PLANAR")
arcpy.ExportXYv_stats(in_features, fields_to_save, "COMMA", outfile, "ADD_FIELD_NAMES")

#
## (2) Distance from EC 5 establishments to CBD
#
in_features    = 'firms_ec5_proj'
near_features  = 'CBD_proj'
fields_to_save = ['firm_id','NEAR_DIST']
outfile        = '../output/near/firms_ec5_CBD.txt'
try:
    os.remove(outfile)
except OSError:
    pass
arcpy.Near_analysis(in_features, near_features, "", "NO_LOCATION", "NO_ANGLE", "PLANAR")
arcpy.ExportXYv_stats(in_features, fields_to_save, "COMMA", outfile, "ADD_FIELD_NAMES")

#
## (3) Distance from EC 6 establishments to roads
#
in_features    = 'firms_ec6_proj'
near_features  = 'OSM_roads_proj'
fields_to_save = ['firm_id','NEAR_DIST']
outfile        = '../output/near/firms_ec6_roads.txt'
try:
    os.remove(outfile)
except OSError:
    pass
arcpy.Near_analysis(in_features, near_features, "", "NO_LOCATION", "NO_ANGLE", "PLANAR")
arcpy.ExportXYv_stats(in_features, fields_to_save, "COMMA", outfile, "ADD_FIELD_NAMES")

#
## (4) Distance from EC 6 establishments to roads
#
in_features    = 'firms_ec6_proj'
near_features  = 'CBD_proj'
fields_to_save = ['firm_id','NEAR_DIST']
outfile        = '../output/near/firms_ec6_cbd.txt'
try:
    os.remove(outfile)
except OSError:
    pass
arcpy.Near_analysis(in_features, near_features, "", "NO_LOCATION", "NO_ANGLE", "PLANAR")
arcpy.ExportXYv_stats(in_features, fields_to_save, "COMMA", outfile, "ADD_FIELD_NAMES")

```

Essentially the same operation is repeated 4 times. We can factorize this code to operate through a loop in exactly the same way we would do in a normal python script:

```
#
## (1) Distance from EC 5 and 6 establishments to CBD and roads
#

# (i) Define lists to loop through and other settings
in_feature_list    = ['firms_ec5_proj','firms_ec6_proj']
near_feature_list  = ['OSM_roads','CBD']
fields_to_save = ['firm_id','NEAR_DIST']

# (ii) Now run loop to compute distance for each combination of datasets
for in_feature_name in in_feature_list:
    for near_feature_name in near_feature_list:
        # Define settings
        in_feature   = 'firms_' + in_feature_name + '_proj'
        near_feature = near_feature_name + '_proj'
        outfile      = '../output/near/firms_' + in_feature_name + '_' + near_feature_name + '.txt'
        
        # Run near analysis and save
        try:
            os.remove(outfile)
        except OSError:
            pass
        arcpy.Near_analysis(in_features, near_features, "", "NO_LOCATION", "NO_ANGLE", "PLANAR")
        arcpy.ExportXYv_stats(in_features, fields_to_save, "COMMA", outfile, "ADD_FIELD_NAMES")


```

This is much more efficient, and easier to read.