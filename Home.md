# Geonix - a cross-platform geospatial packages distribution and development environment

## Features

* Latest geospatial software packages for all Linux distributions, Mac and
  Windows WSL2
* Easy custom re-builds with patches, builds from PRs or custom build
  configurations
* Developer friendly container images based on latest or customized software
* Isolated and reproducible development environments per
  product/project/branch/commit
* Container images output for your applications


**WARNING: this project is safe to run for testing, but things are in active
development. Incompatible changes without any notice can occur at any time !**


## Rationale and goals

Geospatial software environment is a complex system of software packages, tools
and libraries built to work together. For example [GDAL](https://gdal.org/),
[PROJ](https://proj.org/) or [GEOS](https://libgeos.org/) libraries are core
components of most of the free (and many non-free) geospatial tools, desktop
applications or database systems. Change of such core library has immediate
impact on all depending software. On traditional systems, it is very difficult
to update them without breaking whole environment.

Various components of this environment are usually coming from different sources
and in different versions depending on platform (Linux, Mac or Windows),
platform version (or Linux distribution and its version) and other additional
sources such as different Linux users repositories (PPAs, AURs, ...), Mac
Homebrew, OSGeo4W, Python PyPi, and many others.

And to make it even worse, different projects usually have different, very often
conflicting software requirements and some of them depend on customized packages.

The primary goal of Geonix project is to bring cross-platform, consistent,
declarative, reproducible and up-to-date geospatial environment for geospatial
software developers, data analysts, scientists and end users which allows to
build and run software in isolated environments as needed by particular use case
without breaking other things.


## About Nix

[Nix](https://nixos.org/) is the most advanced and unique package manager.
[Nix packages (nixpkgs)](https://github.com/NixOS/nixpkgs) is the largest collection
of up-to-date free software in the world
(see [repology comparison](https://repology.org/repositories/graphs)).

Nix runs on Linux, Mac and inside of Windows WSL with very minimal interference
with host system software and configuration.

Beside the installation of Nix package manager itself, installation of any Nix
package or project environment doesn't have any impact on the host system or
other environments. Everything what Nix installs is stored in the `/nix/store`
directory. All `/nix/store` content is stored under uniquely bit-to-bit
reproducible cryptographic hash and is shared across whole Nix system for all
components requiring that exact content.

TODO: add information how Nix software is provided to the user

Nix ecosystem offers many very unique ideas and tools which are not found
anywhere else in IT industry.


## About Geonix

Geonix is built on top of Nix, Nix packages (nixpkgs) and unique tooling provided
by this ecosystem.

Geonix is providing latest versions of the core geospatial libraries such as
GDAL, GEOS, PDAL or PROJ, growing selection of Python libraries, desktop
software like QGIS and PostgreSQL/PostGIS database system, everything always
consistently built together.

For development purposes, Geonix provides OCI compatible container images which
are always consistently built with currently used version of the environment.

Using the new Nix feature called Flakes, Geonix provides very easy way to build
isolated geospatial software environments (think about it as a Python
virtualenv, but containing all software above operating system kernel which is
required to build, test, run and package the project) which are bit-to-bit (or
bug-to-bug) reproducible on other machines using the same platform.

Whole Nix Flake environment (all software coming from nixpkgs, Geonix or other
Flakes) is pinned to the exact Git commit revision using lock file and can be
updated only when required.

New Flake projects can be started from templates and built applications can be
packaged as OCI compatible container images or can be launched directly from
source code repository (for example from GitHub).

Nix provides strong dependencies management. In case of any package changes in
the environment, Nix guarantees that all package reverse dependencies will be
automatically rebuilt. For example in case of GDAL version update or even after
any build configuration change, all reverse dependencies (like QGIS or Fiona)
are automatically rebuilt.

Nix packages are built from source code, but most of binaries are already
available either via official Nixpkgs binary cache (https://cache.nixos.org) or
Geonix binary cache (https://geonix.cachix.org).

Such environments makes software development, distribution, deployment and bug
fixing much more reliable and easier and can significantly lower the time needed
for a new developer to pick up a new project or lower the time needed to get on
speed when returning to the project after longer time period.


## Packages

For a list of Geonix maintained packages see [pkgs directory](pkgs/).


## Container images

For a list of Geonix built container images see [imgs directory](imgs/).

_NOTE: PostgreSQL and Python container images are built for development or
demonstration purposes. They are configured with very relaxed or no
authentication policies._


## Templates

Geonix provides templates for quick and easy start of geospatial projects on top
of Geonix environment.

Current list of templates:

* [workspace](templates/workspace):
  geospatial workspace containing CLI tool, applications and
  PostgreSQL/PostGIS database

* [python-web-app](templates/python-web-app):
  example Python web application

See README file in template directory for instructions how to initialize a new
project from template and how to use it.


## mkShell functions

Geonix `mkShell` functions are used to build out-of-box working shell
environments.

* **mkPostgresqlShell:** PostgreSQL/PostGIS database with extensions
* **mkPsqlShell:** PostgreSQL CLI client tools
* **mkPgAdminShell:** pgAdmin web interface for PostgreSQL

