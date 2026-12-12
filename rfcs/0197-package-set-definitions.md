---
feature: nixpkgs package sets
start-date: 2026-01-24
author: quantenzitrone
co-authors: (find a buddy later to help out with the RFC)
shepherd-team: (names, to be nominated and accepted by RFC steering committee)
shepherd-leader: (name to be appointed by RFC steering committee)
related-issues: https://github.com/NixOS/nixpkgs/pull/482538 https://github.com/NixOS/nixpkgs-vet/pull/206
---

<!-- markdownlint-disable first-line-h1-->
<!-- markdownlint-disable single-h1-->
<!-- markdownlint-disable no-duplicate-heading-->
<!-- markdownlint-disable no-inline-html-->
<!-- markdownlint-disable link-image-reference-definitions -->
<!-- markdownlint-disable line-length-->

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL
NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/info/rfc2119/).

# Summary

[summary]: #summary

See [detailed design](#detailed-design) for details.

Top level package sets (e.g.`fishPlugins`, `python3Packages`)
get a new place in nixpkgs with a `by-name` directory,
their own `aliases` file and several other requirements.

Moved packages sets will have a common interface
and their `by-name` directories will be checked in CI
as well as eventually get `nixpkgs-merge-bot` merging.

Also see Proof-Of-Concept implementation in [nixpkgs/pull/482538](https://github.com/NixOS/nixpkgs/pull/482538).

# Motivation

[motivation]: #motivation

- get rid of the package categories as directories (decided in RFC 140 and 146)
- bring the benefits of by-name to package sets
  - merge bot maintainer merging
  - scaleability
  - isolation
  - vetting
- unify the interface for package sets

# Detailed design

[design]: #detailed-design

## What are package sets currently?

Attribute sets of packages, functions and other package sets.

Package sets are often largely auto generated:

- `emacsPackages` from ELPA, MELPA, NONGNU, ...
- `haskellPackages` from hackage
- `rPackages` from CRAN (Comprehensive R Archive Network)
- ...

Package sets often depend on the version of a base program, such as an interpreter or compiler:

- `{python3*,jupyter,...,mypy*}.pkgs` depends on python interpreter, which can be different versions
  and or implementations of python
- `haskell.packages.ghc*` depends on the version of the haskell compiler
- `emacs*.pkgs` depends on the emacs version
- `{sbcl*,clisp,ccl,...}.pkgs` depends on the version/implementation of common lisp
- `ocaml-ng.ocamlPackages*` depends on the version of the ocaml compiler
- ...

Package sets are sometimes nested:

- `emacsPackages.{melpa,elpa,nongnu}{,Devel}Packages`
- `ocamlPackages.janeStreet`
- `vscode-extensions.*` but that's a whole another mess
- `kdePackages.{gear,frameworks,plasma}`
- ...

## Which packages sets does this RFC handle?

This RFC only handles package sets that are top-level attribute sets. This means:

- `ocaml-ng.*` will have to move to the top-level
- `vscode-extensions` will be flattened
- ...

in order to get the benefits of the proposed structure. This is future work however.

## Design

### attribute name and value

Top level package sets _MUST_ have an attribute name that is lowerCamelCase.\
This intentionally does not comply with the package naming conventions
because package sets are not packages.

Top level package sets _MUST_ contain packages (derivations)
and _MAY_ contain anything
like functions, booleans, strings or even other small package sets.\
All non-packages _SHOULD_ be related to the package set.

### directory structure `pkgs/sets`

Top level package sets _SHOULD_ be moved to a new directory `pkgs/sets`. For example:

- `pkgs/sets/fishPlugins`
- `pkgs/sets/haskellPackages`
- `pkgs/sets/python3Packages`
- ...

This means package sets will have a "canonical name",
which will mostly also be the attribute name
with a few exceptions for versioned package sets that don't have a default version.
E.g. `nextcloud*Packages` would belong in `pkgs/sets/nextcloudPackages`,
but there is no `pkgs.nextcloudPackages`.

#### `pkgs/sets/<setname>/by-name` (OPTIONAL)

Package sets in `pkgs/sets` _MAY_ have a directory `pkgs/sets/<setname>/by-name`
which is a sharded directory structure for isolated package definitions
as defined by RFC 140.\
This sharded structure _MUST_ be checked in the CI by `nixpkgs-vet`
and will get the same benefits of `pkgs/by-name`
like merge bot maintainer merging, scaleability, isolation and vetting.\
The directory `by-name` is not mandatory because not all package sets
(e.g. completely generated package sets) have packages that fit into this structure.\
The directory `by-name` _MAY_ be empty,
but _MUST_ in that case, due to git restrictions,
have a marker file (e.g. a `README.md`) preventing the removal of the directory.
<details>
<summary>e.g.</summary>

```tree
pkgs/sets/fishPlugins/by-name
├── as
│   ├── async-prompt
│   ... └── package.nix
├── au
...
└── z
    └── z
        └── package.nix
```

</details>

#### `pkgs/sets/<setname>/functions.nix` (REQUIRED)

Package sets in `pkgs/sets` _MUST_ have a file `pkgs/sets/<setname>/functions.nix`
that is an overlay containing definitions of functions.
like `buildFishPlugin`, `buildPythonPackage`.
<details>
<summary>e.g.</summary>

```nix
final: prev: {
  buildFooBarPackage = import ./buildFooBarPackage final;
}
```

</details>

#### `pkgs/sets/<setname>/aliases.nix` (REQUIRED)

Package sets in `pkgs/sets` _MUST_ have a file `pkgs/sets/<setname>/aliases.nix`
that is an overlay containing aliases for packages in package sets
behind `optionalAttrs config.allowAliases`
like `top-level/aliases.nix` does for the top-level.
<details>
<summary>e.g.</summary>

```nix
final: prev:
let
  inherit (final) lib;
in
{
  # (warnAlias would have to move to lib for this)
  fooo = lib.warnAlias "'fooo' has been renamed to 'foo'" final.foo;
  awawa_1 = builtins.throw "'awawa_1' has been deprecated, please use a newer version of 'awawa' like 'awawa_2'";
}
```

</details>

#### `pkgs/sets/<setname>/manual-packages.nix` (REQUIRED)

Package sets in `pkgs/sets` _MUST_ have a file `pkgs/sets/<setname>/manual-packages.nix`
that is an overlay containing derivations outside the `by-name` structure.

- generated package sets can put their stuff there
- the migration of (large) package sets can initially
  keep the `by-name` structure empty and only fill it gradually,
  simplifying the migration of large package sets.

<details>
<summary>e.g.</summary>

```nix
self: super:
let
  generated = builtins.fromJSON (builtins.readFile ./generated.json);
in
builtins.mapAttrs # wrap
  (name: value: self.callPackage ({ mkFooDerivation }: mkFooDerivation value))
  generated
```

or

```nix
self: super:
let
  inherit (self) callPackage;
in
{
  _67 = callPackage ./non-by-name/64.nix { };
  # ...
}
```

</details>

### top-level overlay for package sets `pkgs/top-level/package-sets.nix`

There _MUST_ be a new file `pkgs/top-level/package-sets.nix`,
that handles automatic calling of most package sets.\
It _MUST_ automatically call the `by-name` directory and overlay the
`functions.nix`, `manual-packages.nix` and `aliases.nix`.\
It MUST assert that each overlay doesn't shadow any attributes
from the previous overlays.
Assertions like this are already done in nixpkgs, for example for checking
that `pkgs/top-level/all-packages.nix` doesn't shadow any attributes in `pkgs/by-name`
or that aliases don't shadow any previously defined non-alias attributes.
<details>
<summary>e.g.</summary>

```nix
self: super:
let
  # Because of Nix's import-value cache, importing lib is free
  lib = import ../../lib;

  inherit (self)
    config
    ;
in

# autocalled sets
lib.pipe ../sets [
  builtins.readDir
  # filter out non directories like README.md
  (lib.filterAttrs (_: value: value == "directory"))

  # filter out manually called package sets
  (lib.filterAttrs (name: _: !(lib.pathExists ../sets/${name}/packageset.nix)))

  # autocall
  (lib.mapAttrs (
    name: _:
    lib.pipe (self: { }) [

      # overlay all autocalled by-name packages
      (lib.extends (
        self: super:
        lib.optionalAttrs (lib.pathExists ../sets/${name}/by-name) (
          import ./by-name-overlay.nix ../sets/${name}/by-name self super
        )
      ))

      # overlay functions
      (lib.extends (
        self: super:
        let
          res = import ../sets/${name}/functions.nix self super;
          conflictingAttrs = lib.intersectAttrs res super;
        in
        assert lib.assertMsg (conflictingAttrs == { }) (
          "The following attributes were defined both in `pkgs/sets/${name}/functions.nix` and elsewhere, "
          + "most likely in `pkgs/sets/${name}/by-name/`: "
          + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
        );
        res
      ))

      # overlay manual packages
      (lib.extends (
        self: super:
        let
          res = import ../sets/${name}/manual-packages.nix self super;
          conflictingAttrs = builtins.intersectAttrs res super;
        in
        assert lib.assertMsg (conflictingAttrs == { }) (
          "The following attributes were defined both in `pkgs/sets/${name}/manual-packages.nix` and elsewhere, "
          + "most likely in `pkgs/sets/${name}/by-name/` or `pkgs/sets/${name}/functions.nix`: "
          + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
        );
        res
      ))

      # overlay aliases
      (lib.extends (
        self: super:
        let
          res = import ../sets/${name}/aliases.nix self super;
          conflictingAttrs = builtins.intersectAttrs res super;
        in
        assert lib.assertMsg (conflictingAttrs == { }) (
          "The following attributes were defined both in `pkgs/sets/${name}/aliases.nix` and elsewhere, "
          + "most likely in `pkgs/sets/${name}/by-name/`, `pkgs/sets/${name}/functions.nix` or `pkgs/sets/${name}/manual-packages.nix`: "
          + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
        );
        (lib.optionalAttrs config.allowAliases res)
      ))

      # make a new scope and recurse into it
      (lib.makeScope self.newScope)
      lib.recurseIntoAttrs
    ]
  ))
]

# manually called sets
// {
  # python
  # we only recurse into the newest 2 python versions
  python3PackagesFor = self.callPackage ../sets/python3Packages/packageset.nix { };
  python311Packages = self.python311.pkgs;
  python312Packages = self.python312.pkgs;
  python313Packages = lib.recurseIntoAttrs (self.python313.pkgs);
  python314Packages = lib.recurseIntoAttrs (self.python314.pkgs);
  python315Packages = self.python315.pkgs;
  python316Packages = self.python316.pkgs;
  python3Packages = self.python314Packages;
  pypy310Packages = self.pypy310.pkgs;
  pypy311Packages = self.pypy311.pkgs;
  pypy3Packages = self.pypy3.pkgs;
}
```

</details>

### entrypoint for versioned package sets `pkgs/sets/<setname>/packageset.nix` (OPTIONAL)

Package sets in `pkgs/sets` _MAY_ have a file `pkgs/sets/<setname>/packageset.nix`
which _MUST_ result in them not being called automatically in `pkgs/top-level/package-sets.nix`.\
The `packageset.nix` _MUST_ handle the calling of the `by-name` structure
(which should be easy by using `pkgs/top-level/by-name-overlay.nix`)
as well as the files `functions.nix`, `aliases.nix` and `manual-packages.nix`.\
The `packageset.nix`, like `pkgs/top-level/package-sets.nix`, _MUST_ assert that
each overlay doesn't shadow any attributes from the previous overlays.\
The file `packageset.nix` is not automatically called, so
there is no need to place any more restrictions on this file,
which allows package sets to be flexible.
The `packageset.nix` is especially useful for versioned package set,
but could also be used for other package sets that need special handling.
<details>
<summary>e.g.</summary>

```nix
{
  lib,
  newScope,
}:
foo:
let
  dirname = "fooPackages";
in
lib.pipe (x: { inherit foo; }) [
  # overlay all autocalled by-name packages
  (lib.extends (
    self: super:
    let
      res = import ../../top-level/by-name-overlay.nix ./by-name self super;
      conflictingAttrs = lib.intersectAttrs res super;
    in
    assert lib.assertMsg (conflictingAttrs == { }) (
      "The following attributes were defined both in `pkgs/sets/${dirname}/by-name` and elsewhere: "
      + "${lib.concatStringsSep ", " (lib.attrNames conflictingAttrs)}"
    );
    res
  ))

  # overlay functions
  (lib.extends (
    self: super:
    let
      res = import ./functions.nix self super;
      conflictingAttrs = lib.intersectAttrs res super;
    in
    assert lib.assertMsg (conflictingAttrs == { }) (
      "The following attributes were defined both in `pkgs/sets/${dirname}/functions.nix` and elsewhere, "
      + "most likely in `pkgs/sets/${dirname}/by-name/`: "
      + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
    );
    res
  ))

  # overlay manual packages
  (lib.extends (
    self: super:
    let
      res = import ./manual-packages.nix self super;
      conflictingAttrs = lib.intersectAttrs res super;
    in
    assert lib.assertMsg (conflictingAttrs == { }) (
      "The following attributes were defined both in `pkgs/sets/${dirname}/manual-packages.nix` and elsewhere, "
      + "most likely in `pkgs/sets/${dirname}/by-name/` or `pkgs/sets/${dirname}/functions.nix`: "
      + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
    );
    res
  ))

  # overlay aliases
  (lib.extends (
    self: super:
    let
      res = import ./aliases.nix self super;
      conflictingAttrs = builtins.intersectAttrs res super;
    in
    assert lib.assertMsg (conflictingAttrs == { }) (
      "The following attributes were defined both in `pkgs/sets/${dirname}/aliases.nix` and elsewhere, "
      + "most likely in `pkgs/sets/${dirname}/by-name/`, `pkgs/sets/${dirname}/functions.nix` or `pkgs/sets/${dirname}/manual-packages.nix`: "
      + (lib.concatStringsSep ", " (lib.attrNames conflictingAttrs))
    );
    (lib.optionalAttrs config.allowAliases res)
  ))

  # make a new scope
  (lib.makeScope self.newScope)
]
```

</details>

Package sets _MAY_ define a top-level function
wrapping the `packageset.nix` e.g.

```nix
{
  pythonPackagesFor = callPackage ../sets/pythonPackages/packageset.nix {};
}
```

this function is useful for creating different versions of the package set.

Versioned package sets _MAY_ be in `passthru` of the package that they depend on e.g.

```nix
{
  lib,
  stdenv,
  # ...
  pythonPackgesFor,
  # ...
}:
stdenv.mkDerivation (finalAttrs: {
  # ...
  passthru.pkgs = pythonPackagesFor finalAttrs.finalPackage;
  # ...
})
```

### The full directory layout could look like

```tree
pkgs
├── sets
│   ├── fishPlugins
│   │   ├── by-name
│   │   │   ├── as
│   │   │   │   ├── async-prompt
│   │   │   │   ... └── package.nix
│   │   │   ├── au
│   │   │   ...
│   │   │   └── z
│   │   │       └── z
│   │   │           └── package.nix
│   │   ├── aliases.nix
│   │   ├── functions.nix
│   │   ├── manual-packages.nix
│   │   └── mkFishPlugin.nix (could also be inlined in functions.nix)
│   │
│   ├── python3Packages
│   │   ├── by-name
│   │   │   ├── a2
│   │   │   │   └── a2wsgi
│   │   │   │       └── package.nix
│   │   │   ├── aa
│   │   │   ...
│   │   │   └── zx
│   │   │       ├── zxcvbn
│   │   │       │   └── package.nix
│   │   │       ├── zxcvbn-rs-py
│   │   │       │   └── package.nix
│   │   │       └── zxing-cpp
│   │   │           └── package.nix
│   │   ├── functions (could also be inlined in functions.nix)
│   │   │   ├── buildPythonApplication.nix
│   │   │   └── buildPythonPackage.nix
│   │   ├── aliases.nix
│   │   ├── functions.nix
│   │   ├── manual-packages.nix
│   │   └── packageset.nix ← entrypoint for versioned python3Packages
│   ...
└── top-level
    ├── aliases.nix ← aliases for deprecated versions of package sets
    ├── by-name-overlay.nix ← used to autocall sharded packages (no change required)
    ...
    └── package-sets.nix ← calls all package sets in pkgs/sets
```

## eval performance considerations

Testing results with the proof of concept implementation
[nixpkgs/pull/482538](https://github.com/NixOS/nixpkgs/pull/482538)
on a very quiet system (like ~20 processes).

### `fishPlugins`

#### before the PoC

```sh
$ git log -n1 --oneline
f7ccd0c4052a (HEAD) setroot: 2.0.2 -> 2.0.4 (#592806)

$ hyperfine "nix eval -f. fishPlugins" --warmup 1
Benchmark 1: nix eval -f. fishPlugins (10 runs)
                mean     ±       σ          min     …     max
  Wall Time    3.634 s   ±   0.020 s      3.606 s   …   3.661 s
  Memory       337.5 MiB ±     0.1 MiB    337.2 MiB …   337.7 MiB

$ hyperfine "nix eval --impure --expr '(import ./. { }).python3Packages // { pkgs = null; }'" --warmup 1
Benchmark 1: nix eval --impure --expr '(import ./. { }).python3Packages // { pkgs = null; }' (10 runs)
                mean     ±       σ          min     …     max
  Wall Time   59.109 s   ±   0.468 s     58.098 s   …  59.703 s
  Memory         1.7 GiB ±     0.0 GiB      1.7 GiB …     1.7 GiB
```

#### after the PoC

```sh
$ git log -n1 --oneline
63a6c285b279 (HEAD -> package-sets-location, origin/package-sets-location) python3Packages.*: move low hanging fruit packages to by-name structure

$ hyperfine "nix eval -f. fishPlugins" --warmup 1
Benchmark 1: nix eval -f. fishPlugins (10 runs)
                mean     ±       σ          min     …     max
  Wall Time    3.812 s   ±   0.024 s      3.776 s   …   3.841 s
  Memory       362.8 MiB ±     0.2 MiB    362.4 MiB …   363.2 MiB

$ hyperfine "nix eval --impure --expr '(import ./. { }).python3Packages // { pkgs = null; }'" --warmup 1
Benchmark 1: nix eval --impure --expr '(import ./. { }).python3Packages // { pkgs = null; }' (10 runs)
                mean     ±       σ          min     …     max
  Wall Time      1.0 min ±     0.0 min      1.0 min …     1.0 min
  Memory         1.8 GiB ±     0.0 GiB      1.8 GiB …     1.8 GiB
```

so it is slightly less performant and takes a bit more memory.

# Examples and Interactions

[examples-and-interactions]: #examples-and-interactions

## Adding a package to a package set

1. create `pkgs/sets/<setname>/by-name/<shard>/<pname>/package.nix`
2. write the derivation.
3. check if it works.

## Deprecating a package in a package set

1. remove the package
   e.g. by removing `pkgs/sets/<setname>/by-name/<shard>/<pname>`
2. add an alias or throw to `pkgs/sets/<setname>/aliases.nix`

## Deprecating an old version of a package set

1. remove it from `pkgs/top-level/package-sets.nix`
2. add a warning/throw to `pkgs/top-level/aliases.nix`

## Moving a package set to `pkgs/sets`

1. move all package definitions to `pkgs/sets/<setname>`
2. make sure all required files and folders exist and are in the right format
3. sort aliases, functions and derivations into their respective files
4. if the package is versioned
   - make sure the `packageset.nix` exists and includes all the required files
   - move the attribute definitons into `pkgs/top-level/package-sets.nix`
   - move aliases into `aliases.nix`
5. configure nixpkgs-vet to pick up the new package set (TODO: maybe this is automatic)
6. (optional) move packages to the `by-name` structure where possible

# Rough Implementation Roadmap

- Polish the `nixpkgs-vet` PR, merge it, release it, and update it in nixpkgs.
- Initialize the new directory structure for package sets with autocalling infrastructure
  READMEs and the sort.
- Migrate low hanging fruit package sets (e.g. `fishPlugins`) to the new structure and fix
  any `nixpkgs-vet` bugs or shortcomings that might pop up.
- Add new rules to `nixpkgs-merge-bot` to allow merging for by-name packages in package sets.
- Try migrating more complicated package sets potentially in coordination with
  its ecosystem maintainers.

# Drawbacks

[drawbacks]: #drawbacks

- only allows top level package sets to benefit from `by-name` benefits
- eval is slightly slower and takes a bit more ram

# Alternatives

[alternatives]: #alternatives

<details>
<summary>

## Idea 2: nested by-name structure

</summary>

outdated Proof-Of-Concept implementation in [nixpkgs/pull/483432](https://github.com/NixOS/nixpkgs/pull/483432)

### Detailed design

- Idea 1, but sets are in the existing `pkgs/by-name` structure instead of `pkgs/sets-by-name`, e.g.
  `fishPlugins.puffer` would be in `by-name/fi/fishPlugins/pu/puffer`.
- Additionally a marker is required in order to distinguish package sets from simple packages,
  such as using a `.packageset` file (example: `by-name/fi/fishPlugins/.packageset`).
  If not the `package.nix` must exist and is called as a package.

```tree
pkgs
└── by-name
    ├── 0_
    ...
    ├── fi
    │   ├── fiano
    │   ├── fiche
    │   ├── ...
    │   ├── fishnet
    │   ├── fishPlugins
    │   │   ├── .packageset
    │   │   ├── as
    │   │   │   └── async-prompt
    │   │   ├── au
    │   │   ...
    │   │   └── z_
    │   │       └── z
    │   ├── fishy
    │   ...
    ...
```

### Advantages

- no new directory, just extend `pkgs/by-name`
- allows nested package sets

### Drawbacks

- `lixPackages` (behind all `lib*` packages) will not be accessible through GitHubs UI
- having package sets in `pkgs/by-name` may not fit the spirit of RFC 140
- _your drawback here_

</details>

<details>
<summary>

## Idea 3: package sets in `pkgs/by-name`

</summary>

Proof-Of-Concept implementation in [nixpkgs/pull/483128](https://github.com/NixOS/nixpkgs/pull/483128)

### Detailed design

- Instead of `by-name/<shard>/<pname>` we have `by-name/<shard>/<attrpath>`, so e.g.
  `fishPlugins.puffer` would go in `by-name/fi/fishPlugins.puffer`.
- The `top-level/by-name-overlay.nix` will call all folders in a `<shard>` that contain a dot as a
  package set.

```tree
pkgs
└── by-name
    ├── 0_
    ...
    ├── fi
    │   ├── fiano
    │   ├── fiche
    │   ├── ...
    │   ├── fishnet
    │   ├── fishPlugins.async-prompt
    │   ├── fishPlugins.autopair
    │   ├── fishPlugins.z
    │   ├── fishy
    │   ...
    ...
```

### Advantages

- no new directory, just extend `pkgs/by-name`
- allows nested package sets

### Drawbacks

- huge shards due to package sets
  - currently only few shards like `li` are too large for GitHubs UI, but with this idea more shards
    will be huge as well
    - specifically 12 more shards `em`, `gn`, `ha`, `ho`, `oc`, `pe`, `py`, `rp`, `sb`,
      `te`, `ty`, `vi` and `vi` (for `emacsPackages`, `gnomeExtensions`, `haskellPackages`,
      `home-assistant-component-tests`, `ocamlPackages`, `pearlPackages`, `python3Packages`,
      `rPackages`, `sbclPackages`, `texlivePackages`, `typstPackages` and `vimPlugins`) could become
      inaccessible.
- some package sets like `lixPackages` (behind all `lib*` packages) will not be accessible through
  GitHub UI
- having package sets in `pkgs/by-name` may not fit the spirit of RFC 140
- it's called pkgs/by-**name** and not pkgs/by-**attrpath**
- directory names as attrpaths is sketchy
- unresolved questions

### Unresolved Questions

- How do we handle functions like `fishPlugins.buildFishPlugin`?
- How do we handle aliases?
- How do we handle versioned package sets?
- How do we move large package sets?

</details>

# Prior art

[prior-art]: #prior-art

- `by-name` stucture for `python3Packages` [nixpkgs/pull/449896](https://github.com/NixOS/nixpkgs/pull/449896) [nixpkgs-vet/pull/180](https://github.com/NixOS/nixpkgs-vet/pull/180)
- [nixpkgs/issues/482537](https://github.com/NixOS/nixpkgs/issues/482537)
- [nixpkgs/issues/432625](https://github.com/NixOS/nixpkgs/issues/432625)
- `tclPackages` has their own `by-name` structure [nixpkgs/pull/344716](https://github.com/NixOS/nixpkgs/pull/344716)
- attempt to move `nushellPlugins` to `by-name` [nixpkgs/pull/482961](https://github.com/NixOS/nixpkgs/pull/482961)

# Unresolved questions

[unresolved]: #unresolved-questions

- _your question here_

# Future work

[future]: #future-work

- Handle nested package sets:
  - Should they, and can they all get moved or flattened into top level?
  - Possible futute extension to the `pkgs/sets` structure?
  - package sets:
    - these could probably be moved to the top level:
      - `emacsPackages.*Packages`
      - `ocaml-ng.ocamlPackages*`
      - `haskell.packages.{,native-bignum.}*`
      - `chickenPackages.chickenEggs`
    - `vscode-extensions` could probably be flattened
    - `ocamlPackages*.janeStreet` could maybe be merged into `ocamlPackages*`
    - `kdePackages.{sources,gear,framework,plasma}`?
    - `vimPlugins.nvim-treesitter-{,legacy-}parsers`?
    - `linuxKernels.**`?
    - `luaPackages.luaLib`?
    - `androidenv.**`?
    - `nginxModules.*`?
