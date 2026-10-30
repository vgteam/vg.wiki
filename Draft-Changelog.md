This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Add code generator skills to try and produce better-designed, more intelligible code.
* Add `SnarlManagerDecomposition` to use a `SnarlManager` as a `SnarlDecomposition`
* Bundled htslib can now be built with networking support
* Version 7 of haplotype information (`.hapl`) files that are 50% smaller for HPRC v2.1 graphs. Existing files can still be read.
* Faster haplotype sampling from the new `.hapl` files.
* Added a new AI-generated read-likelihood-based `vg call` backend, controlled by a `--read-likelihood` flag.
* `vg surject` adds `--prune-tail-region` / `-j` to prune anchors contained entirely within mapper-declared read tail regions.

## Updated Submodules

## New Submodules

## Removed submodules