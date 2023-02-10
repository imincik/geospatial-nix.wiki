# Packages

For a list of Geonix maintained packages see [pkgs directory](../tree/master/pkgs/).


# Container images

* **geonix-base-image**: general purpose Nix image
* **geonix-postgresql-image**: PostgreSQL image
* **geonix-python-image**: Python image

_NOTE: PostgreSQL and Python container images are built for development or
demonstration purposes. They are configured with very relaxed or no
authentication policies._

Geonix (Nix) images are assembled in very unique way from packages and
configurations built in `/nix/store` directory.

### Commands

* Build image from default Geonix configuration
```
nix build github:imincik/geonix#<IMAGE-NAME>
```

* Build image from local project
```
nix build .#<IMAGE-NAME>
```

# Shell environments

Geonix shell environments are providing working environments for projects. They
can be configured completely by hand using standard Nix function (for example
`mkShellNoCC`) or using pre-built Geonix mkShell functions.

Shell environments can provide access to selected Geonix or Nixpkgs packages,
can contain shell hooks or can run services.

### mkShell functions

Geonix `mkShell` functions are used to build out-of-box working shell
environments.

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

Example of two shells configured in `flake.nix` file.

1. `postgresql` shell is created using `mkPostgresqlShell` function and
will automatically start PostgreSQL 12 database.

2. `cli` shell is created using `mkDevShell` function contains GDAL package.

```nix
devShells = {

  # PostgreSQL shell
  postgresql = geonix.lib.mkPostgresqlShell {
    inherit pkgs;
    version = "postgresql_12";
    initdbArgs = [ "--locale=C" "--encoding=UTF8" ];
    extraPackages = [ pkgs.nixpkgs.postgresql_12.pkgs.pgrouting ];
  };

  # CLI shell
  cli = geonix.lib.mkDevShell {
    inherit pkgs;
    packages = [ pkgs.geonix.gdal ];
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
nix develop .#<ENVIRONMENT-NAME>
```
