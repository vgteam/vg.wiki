<!-- Reference -->

The `vg gbwt` subcommand can do a lot of things. Some common ones are:

- Create a GBWT from...
    - ... a [graph & VCF](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#construction-from-phased-vcf-files)
    - ... a [GFA](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#construction-from-gfa-format)
    - ... a [GBZ](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#extracting-gbwt-from-a-gbz-file--manipulating-gbz-graphs)
    - ... a [graph with embedded paths](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#construction-from-embedded-paths) (e.g. an XG or VG format graph)
- Edit a GBWT to...
    - ... [remove a sample](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#removing-a-sample)
    - ... [change the reference sample](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#setting-reference-samples)
- Create a [GBZ](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#building-a-useful-gbz)
- Create an [r-index](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#r-index-construction-step-6)
- Extract [metadata](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#metadata-output-step-7)


# Overview

The `vg gbwt` subcommand is a pipeline for building and manipulating GBWT indexes and GBZ graphs. This wiki page assumes VG **version 1.71.0** or later unless otherwise noted.

**Note:** Separate GBWTGraph files are no longer supported. You should use a GBZ graph instead.

## File types

* [[GBWT|https://github.com/jltsiren/gbwt]] is an FM-index that can store a large number of similar paths space-efficiently. The default extensions is `.gbwt`.
* R-index is an optional structure that augments the GBWT for faster `locate()` queries. It is currently used to generate `.hapl` indexes for [haplotype sampling](github.com/vgteam/vg/wiki/Haplotype-Sampling). The default extension is `.ri`.
* [[GBWTGraph|https://github.com/jltsiren/gbwtgraph]] is a `PathHandleGraph` implementation based of the graph induced by the paths stored in a GBWT index. It provides fast access to node sequences and an option to restrict graph traversals to paths supported by the indexed paths. The default extension is `.gg`, but separate GBWTGraph files are **no longer supported**.
* [[GBZ|https://github.com/jltsiren/gbwtgraph/blob/master/SERIALIZATION.md]] is a wrapper for GBWT and GBWTGraph. The file format is more space-efficient than `.gg`. The default extension is `.gbz`.
* GBWT construction from GFA format may produce a segment-to-node translation table if GFA segments are too long or the segments have string names. The translation is also stored in the GBWTGraph.

**Translation example:**
```
T	s1	1,2,3
T	s2	4
T	s3	5
T	s4	6,7
```

## Pipeline

There are several steps in the pipeline. Most steps require either one input GBWT or multiple input GBWTs. The input GBWTs are either loaded from the files specified in the input args or built in earlier steps. Option `-p` / `--progress` enables printing progress information to stderr.

1. Build GBWT indexes from an input source.
2. Merge multiple GBWT indexes.
3. Alter the GBWT index.
4. Build, augment, or replace the GBWT index with a greedy path cover algorithm.
5. Build a GBZ graph.
6. Build an r-index.
7. Print GBWT metadata.
8. Extract paths from a GBWT index.

The possible input types for step 1 are: VCF, GFA, GBZ, embedded paths, and alignments in GAM/GAF format.

An input graph for GBZ construction can be provided as a graph (option `-x` / `--xg-name`) or by using GFA or GBZ as the input type. These options are mutually exclusive.

If the pipeline produces an output GBWT, it will be written after step 4.

## Temporary files

The following steps create temporary files:

* Step 1: Construction from phased VCF files. VCF parse files usually require similar space to the compressed VCF files. If the construction produces multiple GBWT indexes, these temporary indexes will usually take similar space to the final GBWT index.
* Step 2: Parallel merging algorithm. The algorithm uses the first input GBWT as the base index. For each subsequent input GBWT, the temporary files take roughly 2-3 bytes per node (e.g. ~50 GB for 1000 paths and their reverse complements with 10 million nodes each). The files are deleted when the merging proceeds to the next input.

Temporary files are deleted when VG exits or fails in a controlled way. If VG crashes, the temporary files may remain.

Temporary directory can be specified with option `-d` / `--temp-dir`. If the option is not specified, VG tries to determine it using environment variables `TMPDIR`, `TMP`, `TEMP`, `TEMPDIR`, and `USERPROFILE` (in that order). If none of the variables is defined, VG defaults to `/tmp`.

## GBWT construction parameters

New GBWT indexes are built in steps 1 and 4. The construction uses the following computational parameters:

* `--buffer-size N`: Use a buffer of `N` million nodes for each construction job (default 100). The buffers typically require 8`N` MiB for each construction job. For best performance, buffer size should be at least an order of magnitude larger than the length of the paths.
* `--id-interval N`: Sample path at one out of `N` nodes (default 1024). This is a time-space trade-off. The samples use space proportional to 1/`N`, while `locate()` takes time proportional to `N`. The default is intended for 1000GP indexes, where the samples take similar space to the GBWT itself.

## Multithreading

Some GBWT construction options involve multiple non-overlapping construction jobs. These include:

* VCF input (`-v` / `--vcf-input`)
* GFA input (`-G` / `--gfa-input`)
* Alignment input (`-A` / `--alignment-input`)
* Local haplotypes (`-l` / `--local-haplotypes`)
* Greedy path cover (`-P` / `--path-cover`)

Each job uses two threads, but one thread is usually idle most of the time. The number of parallel jobs can be set with the following option:

* `--num-jobs N`: Run `N` parallel construction jobs. The default is half of the number of logical CPU cores.

Parallel GBWT merging (`-b` / `--parallel`) and r-index construction (`-r` / `--r-index`) extract all paths from a GBWT index using multiple parallel search threads. The following option sets the number of search threads:

* `--num-threads N`: Use `N` parallel search threads. The default is the number of logical CPU cores.

# GBWT construction (step 1)

Construction requires an output GBWT (`-o` / `--output`).

## Construction from phased VCF files

Construction from VCF input requires an input graph (`-x` / `--xg-name`).

**Example:** 1000GP GBWT construction.
```
# Combine multiple input graphs built with `vg construct -a`.
vg index -x graph-with-alts.xg -L $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done)

# Build the GBWT using 14 parallel jobs. This requires ~200 GiB memory. Construction
# time is bounded by the time required for indexing chr2.
vg gbwt -x graph-with-alts.xg -o 1000gp.gbwt --preset 1000gp --num-jobs 14 -v \
    $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vcf.gz; done)
```

Option `-v` / `--vcf-input` enables construction from phased VCF files. Input args are now interpreted as VCF files instead of GBWT files and each contig must be present in at most one VCF file. The VCF files must the ones used for building the graph or a subset of them. The input graph must contain variant information (often called alt paths) created by `vg construct` option `-a`. An XG index will store the alt paths if it is built with `vg index` option `-L`. (Note that this XG index can be several times larger than an index without alt paths.)

If the construction creates multiple jobs (see below), the resulting temporary GBWTs will automatically be merged in step 2 using the fast algorithm.

### VCF parsing options

* `--ignore-missing`: Do not warn when variants encountered in the VCF file are missing from the input graph.
* `--actual-phasing`: By default, GBWT construction treats unphased homozygous genotypes as phased. With this option, they will remain unphased and create phase breaks in the paths.
* `--force-phasing`: Randomly phase unphased genotypes.
* `--discard-overlaps`: If a haplotype contains overlapping alternate alleles and the overlap cannot be resolved, replace the second alternate allele with the reference allele instead of creating a phase break.
* `--batch-size N`: Generate paths in batches of `N` samples (default 200). Each construction job will buffer the paths generated from the current batch until the haplotype is finished or a phase break occurs. If path length is `M` nodes, buffering `N` diploid samples typically takes around 8`MN` bytes for that job.

With options `--force-phasing` and `--discard-overlaps`, the generated haplotypes will generally be chromosome-length.

The following options are rarely necessary:

* `--sample-range X-Y`: Index only samples in range `X` to `Y` (inclusive, 0-based).
* `--rename V=P`: VCF contig `V` is the same as reference path `P` in the input graph (may repeat). By default, contig names are assumed to match path names.
* `--vcf-variants`: The names of alt paths in the input graph are based on VCF contig names instead of reference path names.
* `--vcf-region C:X-Y`: Restrict the VCF contig with name `C` to region `X-Y` (inclusive, 1-based; may repeat). This only makes sense if the graph was built with a similar restriction.
* `--exclude-sample X`: Do not index the sample with name `X` (may repeat). This is generally faster than removing the paths in step 3.

### Presets

Presets replace the default GBWT construction parameters and VCF parsing options. Preset `X` can be chosen with option `--preset X` and it can be further modified with subsequent command line arguments.

The following presets are currently available:

* `1000gp`: Generate chromosome-length haplotypes from 1000GP VCF files. Corresponds to `--buffer-size 200 --batch-size 100 --force-phasing --discard-overlaps`.

### Construction jobs

The construction will automatically create one or more jobs for each VCF file, each of them corresponding to one or more contigs (non-alt paths in the input graph). The size of a job is the total length of the paths in it (in nodes), and the maximum size of a job is the length of the longest path in the graph. By default, contigs are assigned to jobs using a first-fit heuristic in decreasing order by length. This can be overridden with option `--inputs-as-jobs`, which creates one job for each VCF file.

## Construction from GFA format

**Example:** GBWT of W-lines.
```
# Build a GBWT of the walks in the GFA file.
vg gbwt -o walks.gbwt -G walks.gfa
```

**Example:** GBWT of P-lines.
```
# Build a GBWT of the paths in the GFA file.
# Parse metadata from path names of the form <sample>_<contig>_<haplotype>.
vg gbwt -o paths.gbwt --path-regex "(.*)_(.*)_(.*)" --path-fields _SCH -G paths.gfa
```

A GFA file can be converted into a GBWT index (or a GBZ graph; see step 5) with option `-G` / `--gfa-input`. This construction option requires one input arg. The construction will convert W-lines or P-lines into GBWT paths. If both line types are present, the P-lines will be interpreted as generic paths. Generic paths will be stored with sample name `_gbwt_ref` and using the path name as contig name.

If GFA header contains an `RS` tag (e.g. `RS:Z:GRCh38 CHM13`), vg will consider the paths corresponding to the listed samples reference paths. See [[File Formats]] for further information.

When a GBZ graph is converted into another graph type with `vg convert`, all paths are included by default. Haplotype paths can be excluded with option `--drop-haplotypes`.

GFA parsing will automatically select an appropriate buffer size for GBWT construction. This can be overridden by setting `--buffer-size` manually.

### GFA parsing options

* `--max-node N`: Chop segments longer than `N` bp (default 1024, use 0 to disable).
* `--ext-fasta FILE`: Read external sequences from FASTA file `FILE`. Used for building GBZ version 4 with deduplicated sequences. Disables `--max-node`. See [Sequence deduplication in GBZ version 4](https://github.com/vgteam/vg/wiki/Sequence-deduplication-in-GBZ-version-4) for further details.
* `--path-regex X`: Parse metadata from path names using regex `X` (default `.*`).
* `--path-fields X`: Map regex submatches to these fields (default `S`).
* `--translation FILE`: Write the segment to node translation table to `FILE`. A translation table is generated if the segments have string names or if they have to be chopped into multiple nodes.

### Parsing metadata from path names

When indexing P-lines (with no W-lines in the file), GBWT metadata is parsed from path names using the regular expression specified by option `--path-regex`. The path name is recursively split into submatches corresponding to parts of the regex enclosed by parentheses. The tree of submatches, with the entire path name as the root, is traversed in preorder. The submatches are assigned to GBWT metadata fields according to the string specified by option `--path-fields`. 

Metadata fields (case insensitive):
* `S`: Sample name (string).
* `C`: Contig name (string).
* `H`: Haplotype / phase identifier (integer).
* `F`: Fragment identifier / running count (integer).
* Other: Ignore this field.

In the above example, path names of the form `<sample>_<contig>_<haplotype>` are parsed using options
`--path-regex "(.*)_(.*)_(.*)"` and `--path-fields _SCH`.

Each GBWT path must have a unique name based on the metadata fields. If the fragment indentifier field `F` is left unspecified, paths with otherwise identical metadata will be disambiguated by automatically assigned fragment identifiers.

### Construction jobs

GBWT construction from GFA starts by partitioning the graph into weakly connected components. The components are sorted by minimum node ids. Large components become separate jobs, while consecutive small components are combined into larger jobs. The jobs are started from the largest to the smallest (by the number of nodes), and the resulting GBWTs are automatically merged in the original order using the fast algorithm (see step 2).

## Extracting GBWT from a GBZ file / manipulating GBZ graphs

**Example:**
```
# Extract the GBWT index from a GBZ file.
vg gbwt -o graph.gbwt -Z graph.gbz
```

The GBWT index in a GBZ file can be extracted with option `-Z` / `--gbz-input`. This construction option requires one input arg. See step 5 for writing the modified GBZ graph.

The segment to node translation table can also be extracted with option `--translation FILE`.

## Construction from embedded paths

Construction from embedded paths requires an input graph (`-x` / `--xg-name`).

**Example:**
```
# Build a GBWT of the embedded (reference) paths with each path as a contig in
# the GBWT metadata.
vg gbwt -x graph.xg -o ref-paths.gbwt -E
```

The embedded paths in a graph can be indexed as GBWT paths with option `-E` / `--index-paths`. This construction option does not use input args. Path metadata is respected. 

## Construction from GAF/GAM files

Construction from GAF/GAM input requires an input graph (`-x` / `--xg-name`).

**Example:**

```
# Build a GBWT of the alignments in the GAF files.
vg gbwt -x graph.xg -o alignments.gbwt -A aln1.gaf aln2.gaf
```

The paths corresponding to alignments can be converted to paths and stored in a GBWT index with option `-A`/ `--alignment-input`. Multiple alignment files can be given as input args, but they will be processed sequentially. The default input format is GAF. Alignment files in the GAM format can be indexed with option `--gam-format`.

This option can be parallelized using option `--num-jobs`. The behavior is different from other GBWT construction options. With other inputs, the total number of jobs depends on the weakly connected components in the graph, and `--num-jobs` specifies how many jobs will be run in paralllel. With alignment input, `--num-jobs` has two effects:

* Number threads used for reading the input files.
* Approximate total number of GBWT construction jobs. The actual number of jobs will depend on the weakly connected components.

All jobs will run in parallel, because reads assigned to any job can arrive at any time, and we do not want to do multiple passes over the input. The total number of threads used will be at most `--num-jobs` plus the actual number of construction jobs.

**Note:** Because parallelization depends largely on all construction jobs being active at the same time, it works best when the reads are shuffled. With sorted reads, only one construction job is active at once, while the other jobs remain idle.

# Merging GBWT indexes (step 2)

There are multiple algorithms for merging GBWT indexes. The insertion and parallel algorithms work with any input GBWTs, while the fast algorithm requires that node identifiers do not overlap between the inputs.

Merging requires an output GBWT (`-o` / `--output`).

## Insertion algorithm

**Example:**
```
# Merge three batches of haplotypes into a single index.
vg gbwt -o merged.gbwt -m batch1.gbwt batch2.gbwt batch3.gbwt
```

Multiple input GBWTs can be merged into a single index with option `-m` / `--merge`. The default (insertion) algorithm uses the first input as the base index. It then loads the subsequent inputs one by one, extracts the paths from them, and inserts them into the base index using the construction algorithm. This is somewhat slower than building the indexes in the first place. Hence the largest index should be used as the base index.

## Fast merging of non-overlapping indexes

**Example:**
```
# Merge GBWTs of individual chromosomes into a single index.
vg gbwt -o all.gbwt -f $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.gbwt; done)
```

If each input GBWT uses separate node identifiers, they can be merged quickly with option `-f`/ `--fast`. This is usually the case when the input GBWTs are over separate chromosomes. The fast algorithm is automatically used when the construction from input VCFs creates multiple jobs.

## Parallel merging of overlapping indexes

**Example:**
```
# Merge three batches of haplotypes into a single index.
vg gbwt -o merged.gbwt -b batch1.gbwt batch2.gbwt batch3.gbwt
```

Parallel merging algorithm can be used with option `-b` / `--parallel`. It is primarily intended for merging large GBWTs that already contain thousands of human haplotypes. The algorithm uses the first input as the base index. Then, for each subsequent input, it first extracts all paths from the index, searches simultaneously for them in the base index, and writes the rank array into a number of temporary files. Then it launches a number of merge jobs that stream the rank array from the files and use the information for interleaving the two GBWTs.

### Parallel merging options

* `--chunk-size N`: Search in chunks of `N` sequences (default 1). Each path is represented using two sequences. If the paths are short (e.g. alignments), larger chunk size may increase speed.
* `--pos-buffer N`: Use `N` MiB position buffers for each search thread (default 64).
* `--thread-buffer N`: Use `N` MiB thread buffers for each search thread (default 256). The compressed thread buffers should be several times larger than the uncompressed position buffers.
* `--merge-buffers N`: Merge 2^`N` thread buffers into one file per merge job (default 6). Larger numbers increase memory usage and make the temporary files larger. Smaller numbers create more temporary files and may make the merge jobs slower.
* `--merge-jobs N`: Run `N` parallel merge jobs. The default `M`/2 jobs on a system with `M` logical CPU cores, but no more than 4 jobs.

# Path cover GBWTs (step 4)

This step builds a GBWT based on artificially generated paths. The path generation algorithm is similar to the one used in the Pan-genome Seed Index (PSI). We generate `N` paths for each component in the graph, starting each from an arbitrary node with the highest priority. We extend the path greedily, always choosing the extension with the highest priority. See the comments in the [header](https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/path_cover.h) for further details.

Note that this is a greedy algorithm for a maximum coverage problem. We try to cover as many nodes as possible with the `N` paths while taking the priorities into account, but some nodes may not be covered.

## Path cover options

Path cover generation requires an input graph (`-x` / `--xg-name`), an output GBWT (`-o` / `--output`), and one algorithm. Path cover options can also use a GBZ graph (`-Z` / `--gbz-input`) instead of an input graph.

* `-a` / `--augment-gbwt`: Augment the input GBWT with a greedy path cover of components with no paths.
* `-l`/ `--local-haplotypes`: Create a path cover based on sampling local haplotypes in the same proportions as in the input GBWT.
* `-P` / `--path-cover`: Create a greedy path cover of all components.
* `-n N` / `--num-paths N`: Generate `N` paths for each component (default 16 for most options).
* `-k K` / `--context-length K`: Use subpaths of length `K` for determining the priority of extensions.
* `--pass-paths`: Add named paths (e.g. reference paths) from the graph to the path cover.

## Greedy path cover

**Example:**
```
# Generate a greedy cover with 16 paths per component.
vg gbwt -x graph.xg -o greedy-cover.gbwt -P
```

The basic greedy path cover algorithm (option `-P` / `--path-cover`) assumes that each path in the graph is equally likely. High-priority nodes and subpaths are those with the lowest coverage in the generated paths so far.

Reference paths and most generic paths are used in the path cover, but alt allele paths created by `vg construct`, and any haplotypes stored as paths in the graph, are ignored.

Greedy path cover does not use input GBWTs.

## Sampling local haplotypes

**Example:** Basic usage.
```
# Generate 64 paths per component by sampling the local haplotypes proportionally.
vg gbwt -x graph.xg -o sampled.gbwt -l haplotypes.gbwt
```

**Example:** From GBZ to GBZ.
```
# Generate 64 paths per component by sampling the local haplotypes proportionally.
vg gbwt -g haplotypes.gbz --gbz-format -l -Z graph.gbz
```

The sampling algorithm (option `-l` / `--local-haplotypes`) samples the local haplotypes proportionally. If the input GBWT contains paths for the current component, the highest priority is given to the nodes and subpaths with the highest ratio
```
  true_frequency / (sampled_frequency + 1)
```
so far. If there are no paths, the algorithm generates a greedy path cover for the component.

Sampling requires one input GBWT. The default number of generated paths is `N` = 64.

## Path cover of missing components

**Example:** Simple augmentation.
```
# Augment the GBWT with a greedy path cover of missing components.
vg gbwt -x graph.xg -o augmented.gbwt -a haplotypes.gbwt
```

**Example:** Build and augment.
```
# Combine multiple input graphs built with `vg construct -a` and a decoy graph.
vg index -x graph-with-alts.xg -L $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done) decoy.vg

# Build the GBWT using 14 parallel jobs. Then augment it with a path cover of the decoy graph.
vg gbwt -x graph-with-alts.xg -o 1000gp.gbwt --preset 1000gp --num-jobs 14 -v -a \
    $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vcf.gz; done)
```

The augmentation algorithm (option `-a` / `--augment-gbwt`) augments the input GBWT with a greedy path cover of graph components without paths.

Augmentation requires one input GBWT.

# Other steps

## Altering the GBWT (step 3)

### Removing a sample

**Example:** Remove a sample from a GBWT index.
```
# Remove sample NA12878 from the GBWT.
vg gbwt -o removed.gbwt -R NA12878 1000gp.gbwt
```

**Example:** Remove a sample from a GBZ graph.
```
# Extract the GBWT index from the graph.
vg gbwt -o graph.gbwt -Z graph.gbz

# Remove the sample and write the output in GBZ format.
vg gbwt -R NA12878 -g removed.gbz --gbz-format -x graph.gbz graph.gbwt
```

Option `-R X` / `--remove-sample X` removes all paths corresponding to sample name `X` from the input GBWT (may repeat).

Removing samples requires one input GBWT and an output GBWT (`-o` / `--output`). Removing a sample from a GBZ graph requires two steps, as the GBWT index stored in a GBZ graph cannot be modified without breaking the graph.

### Setting tags

**Example:**
```
# Use CHM13 as the reference in a GBWT index
vg gbwt --set-tag "reference_samples=CHM13" -o output.gbwt graph.gbwt

# Use CHM13 as the reference in a GBZ graph
vg gbwt -Z --set-tag "reference_samples=CHM13" --gbz-format -g output.gbz graph.gbz
```

Option `--set-tags K=V` sets the value of GBWT tag `K` to `V` (may repeat).

Setting tags requires one input GBWT and an output GBWT (`-o` / `--output`).

See [[Changing references]] for more information on the `reference_samples` tag and why the `#` character is reserved and cannot be used here.

### Setting reference samples

**Example:**
```
# Use samples GRCh38 and CHM13 as references in a GBZ graph
vg gbwt --set-reference GRCh38 --set-reference CHM13 --gbz-format -g output.gbz -Z graph.gbz
```

It is more convenient to set reference samples directly with option `--set-reference sample`. The option clears any existing reference samples, and it can be repeated to set multiple references. Internally, option `--set-reference` uses the same mechanism as option `--set-tag`.

Setting a reference sample requires one input GBWT and an output GBWT.

## GBZ construction (step 5)

We can build a GBZ graph corresponding to the final GBWT with option `-g X` / `--graph-name X` and write it to file `X`. The final GBWT is either the output GBWT if other options require it or the only input GBWT otherwise. As a GBZ graph also includes the GBWT index, option `-o X` / `--output X` is ignored and unnecessary.

GBZ construction requires one input GBWT and a graph, (`-x` / `--xg-name`), GFA input (`-G` / `--gfa-input`), or GBZ input (`-Z` / `--gbz-input`).

### Simple GBZ construction

**Example:**
```
# Build a GBZ based on the input GBWT.
vg gbwt -x graph.xg -g graph.gbz haplotypes.gbwt
```

### Proportional sampling and GBZ construction

**Example:**
```
# Sample the local haplotypes proportionally and build a GBZ based on the sampled GBWT.
vg gbwt -x graph.xg -g sampled.gbz -l haplotypes.gbwt
```

### GBZ construction from GFA input

**Example:**
```
# Build a GBZ graph from GFA input.
vg gbwt -g graph.gbz -G graph.gfa
```

### GBZ construction from GFA input with deduplicated sequences

**Example:**
```
# Build a GBZ graph from GFA input, with some sequences stored externally.
vg gbwt -g graph.gbz --ext-fasta superstrings.fa --gbz-version 4 -G graph.gfa
```

This example requires vg **version 1.80.0**.

### Building a Useful GBZ

Many times, you will want a single do-everything GBZ file, which contains haplotypes from a set of samples, as well as the generic or reference paths from a base graph. In order to accomplish this, you need to make two separate GBWT files, one for the haplotypes and one for the graph's paths, and then combine them together before building the GBZ.

**Example:**
```
# Prepare a graph
vg construct -m 1000 -r test/small/x.fa -v test/small/x.vcf.gz -a >x.vg
# Prepare the GBWT of haplotypes
vg gbwt -x x.vg -v test/small/x.vcf.gz -o x.gbwt

# Prepare an additional GBWT of the graph's embedded paths
vg gbwt -x x.vg -E -o x.paths.gbwt
# Combine into one GBWT
vg gbwt -m x.gbwt x.paths.gbwt -o x.combined.gbwt
# Produce a GBZ which contains both haplotypes *and* the original graph's embedded paths.
vg gbwt -x x.vg x.combined.gbwt --gbz-format -g x.gbz
```

### Stable graph names (pggname)

Newly constructed GBZ graphs will have [stable graph names](https://github.com/jltsiren/pggname). This information will propagate to (some) other file types, and some vg subcommands use it for determining if the input files are compatible. Option `--set-pggname` can be used for computing the name for an existing graph.

**Example:**
```
# Compute the stable graph name for an existing GBZ graph.
vg gbwt -g graph.gbz --set-pggname -Z graph.gbz
```

When GBZ construction creates a subgraph of an existing graph, and the supergraph has a stable name set, the relationship will be stored in the subgraph. Starting from **version 1.75.0**, it is possible to mark such subgraph relationships manually with option `--subgraph-of`.

**Example:**
```
# Set pggname in the supergraph, if necessary
vg gbwt --set-pggname -Z supergraph-input.gbz -g supergraph-output.gbz

#Set pggname and a subgraph relationship in the subgraph
vg gbwt --subgraph-of supergraph-output.gbz  -Z subgraph-input.gbz -g subgraph-output.gbz
```

### GBZ versions

GBZ versions 2 and 3 improve compression over the original file format. GBZ version 4 reduces the size of in-memory graphs with repetitive sequence content (such as unaligned centromeres), assuming that the sequences have been deduplicated. VG can read GBZ version 2 since vg **version 1.72.0**, GBZ version 3 since vg **version 1.77.0**, and GBZ version 4 since vg **version 1.80.0**. Default GBZ output is version 1 before vg **version 1.72.0** and version 2 since it.

VG **version 1.74.0** introduced option `--gbz-v1` for writing GBZ version 1. VG **version 1.77.0** deprecated it and replaced it with option `--gbz-version` for specifying the desired version.

**Example:**
```
# Convert a GBZ file to version 1
vg gbwt -Z graph.gbz -g graph-v1.gbz --gbz-version 1
```

## R-index construction (step 6)

**Example:**
```
# Build an r-index for the input GBWT.
vg gbwt -r haplotypes.ri haplotypes.gbwt
```

We can build an r-index corresponding to the final GBWT with option `-r X` / `--r-index X` and write it to file `X`. The final GBWT is either the output GBWT if other options require it or the only input GBWT otherwise. The r-index requires the final GBWT. It does not work without it or with other GBWT indexes.

R-index construction requires one input GBWT.

## Metadata output (step 7)

There are several options for printing metadata from the input GBWT to stdout.

* `M` / `--metadata`: Print basic metadata information.
* `C` / `--contigs`: Print the total number of contigs.
* `H` / `--haplotypes`: Print the total number of haplotypes.
* `S` / `--samples`: Print the total number of samples.
* `L` / `--list-names`: When used with `-C` or `-S`, prints the names of the contigs or the samples instead of the total.
* `T` / `--thread-names`: Print the names of all paths.
* `--tags`: Print all GBWT tags.

Metadata output requires one input GBWT.

## Path extraction (step 8)

These options extract paths from the input GBWT. They work even when the GBWT index has been built without metadata.

* `-c` / `--count-threads`: Print the total number of paths to stdout.
* `-e X` / `--extract X`: Extract the paths as `sdsl::int_vector_buffer<0>` to file `X`. This format can be used by the `build_gbwt` tool included in the GBWT repository.

Path extraction requires one input GBWT.
