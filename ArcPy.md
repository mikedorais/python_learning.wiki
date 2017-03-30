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