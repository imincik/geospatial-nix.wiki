# Try more things

## Try example CLI shell environment

* Enter shell environment containing Python environment and basic geospatial CLI tools
```
nix develop github:imincik/geonix#cli
```

* Try Python environment
```
[geonix] > python -c "import fiona; print(fiona.supported_drivers)"

{'DXF': 'rw', 'CSV': 'raw', 'OpenFileGDB': 'r', 'ESRIJSON': 'r', ... }
```

* Try GDAL
```
[geonix] > gdalinfo --version

GDAL 3.6.1, released 2022/12/14
```

* Try PDAL
```
[geonix] > pdal --version

pdal 2.5.0 (git-version: Release)
```

* Exit shell environment
```
exit
```
