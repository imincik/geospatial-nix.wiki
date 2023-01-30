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

* **mkPostgresqlShell**: PostgreSQL/PostGIS database with extensions
* **mkPsqlShell**: PostgreSQL CLI client tools
* **mkPgAdminShell**: pgAdmin web interface for PostgreSQL

### Commands

* Enter default local shell environment
```
nix develop
```

* Enter local shell environment using name
```
nix develop .#<ENVIRONMENT-NAME>
```
