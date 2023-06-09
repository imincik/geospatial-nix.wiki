# Quickstart

## Install and configure Nix

* Install Nix on Linux, macOS or Windows
```
sh <(curl -L https://nixos.org/nix/install) --daemon
```

* Enable new Nix command interface and Nix Flakes
```
echo "experimental-features = nix-command flakes" | sudo tee -a /etc/nix/nix.conf
```

* Add current user to Nix trusted users group
```
echo "trusted-users = $USER" | sudo tee -a /etc/nix/nix.conf
```

* Restart Nix daemon

on Linux
```
sudo systemctl restart nix-daemon.service
```

on macOS
```
sudo launchctl stop org.nixos.nix-daemon
sudo launchctl start org.nixos.nix-daemon
```

_To uninstall Nix, see
[Uninstall Nix](https://nixos.org/manual/nix/stable/installation/installing-binary.html#uninstalling) ._


## Explore Geonix Flake content

* Explore Geonix Flake content
```
nix flake show github:imincik/geonix
```


## Try running applications without installation

* Launch latest stable QGIS version
```
nix run github:imincik/geonix#qgis
```

* Launch QGIS LTR version
```
nix run github:imincik/geonix#qgis-ltr
```

_NOTE: QGIS is currently available only for Linux._


## Install applications permanently

* Install latest stable QGIS version
```
nix profile install github:imincik/geonix#qgis
```

* Install QGIS LTR version
```
nix profile install github:imincik/geonix#qgis-ltr
```

_NOTE: QGIS is currently available only for Linux._


## Create a new project from scratch

* Initialize new Geonix project
```
mkdir my-project
cd my-project

git init

nix run github:imincik/geonix#geonixcli -- init

git add flake.nix geonix.nix
```

* Enter interactive development shell
```
nix develop

[geonix] > gdalinfo --version

GDAL 3.6.1, released 2022/12/14
```

* Launch Postgresql service shell
```
nix develop .#postgresql

...

15:32:31 postgres.1 | 2023-03-06 15:32:31.799 CET [372720] LOG:  database system is ready to accept connections

```


## Create a new project from template

Geonix provides templates for quick and easy start of geospatial projects on top
of Geonix environment.

List of templates:

* [simple](templates/simple):
  general purpose geospatial workspace with simplified configuration interface
  containing CLI tools, applications and PostgreSQL/PostGIS database.
  Start with this template.

* [python-web-app](templates/python-web-app):
  example Python web application.

* [workspace](templates/workspace):
  general purpose geospatial workspace containing CLI tools, applications and
  PostgreSQL/PostGIS database.

A new project can be initialized in new or already existing Git-initialized
directory using following command:

```
nix flake init --accept-flake-config --template github:imincik/geonix#<TEMPLATE>
```

* Initiate new project from `simple` template
```
mkdir my-project
cd my-project

git init

nix flake init --accept-flake-config --template github:imincik/geonix#simple

nix flake lock
git add *
```

Usage instructions are provided by `README.md` file created by template.
