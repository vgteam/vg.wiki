This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Put back the code to finalize giraffe's paired end distribution after trying enough reads.
* vg CI builds of ARM containers should no longer segfault when upgrading libc
* Alignment scoring and mapping quality computation have been broken out of `GSSWAligner` and moved to `AlignmentScorer` and `MappingQualityCalculator`.
* `vg depth` will now work on `.gbz` files.
* `vg stats` returns correct aggregate stats even when some values are negative
* `vg filter --tsv-out` has a `softclip_total` option for convenience (`softclip_end` + `softclip_start`)
* Speed up minimizer index construction.

## Updated Submodules

## New Submodules

## Removed submodules


