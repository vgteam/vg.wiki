This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg giraffe --batch-size` option description no longer copied from `--watchdog-timeout`
* `gssw` is now compiled with `-fno-strict-aliasing` to prevent gcc-15+ from saving broken DP matrix values
* vg giraffe now uses stable sorts when ordering minimizers and filtering gapless extensions, so ties are resolved the same way across platforms
* vg now includes instructions for Anthropic Claude Ship Code Review.
* vg now includes more admonishments asking that automated pull requests be good and follow the PR template.
* Supports GBZ version 4 with deduplicated sequences. Default GBZ version is still 2.
* Multithreaded GFA path writing when using the vg algorithm.
* `vg dedup` uses less memory.
* `vg mod --collapse-affixes` option added. It does GFAffix natively on vg graphs (saving expensive GFA roundtrip)
* `vg clip` carries graph reference paths (`gref_`, from `vg paths -u`) through clipping without letting them change what is clipped
* `vg paths -u --exclude-sample` keeps a sample's paths out of the graph reference cover
* `vg surject` and `vg giraffe` no longer pick `gref_` paths as BAM targets when no reference is named
* Fix some bugs in `vg depth`
* vg now uses the `libbdsg` CMake-based build
* vg now uses a `libbdsg` with internal function inlining
* vg should now use static rather than dynamic `libhandlegraph`.
* Short-read `vg giraffe` should no longer cluster seeds when they are at similar offsets in different components of the same chain
* Chain clustering should no longer repeatedly load chain values into snarls
* `vg giraffe` paired-end mapping breaks ties within each read using an RNG seeded from that read alone, so a read's tie-breaking no longer depends on its mate
* vg now uses a default distance indexing snarl size limit of 500, not 50,000.
* `vg clip` and other commands that remove many paths at once are faster
* `vg paths -n` is much faster on graphs with many paths
* `vg depth` path coverage is much faster on graphs with many paths
* `vg clip -D N` now finds long joins along the paths (two consecutive anchored steps `N` bp or more apart on the reference) and by default cuts only the ones a single haplotype makes, instead of every long edge near the reference. It is much faster on big graphs. New options include `--span-only`, `--protect-prefix`, `--gap-span` and `--join-table`. `-c` is ignored with `-D`.
* `vg deconstruct` is much faster on sites where most haplotypes differ
* `vg deconstruct` parses each path name once, not at every site, which saves hours of CPU time on graphs with thousands of haplotypes
* `vg deconstruct` needs much less memory on big graphs

## Updated Submodules

## New Submodules

## Removed submodules