This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg mcmc` and `vg genotype` marked as deprecated
* `vg call` will call against a non-reference path if you explicitly ask
* `vg augment -i` errors when it is told to embed a path without a name
* `vg snarls --traversals` related helptext improved and useful errors added
* `vg snarls --pathnames` option removed (didn't really work)
* snarl ids in vg deconstruct vcfs now consistent with vg call (forward on reference)
* make gref segments table more BED-like, and easier to filter by snarl level
* simplify gref segments algorithm; make it greedier on length and only consider things well-anchored to a reference
* `vg deconstruct -L` option ported to `vg call` to cluster big alleles.  Both now support deletions.  Remains experimental. 
* Remove `vg chain` and associated iterator used only in testing
* manpage generator is required to include non-deprecated subcommands (and is updated to do so)
* We have a `CONTRIBUTING.md`!
* Explain `vg map --gbwt-name` option (resolves #1429)
* `vg giraffe` chaining mode (`-b hifi`, `-b r10`, `-b chaining-sr`) memory & speed optimizations; no effect on output
* Support for GBZ version 3 (vg still writes version 2 by default).
* `vg gbwt` option `--gbz-version` for selecting the version of output GBZ.
* `vg construct -S` will automatically turn on `-f` (resolves #2932)
* `vg giraffe --max-chains-per-tree` works as documented (bugfix)
* `vg giraffe --min-chains` is now `--target-alignment-attempts` and has better documentation
* `vg surject` now requires either `-i`/`--interleaved` or `-U`/`--force-unpaired` if it thinks the input smells like paired-end data.
* `vg giraffe` now uses the GAM fragment length distribution built-in field, like `vg map`, instead of a `"fragment_length_distribution"` annotation.
* `dozeu` respects X-drop definition more strictly
* `vg gamsort` no longer crashes with very large GAM files.
* `vg gamsort` sorts GAF by GBWT node id intervals for better compatibility with GAF-base.
* `vg gamsort` option `--two-merge-rounds` to guarantee at most two rounds of merges when sorting GAF.
* `vg giraffe` and `vg surject` now surject paired-end reads with the same code.

## Updated Submodules

* gbwt
* gbwtgraph
* gcsa2
* libhandlegraph
* sdsl-lite

## New Submodules

## Removed submodules