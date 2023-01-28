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

Flake can use all outputs provided by input Flakes to build it's own outputs.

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
