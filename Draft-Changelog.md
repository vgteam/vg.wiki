This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg giraffe` chaining mode removes overlapping chains from multiplicity calculation (bumps reads to higher MQ)
* `make clean` no longer rebuilds from complete scratch, and its test isn't in `test/t`
* vg no longer computes `M5` SAM/BAM tags from reference paths in the graph, or validates them in incoming sequence dictionaries. This is so you can surject reads to GRCh38 with IUPAC codes changed to N (the only way it can exist in a vg graph), and then use the resulting SAM/BAM files with GRCh38 as released, without tools complaining that the reference sequences don't match.
* Bash-TAP tests should no longer leave so many scratch files behind.
* vg JSON input code can now detect end-of-file properly.
* Deprecate `vg viz`
* `vg view -d` emoji/color combos chosen on path basenames without considering subranges (resolves #5038)
* PackedGraph construction now faster (ex `vg convert g.gfa > g.vg`)
* Special haplotype sampling logic added for "gref" references. Base contigs are fixed, but "alt" contigs can be clipped or lost.
* Calling code is now split into more or less one header file per class.
* vg chunk -H/--haplotype-paths includes haplotype paths in graph chunks (works on GBZ and non-GBZ input)
* vg's `Makefile` now supports `--dry-run` and `--dry-run --always-make` (and includes the required Automake workarounds for dependencies)
* You can now `make compile_commands.json` to get a compile commands database for editor tooling.
* Support for GAF v1.1 with a reference-free representation of mismatches and deletions in difference strings.

## Updated Submodules

## New Submodules

## Removed submodules