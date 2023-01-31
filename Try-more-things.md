# Try more things

## Try example CLI shell environment

* Enter shell environment containing Python environment and basic geospatial CLI tools
```
nix develop github:imincik/geonix#cli
```

* Try example Python shell environment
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

## Try Geonix base container image

* Build container image
```
nix build github:imincik/geonix#geonix-base-image
```

* Load image to Docker
```
docker load < ./result
```

* Run basic container
```
docker run --rm -it geonix-base
```

## Try Python container image

* Build container image
```
nix build github:imincik/geonix#geonix-python-image
```

* Load image to Docker
```
docker load < ./result
```

* Run container
```
docker run --rm -u "$(id -u):$(id -g)" geonix-python -c "import fiona; print(fiona.supported_drivers)"
```

## Try PostgreSQL/PostGIS container image

* Build container image
```
nix build github:imincik/geonix#geonix-postgresql-image
```

* Load image to Docker
```
docker load < ./result
```

* Run container
```
docker run --rm -u "$(id -u):$(id -g)" -v "$(pwd):/data" -p 15432:5432 geonix-postgresql
```

_NOTE: for reproducibility reasons, creation time of all container images is
always set to one second past the UNIX Epoch which is January 1st, 1970. Don't
be surprised if you see image created more than 50 years ago in your system._

