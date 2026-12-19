# bbpb-flake

A Nix flake that provides [bbpb](https://pypi.org/project/bbpb/), the `blackboxprotobuf` library for working with protobuf messages without a protobuf type definition, built from the project's PyPI source distribution.

## Outputs

- `packages.<system>.bbpb` — the bbpb package. The importable module is `blackboxprotobuf`; `bin/bbpb` is the command-line decoder and `meta.mainProgram` is `bbpb`.
- `packages.<system>.default` — the same derivation.
- `packages.<system>.update-version`, `packages.<system>.update-branches` — maintenance outputs that move the pin.
- `checks.<system>.formatting`, `formatter` — this repository's own files.

## Consuming

```nix
# flake inputs
inputs.bbpb = {
  url = "github:jgus-org/bbpb-flake";
  inputs.nixpkgs.follows = "nixpkgs";
};

# then, as a member of a python environment
inputs.bbpb.packages.${system}.bbpb
```

Following `nixpkgs` puts bbpb in the same interpreter's package set as other Python code. Upstream declares `requires-python >= 3.8, < 4.0`; a consumer must ensure its default Python satisfies that requirement.

## Build hosts

`aarch64-darwin`, `aarch64-linux` and `x86_64-linux`.

The package tracks PyPI releases without patches.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
