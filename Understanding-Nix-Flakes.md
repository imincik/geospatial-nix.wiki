# Understanding Nix Flakes

## Very basic Flake schema

```
A. inputs
  |
  -- configuration: list of enabled binary caches, bash prompt configuration, ...
  |
  -- inputs: list of Flake dependencies (nixpkgs, other Flakes)
```

```
B. outputs
  |
  -- packages: list of packages or container images provided by Flake
  |
  -- apps: list of applications built on top of packages
  |
  -- devShells: list of pre-configured development environments
  |
  -- templates: list of templates provided by Flake
```

### Flake example

Following Flake example provides shell environment for Linux and Darwin (macOS)
containing two packages. Inputs section contains some useful configuration.

```nix
{
  ### Inputs
  description = "Simple flake";

  # Use binary packages pre-built by Geonix (Geonix binary cache)
  nixConfig.extra-substituters = [ "https://geonix.cachix.org" ];
  nixConfig.extra-trusted-public-keys = [ "geonix.cachix.org-1:iyhIXkDLYLXbMhL3X3qOLBtRF8HEyAbhPXjjPeYsCl0=" ];

  # Set nice bash prompt
  nixConfig.bash-prompt = "\\[\\033[1m\\][geonix]\\[\\033\[m\\]\\040\\w >\\040";

  # Add Geonix and Nixpkgs as inputs
  inputs.geonix.url = "github:imincik/geonix";
  inputs.nixpkgs.follows = "geonix/nixpkgs";

  # Add input containing some useful functions
  inputs.utils.url = "github:numtide/flake-utils";


  ### Outputs
  outputs = { self, nixpkgs, geonix, utils }:

    # Provide outputs for linux and darwin systems
    utils.lib.eachSystem [ "x86_64-linux" "x86_64-darwin" ] (system:
      let

        # Get packages
        pkgs = geonix.lib.getPackages {
          inherit system nixpkgs geonix;
        };

      in
      {

        # Shell environments
        devShells = {

          # Add default shell environment containing GDAL package from Geonix
          # and sl package from Nixpkgs
          default = pkgs.nixpkgs.mkShellNoCC {

            packages = [
              pkgs.geonix.gdal
              pkgs.nixpkgs.sl
            ];

          };
        };

      });
}
```

* Enter shell environment
```
nix develop

[geonix] > gdalinfo --version

GDAL 3.6.1, released 2022/12/14


[geonix] > sl  # try by yourself :)

...
```


## Flake commands

* **nix flake init** - create new Flake. If used with `--template`, Flake is
  created from template provided by other Flake.

* **nix develop** - enter selected development environment. This command
  also automatically builds all required packages.

* **nix build** - build package from source code if it's not present in
  local `/nix/store` directory or in any of configured binary caches.

* **nix run** - run selected application from Flake.

IMPORTANT NOTE: all files used with Flake must be added in to Git first.
Otherwise Flake is not able to see them and will throw
`No such file or directory` error message !

For in more detailed Nix and Nix Flakes documentation see
[Zero to Nix](https://zero-to-nix.com/).
