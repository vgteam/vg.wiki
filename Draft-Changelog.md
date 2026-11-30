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
 * `vg clip -S` finds the outer edges of a reference path that starts on the reverse strand, and no longer cuts edges that a selected reference path walks.
 * New `vg clip -k`/`--keep-connected`, for use with `-S`: it cuts only the edges that keep the reference ends on cycles and keeps every node, so `vg haplotypes` can index a graph whose reference ends aren't tips without deleting the sequence past them.
 * `vg clip -m` now drops short path fragments that end at a removed node, not only those that end at a removed edge.
 * `vg clip -D` cuts a deletion's own edge rather than an allele edge other haplotypes share, never cuts reference edges, gives the same result at any thread count, and no longer searches all `-c` steps when there is nothing left to visit.
 * `vg haplotypes` option `--ignore-homopolymers` for ignoring kmers that contain homopolymers.
 * `vg haplotypes` presets `hifi` and `ont` for diploid sampling with long reads.
 * `refpos` field option added to `vg filter --tsv-out`
 * `vg surject` now distinguishes secondary alternative placements from supplementary read segments using overlap on the read.
 * Minor Giraffe long-read mode (`--align-from-chains`/`-b hifi`/`-b r10`) improvements:
     * logged-gap/rec-penalty rescoring occurs before filtering by score
     * multiplicity calculation takes into account all alignment attempts
 * Users working on vg with Anthropic Claude should now have an automated code review process, based on that from the UCSC Genome Browser.
 * `alignment_to_bam()` function is now better-documented.
 * Minimizer indexing, distance indexing, haplotype indexing, and haplotype sampling are now faster.
 * vg CI now uses the clone strategy to avoid getting stuck with a broken Gitlab "project workspace".
 * vg CI jobs are now identified by a tag.
 * `vg giraffe --align-from-chains --allow-seed-overlap` option allows directly chaining overlapping seeds (turned off by default)
 * `.gitignore` ignores chain explanation log directories
 * `vg dedup` subcommand to enable sequence deduplication in GBZ v4.
 * New `vg giraffe-server` subcommand that loads the Giraffe indexes once and maps queries streamed on stdin, with optional surjection onto any haplotype path.
 * `vg giraffe` preset `blat`, which reports up to 20 near-best alignments with MAPQ independent of query length.
 * fixed regression for tail length / max attempted connection annotations in chaining mode Giraffe.
 * Anthropic Claude should no longer feel compelled to describe every class with "that".
 * macOS CI OS and dependency versions are updated.
 * macOS CI again tries to uninstall Homebrew packages from the Github base image.
 * Add grouping of walks in `--read-likelihood` genotyping, and remove top-down read-likelihood mode.
 * `vg viz` is removed (along with submodules `cairo` and `pixman`). Try `odgi viz` [visualizations](https://academic.oup.com/view-large/figure/401864131/btac308f2.tif) instead.
 * New `vg unitigs` subcommand: writes the haplotype unitigs of a GBZ as FASTA and GAF, so a linear k-mer tool sees every haplotype k-mer once. With `--gref` it leaves out the k-mers on the gref paths and writes only the junction tigs, each with its place on the gref.
 * New `vg giraffe` `--output-file`/`-O` option, letting you write one or more output files in different formats. This replaces `--output-basename` and steals the `-O` short flag away from `--no-dp`.
 * vg now uses a `sublinear-Li-Stephens` repo submodule that has its own LICENSE file.
 * vg CI waits longer for Sequence Tube Map tests
 * k-mer counting with KMC should no longer fail due to the input reads being FASTA (and not FASTQ) format
 * vg README now explains minimum Clang version and how to check and update Clang on Mac

## Updated Submodules

## New Submodules

## Removed submodules