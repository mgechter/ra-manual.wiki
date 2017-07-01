## Functional vs Linear Format

Wherever possible, use the functional format (see [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#functional-vs-linear-format)). The only main exception will be in Python code for use in ArcMap, where we allow for linear programming since code is often entered manually in the Python console within ArcMap for trial and error to explore output as it is produced. More on this below.

## Saving inputs as locals

Always store inputs to functions as local variables rather than writing them out in full. See the example on [General Coding Principles](https://github.com/mgechter/ra-manual/wiki/General-Coding-Principles#save-long-strings-as-variables).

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