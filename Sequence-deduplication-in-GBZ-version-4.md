# Sequence deduplication in GBZ version 4

GBZ originally assumed that the total length of nodes is similar to genome size.
It could therefore store a concatenation of the node sequences without using too much space.
When this assumption fails, it is usually due to repetitive sequences such as centromeres that cannot be aligned unambiguously.
In full HPRC Minigraph–Cactus graphs, these unaligned parts contribute tens of gigabases to the total sequence length of the graph and over a hundred gigabytes to its in-memory size.

## Technicalities

Versions 2 and 3 of the GBZ file format dealt with this issue on disk by compressing the repetitive data arrays with Zstandard.
GBZ version 4 (introduced in vg **version 1.80.0**) deals with it in memory.
Instead of concatenating the node sequences, it stores an arbitrary superstring of them.

The superstring is split into a **linearized prefix** and a **deduplicated suffix**.
Sequences for the subset of nodes that go into the prefix are concatenated, as before.
Including nodes in properly aligned regions of the graph in this subset may improve memory locality.
The suffix is an arbitrary superstring of the remaining nodes.

Most ways to build a GBZ graph put all nodes in the linearized prefix.
These include conversion from GBZ versions 1 to 3, as well as subgraph GBZ construction in haplotype sampling.
In order to build a GBZ with deduplicated sequences, the deduplication must be done explicitly.

## Step 1: Unchop the graph

```sh
# Convert GBZ to PackedGraph.
vg convert graph.gbz > graph.vg

# Unchop the graph.
vg mod --unchop graph.vg > unchopped.vg
```

If you already have a graph intended to be used in vg, its long nodes have likely been chopped into pieces no longer than 1024 bp.
Since sequence deduplication with `vg dedup` works at node level, the graph must be unchopped, turning unitigs into single nodes.
As unchopping requires a mutable graph, a GBZ graph must be converted to a mutable format first.
This may require hundreds of gigabytes of memory with a whole-genome graph, as mutable formats do not compress paths as well as GBZ does.

## Step 2: Deduplicate the sequences

```sh
# Deduplicate and chop with default parameters.
vg dedup --gfa dedup.gfa --fasta dedup.fa unchopped.vg
```

Sequence deduplication chops nodes longer than the given maximum length into pieces of that length or less.
It chooses the starting position of a k-mer as a potential chopping point, if the k-mer has the smallest hash within the given radius.
The radius becomes the effective minimum distance between chopping point.
Actual chopping points are chosen by dynamic programming.
If there are `m` copies of a substring of length `n` occurring between potential chopping points, the cost of selecting it as a piece is `p + n/m`, where `p` is a fixed cost per piece.

Nodes that were not chopped are included in the output GFA with explicit sequences.
They go to the linearized prefix in the GBZ graph.
For chopped pieces, the sequence will be missing, and it is instead specified by superstring name, start offset, and length.
The superstrings are written to FASTA output.

**A chopped piece in output GFA:**
```gfa
S	51	*	sn:Z:superstring_0	so:i:119	LN:i:1013
```

### Other options

* `--output FILE`: Write the deduplicated graph to `FILE` in the format it was read.
* `--prefix STR`: Use name prefix `STR` for the superstrings.
  This is intended for processing very large graphs one chromosome at a time, but the workflow has not been implemented yet.
* `--max-length N`: Maximum length of a node in bp.
* `--piece-weight N`: Cost of each additional piece in bp.
* `--kmer-length N`: K-mer length for finding potential chopping points.
* `--anchor-radius N`: Radius used for finding potential chopping points.
* `--threads N`: Use `N` threads for parallelizing some parts.
* `--verbose`: Print progress information and statistics.

## Step 3: Build GBZ version 4

```sh
# Build GBZ version 4 from vg dedup output.
vg gbwt --gfa-input dedup.gfa --ext-fasta dedup.fa --graph-name dedup.gbz --gbz-version 4

# We can also use vg autoindex to build the GBZ.
vg autoindex --gfa dedup.gfa --ext-fasta dedup.fa --workflow giraffe
```

As the GFA output from `vg dedup` has missing sequences, it cannot be converted to other graph formats directly.
The conversion tool must know how to use the external sequences from the FASTA output.
Both `vg gbwt` and `vg autoindex` can do this when building a GBZ graph by specifying the external sequence file with option `--ext-fasta`.

**Note:** `vg gbwt` outputs GBZ version 2 by default.
In order to get a GBZ with deduplicated sequences, `--gbz-version 4` must be specified explicitly.
