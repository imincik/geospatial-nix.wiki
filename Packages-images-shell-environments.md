# Packages

For a list of Geonix maintained packages see [pkgs directory](../tree/master/pkgs/).


# Shell environments

Geonix shell environments are providing working environments for projects. They
are built using Geonix `mkShell` functions and can provide interactive
environments or run services.

### mkShell functions

#### Interactive shells

* [mkDevShell](https://github.com/imincik/geonix/blob/master/lib/dev-shell.nix):
  Basic development shell

* [mkPythonDevShell](https://github.com/imincik/geonix/blob/master/lib/python-shell.nix):
  Python development shell with Poetry package manager

* [mkPostgresqlClientShell](https://github.com/imincik/geonix/blob/master/lib/postgresql-client-shell.nix):
  PostgreSQL CLI client tools

#### Service shells

* [mkPostgresqlShell](https://github.com/imincik/geonix/blob/master/lib/postgresql-shell.nix):
  PostgreSQL/PostGIS database with extensions

* [mkPgAdminShell](https://github.com/imincik/geonix/blob/master/lib/pgadmin-shell.nix):
  pgAdmin web interface for PostgreSQL

#### Examples

Example of two shells configured via `geonix.nix` file.

1. `default` shell is created using `mkDevShell` function and contains GDAL
package.

2. `postgresql` shell is created using `mkPostgresqlShell` function and
will automatically start PostgreSQL 12 database with PostGIS and pgRouting
extensions installed.

```nix
# geonix.nix file

shells = {

  # CLI shell
  default = geonix.lib.mkDevShell {
    inherit pkgs;
    extraPackages = [ pkgs.geonix.gdal ];
  };

  # PostgreSQL shell
  postgresql = geonix.lib.mkPostgresqlShell {
    inherit pkgs;
    postgresqlVersion = "postgresql_12";
    initdbArgs = [ "--locale=C" "--encoding=UTF8" ];
    extraPostgresqlPackages = [ pkgs.nixpkgs.postgresql_12.pkgs.pgrouting ];
  };

};
```

### Commands

* Enter default local shell environment
```
nix develop
```

* Enter local shell environment using shell name
```
nix develop .#<SHELL-NAME>
```


# Containers

Geonix is providing set of `mkContainer` functions which can be used to build
OCI compatible container images.

### mkContainer functions

* [mkPostgresqlContainer](https://github.com/imincik/geonix/blob/master/lib/postgresql-container.nix):
  Create OCI compatible PostgreSQL container image

* [mkPythonContainer](https://github.com/imincik/geonix/blob/master/lib/python-container.nix):
  Create OCI compatible Python container image

#### Examples

Example of two containers configured via `geonix.nix` file.

1. `postgresql` container image is created by `mkPostgresqlContainer` function and
   contains `mydb` database with PostGIS extension enabled.

2. `python` container image is created by `mkPythonContainer` function and
   contains Python environment with `fiona` package and GDAL CLI.

```nix
# geonix.nix file

packages = {

  # PostgreSQL container image
  postgresql = geonix.lib.mkPostgresqlContainer {
    inherit pkgs;

    name = "postgresql";
    initDatabase = "mydb";
  };

  # Python container image
  python = geonix.lib.mkPythonContainer {
    inherit pkgs;

    name = "python";

    pythonVersion = "python3";
    extraPythonPackages = [ pkgs.geonix.python3-fiona" ];
    extraPackages = [ pkgs.geonix.gdal ];
  };
};
```

### Commands

* Build container image
```
nix build .#<CONTATINER-NAME>
```

* Build example container image and add it to Docker
```
nix build .#python
docker load < ./result
```

_NOTE: for reproducibility reasons, creation time of all container images is
always set to one second past the UNIX Epoch which is January 1st, 1970. Don't
be surprised if you see image created more than 50 years ago in your system._
