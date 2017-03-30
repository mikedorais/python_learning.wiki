ArcPy Notes
===========

[ArcGIS Pro ArcPy Reference](https://pro.arcgis.com/en/pro-app/arcpy/main/arcgis-pro-arcpy-reference.htm)

Running Python
From a command prompt

To start Python from a command prompt, type the following:

"%PROGRAMFILES%\ArcGIS\Pro\bin\Python\Scripts\propy"

Note:

All paths shown assume a per machine (all users) installation of ArcGIS Pro. If ArcGIS Pro has been installed for the current user, substitute %LOCALAPPDATA% for %PROGRAMFILES%.

To run a Python script from a command prompt (arguments can be added following the .py file), type the following:

"C:\Program Files\ArcGIS\Pro\bin\Python\Scripts\propy" myscript.py

Start the ArcGIS Pro Python 3 conda environment:

"%PROGRAMFILES%\ArcGIS\Pro\bin\Python\Scripts\proenv"

Since I have put proenvin my path if I want to run from Visual Studio Code all I do is type:
```console
> proenv
> code .
```
Then it works fine to do the repl.
TBD: If I can debug in code.


arcpy submodules

Find out the submodules in arcpy by:
```python
import types
for key, obj in arcpy.__dict__.items():
    if type(obj) is types.ModuleType:
        print(key)

management
edit
pdfdocument
md
arcobjectconversion
analysis
_chart
_management
_renderer
utils
wmx
arcpy
geometries
imp
warnings
sys
da
sfa
cartography
winreg
conversion
os
mp
lr
_na
stpm
glob
geocoding
_wmx
_mp
locref
_symbology
arcobjects
_base
server
ga
_graph
sa
reviewer
geoprocessing
time
numpy
ddd
toolbox
ra
stats
na
mixins
geoanalytics
_ga
```

# [Data Access Module](https://pro.arcgis.com/en/pro-app/arcpy/data-access/what-is-the-data-access-module-.htm)
arcpy.da

## SearchCursor
SearchCursor(in_table, field_names, {where_clause}, {spatial_reference}, {explode_to_points}, {sql_clause})

```python
with arcpy.da.SearchCursor(in_table=layerTableOrView, field_names=['SHAPE@', 'fieldName']) as cursor:
    for row in cursor:
        field1 = row[0]
```
Note that field names are often in the form tablename.fieldname, especially for RecordSet and table view with joined fields.

Special fields:
* SHAPE@XY —A tuple of the feature's centroid x,y coordinates.
* SHAPE@TRUECENTROID —A tuple of the feature's true centroid x,y coordinates.
* SHAPE@X —A double of the feature's x-coordinate.
* SHAPE@Y —A double of the feature's y-coordinate.
* SHAPE@Z —A double of the feature's z-coordinate.
* SHAPE@M —A double of the feature's m-value.
* SHAPE@JSON — The esri JSON string representing the geometry.
* SHAPE@WKB —The well-known binary (WKB) representation for OGC geometry. It provides a portable representation of a geometry value as a contiguous stream of bytes.
* SHAPE@WKT —The well-known text (WKT) representation for OGC geometry. It provides a portable representation of a geometry value as a text string.
* SHAPE@ —A geometry object for the feature.
* SHAPE@AREA —A double of the feature's area.
* SHAPE@LENGTH —A double of the feature's length.
* OID@ —The value of the ObjectID field.

