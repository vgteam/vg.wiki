% vg(1)  | Variation Graph Toolkit


NAME
====
vg - variation graph tool, vg version v1.79.0 "Rooter".


DESCRIPTION
====

[vg](https://github.com/vgteam/vg) is a toolkit for variation graph data structures, interchange formats, alignment, genotyping, and variant calling methods.

For more in-depth explanations of tools and workflows, see the [general wiki page](https://github.com/vgteam/vg/wiki).





SYNOPSIS
====

- **Graph construction and indexing**
    See the [wiki page](https://github.com/vgteam/vg/wiki/File-Types) for an overview of file types.
    - [`vg autoindex`](#autoindex): automatically construct a graph and indexes for a specific workflow (e.g. giraffe, rpvg). [wiki page](https://github.com/vgteam/vg/wiki/Automatic-indexing-for-read-mapping-and-downstream-inference)
    - [`vg construct`](#construct): manually construct a graph from a reference and variants. [wiki page](https://github.com/vgteam/vg/wiki/Construction)
    - [`vg gbwt`](#gbwt): manually build and manipulate GBWTs and indexes (GBWTgraph, GBZ, r-index). [wiki page](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand)
    - [`vg haplotypes`](#haplotypes): haplotype sample a graph. Recommended for mapping with giraffe. [wiki page](https://github.com/vgteam/vg/wiki/Haplotype-Sampling)
    - [`vg index`](#index): manually build individual indexes (xg, distance, GCSA, etc). [wiki page](https://github.com/vgteam/vg/wiki/Index-Construction) 
    - [`vg minimizer`](#minimizer): manually build a minimizer index for mapping. 
    - [`vg rna`](#rna): construct splicing graphs and pantranscriptomes. [wiki page](https://github.com/vgteam/vg/wiki/Transcriptomic-analyses). Also see [rpvg](https://github.com/jonassibbesen/rpvg) 
- **Read mapping**
    - [`vg giraffe`](#giraffe): fast haplotype-aware short read alignment. [wiki page](https://github.com/vgteam/vg/wiki/Mapping-short-reads-with-Giraffe)
    - [`vg giraffe-server`](#giraffe-server): load Giraffe indexes once and map or surject reads streamed on stdin.
    - [`vg map`](#map): MEM-based read alignment.
    - [`vg mpmap`](#mpmap): splice-aware multipath alignment of short reads. [wiki page](https://github.com/vgteam/vg/wiki/Multipath-alignments-and-vg-mpmap)
- **Downstream analyses**
    - [`vg call`](#call): call or genotype VCF variants. Uses [vg pack](#pack). [wiki page](https://github.com/vgteam/vg/wiki/SV-Genotyping-and-variant-calling)
    - [`vg deconstruct`](#deconstruct): create a VCF from variation in the graph. [wiki page](https://github.com/vgteam/vg/wiki/VCF-export-with-vg-deconstruct)
    - [`vg depth`](#depth): calculate path coverage depth or aggregate alignment coverage Also see [vg pack](#pack)
    - [`vg pack`](#pack): convert alignments to a compact coverage index. Used with [vg call](#call)
    - [`vg primers`](#primers): filter primers based on variation in a graph. [wiki page](https://github.com/vgteam/vg/wiki/Primer-Filter)
    - [`vg unitigs`](#unitigs): cover the haplotype k-mers of a graph with walks, for scanning with linear tools.
- **Working with read alignments**
    - [`vg augment`](#augment): embed alignments into a graph.
    - [`vg filter`](#filter): filter alignments by properties.
    - [`vg gamcompare`](#gamcompare): compare GAM-format alignments to a truth.
    - [`vg gampcompare`](#gampcompare): compare [GAMP-format alignments](https://github.com/vgteam/vg/wiki/Multipath-alignments-and-the-GAMP-format) to a truth.
    - [`vg gamsort`](#gamsort): sort a GAM/GAF file or index a sorted GAM file.
    - [`vg sim`](#sim): simulate reads from a graph. [wiki page](https://github.com/vgteam/vg/wiki/Simulating-reads-with-vg-sim)
- **Graph and read statistics**
    - [`vg chains`](#chains): get top-level chains from graph. [wiki page](https://github.com/vgteam/vg/wiki/Snarls-and-chains)
    - [`vg dotplot`](#dotplot): get dotplot matrix for paths in graph.
    - [`vg filter`](#filter): get stats about alignments (use `--tsv-out`).
    - [`vg gbwt`](#gbwt): get stats about a GBWT. [wiki page](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand)
    - [`vg paths`](#paths): get stats about the paths. [wiki page](https://github.com/vgteam/vg/wiki/Path-Metadata-Model)
    - [`vg snarls`](#snarls): get a list of snarls within the graph. [wiki page](https://github.com/vgteam/vg/wiki/Snarls-and-chains)
    - [`vg stats`](#stats): get stats about the graph.
- **Manipulating a graph**
    - [`vg annotate`](#annotate): annotate a graph or alignments.
    - [`vg circularize`](#circularize): connect head and tail nodes to circularize paths.
    - [`vg clip`](#clip): remove variation from a graph.
    - [`vg combine`](#combine): merge graphs into a combined graph. Useful for per-chromosome graphs.
    - [`vg dedup`](#dedup): chop long nodes so that repeated sequence can be stored once.
    - [`vg mask`](#mask): N-mask regions of a graph.
    - [`vg mod`](#mod): filter, transform, and edit the graph.
    - [`vg gbwt`](#gbwt): manipulate GBWTs and associated indexes. [wiki page](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand)
    - [`vg ids`](#ids): manipulate graph node ids.
    - [`vg paths`](#paths): manipulate paths in a graph. [wiki page](https://github.com/vgteam/vg/wiki/Path-Metadata-Model)
    - [`vg prune`](#prune): prune the graph for GCSA2 indexing.
    - [`vg simplify`](#simplify): simplify graph by removing small leaf sites or rare variants.
- **Conversion between formats**
    - [`vg convert`](#convert): convert between handle graph formats and GFA, and between alignment formats.
    - [`vg inject`](#inject): project alignments on a linear reference onto a graph (bam/sam/cram->gam/gaf).
    - [`vg paths`](#paths): extract a fasta from a graph. [wiki page](https://github.com/vgteam/vg/wiki/Linear-references-and-vg)
    - [`vg surject`](#surject): project alignments on a graph onto a linear reference (gam/gaf->bam/sam/cram).
    - [`vg vectorize`](#vectorize): export GAM alignments to other vector formats.
    - [`vg view`](#view): convert between non-handle graph formats and alignment formats (dot, json, turtle...).
- **Subgraph extraction**
    - [`vg chunk`](#chunk): split a graph and/or alignment into smaller chunks.
    - [`vg find`](#find): use an index to find nodes, edges, kmers, paths, or positions.
    - [`vg paths`](#paths): subset a graph to keep or remove particular paths.
    - [`vg trace`](#trace): extract (sub-)haplotypes from a graph.
- **Extremely specific analyses** (i.e. don't use unless you know what you're doing)
    - [`vg align`](#align): run highly configurable alignment of a single sequence.
    - [`vg cluster`](#cluster): run only the seed-clustering step of an alignment.
    - [`vg zipcode`](#zipcode): test zipcode functionality on given GAM reads.
- **Developer tools**
    - [`vg benchmark`](#benchmark): run basic graph benchmarks.
    - [`vg bench-dist-query`](#bench-dist-query): run distance indexing benchmarks.
    - [`vg describe`](#describe): determine file format of input. [wiki page](https://github.com/vgteam/vg/wiki/File-Types)
    - [`vg help`](#help): display all subcommands.
    - [`vg test`](#test): run unit tests.
    - [`vg validate`](#validate): check if a graph is well-formed.
    - [`vg version`](#version): display current version number.





COMMANDS
====
<a id="align"/>

## align: local alignment


```
usage: vg align [options] <graph.vg> >alignments.gam
options:
  -s, --sequence STR       align STR to the graph using partial order alignment
  -Q, --seq-name STR       name the sequence using this value
  -j, --json               output alignments in JSON format (default GAM)
  -m, --match N            use this match score [1]
  -M, --mismatch N         use this mismatch penalty [4]
      --score-matrix FILE  use this 5x5 integer substitution scoring matrix
  -g, --gap-open N         use this gap open penalty [6]
  -e, --gap-extend N       use this gap extension penalty [1]
  -T, --full-l-bonus N     use this bonus for full length alignments [5]
  -b, --banded-global      use the banded global alignment algorithm
  -p, --pinned             pin the (local) alignment traceback to
                           the optimal edge of the graph
  -L, --pin-left           pin first instead of last bases of the graph/sequence
  -w, --between POS,POS    align the sequence between the two positions,
                           specified as node ID, + or -, offset
  -r, --reference STR      don't use a graph: run SSW alignment between -s / -r
  -D, --debug              print out score matrices and other debugging info
  -h, --help               print this help message to stderr and exit

```


<a id="annotate"/>

## annotate: annotate alignments with graphs and graphs with alignments


```
usage: vg annotate [options] >output.{gam,vg,tsv}
graph annotation options:
  -x, --xg-name FILE     XG index or graph to annotate (required)
  -b, --bed-name FILE    BED file to convert to GAM (may repeat)
  -f, --gff-name FILE    GFF3 file to convert to GAM (may repeat)
  -g, --ggff             output GGFF subgraph annotation file
                         instead of GAM (requires -s)
  -F, --gaf-output       output in GAF format rather than GAM
  -s, --snarls FILE      snarls to expand GFF intervals into
alignment annotation options:
  -a, --gam FILE         alignments to annotate (required)
  -x, --xg-name FILE     XG index of the graph against which the
                         alignments are aligned (required)
  -p, --positions        annotate alignments with reference positions
  -m, --multi-position   annotate alignments with multiple reference positions
  -l, --search-limit N   when annotating with -p, search this far for paths, or
                         -1 to not search [0 (auto from read length)]
  -b, --bed-name FILE    annotate alignments with overlapping region names
                         from this BED (may repeat)
  -n, --novelty          output TSV table with header
                         describing how much of each Alignment is novel
  -P, --progress         show progress
  -t, --threads N        use the specified number of threads
  -h, --help             print this help message to stderr and exit

```


<a id="augment"/>

## augment: augment a graph from an alignment


```
usage: vg augment [options] <graph.vg> [alignment.gam] > augmented_graph.vg
Embed GAM alignments into a graph to facilitate variant calling

general options:
  -i, --include-paths        merge paths implied by alignments into the graph
  -S, --keep-softclips       include softclips from alignments (cut by default)
  -B, --label-paths          use alignments only to label graph, not augment
  -Z, --translation FILE     save translations from augmented back to base graph
  -A, --alignment-out FILE   save augmented GAM reads
  -F, --gaf                  expect (and write) GAF instead of GAM
  -s, --subgraph             graph is a subgraph of the one used to create GAM.
                             ignore alignments with missing nodes
  -m, --min-coverage N       minimum coverage of a breakpoint required for it
                             to be added to the graph
  -c, --expected-cov N       expected coverage, used for memory tuning [128]
  -q, --min-baseq N          ignore edits with mean base quality < N
  -Q, --min-mapq N           ignore alignments with mapping quality < N
  -N, --max-n FLOAT          maximum fraction of N bases in an edit
                             for it to be included [0.25]
  -E, --edges-only           only edges implied by reads, ignoring edits
  -h, --help                 print this help message to stderr and exit
  -p, --progress             show progress
  -v, --verbose              print info and warnings about VCF generation
  -t, --threads N            number of threads (for 1st pass with -m or -q)
loci file options:
  -l, --include-loci FILE    merge all alleles in loci into the graph
  -L, --include-gt FILE      merge only alleles in called genotypes into graph

```


<a id="autoindex"/>

## autoindex: mapping tool-oriented index construction from interchange formats


```
usage: vg autoindex [options]
output:
  -p, --prefix PREFIX    prefix to use for all output [index]
  -w, --workflow NAME    workflow to produce indexes for (may repeat) [map]
                         {map, mpmap, rpvg, sr-giraffe, lr-giraffe, sampling}
input data:
  -r, --ref-fasta FILE   FASTA file with the reference sequence (may repeat)
  -v, --vcf FILE         VCF file with sequence names matching -r (may repeat)
  -i, --ins-fasta FILE   FASTA file with sequences of INS variants from -v
  -g, --gfa FILE         GFA file to make a graph from (uncompressed)
  -G, --gbz FILE         GBZ file to make indexes from
  -x, --tx-gff FILE      GTF/GFF file with transcript annotations (may repeat)
  -H, --hap-tx-gff FILE  GTF/GFF file with transcript annotations 
                         of a named haplotype (may repeat)
  -n, --no-guessing      do not guess that pre-existing files are indexes
                         i.e. force-regenerate any index not explicitly provided
configuration:
  -f, --gff-feature STR  GTF/GFF feature type (col. 3) to add to graph [exon]
  -a, --gff-tx-tag STR   GTF/GFF tag (in col. 9) for ID [transcript_id]
logging and computation:
  -T, --tmp-dir DIR      temporary directory to use for intermediate files
  -M, --target-mem MEM   target max memory usage (not exact, formatted INT[kMG])
                         [1/2 of available]
  -t, --threads NUM      number of threads [all available]
  -V, --verbosity NUM    log to stderr {0 = none, 1 = basic, 2 = debug}[1]
  -h, --help             print this help message to stderr and exit

```


<a id="bench-dist-query"/>

## bench-dist-query: benchmark distance query speed across multiple indexes


```
usage: vg bench-dist-query -g <graph.gbz> -d <index1.dist> [-d <index2.dist> ...] [options] >report.tsv
options:
  -g, --graph FILE         path to input GBZ graph file
  -d, --dist FILE          path to distance index file (repeatable)
  -q, --numQueries N       number of queries to run (default: 10000)
  -s, --save-queries FILE  save generated queries to FILE for reproducibility
  -Q, --load-queries FILE  load queries from FILE instead of generating new ones
  -p, --progress           show progress
  -h, --help               print this help message to stderr and exit

```


<a id="benchmark"/>

## benchmark: run and report on performance benchmarks


```
usage: vg benchmark [options] >report.tsv
options:
  -p, --progress         show progress
  -h, --help             print this help message to stderr and exit

```


<a id="call"/>

## call: call or genotype VCF variants


```
usage: vg call [options] <graph> > output.vcf
Call variants or genotype known variants

support calling options:
  -k, --pack FILE           supports created from vg pack for given input graph
  -m, --min-support M,N     min allele (M) and site (N) support to call [2,4]
  -e, --baseline-error X,Y  baseline error rates for Poisson model for small (X)
                            and large (Y) variants [0.005,0.01]
  -B, --bias-mode           use old ratio-based genotyping algorithm
                            as opposed to probablistic model
  -b, --het-bias M,N        homozygous alt/ref allele must have >= M/N times
                            more support than the next best allele [6,6]
read-likelihood calling options (all need --read-likelihood):
      --read-likelihood     genotype from the likelihood of the reads under
                            each genotype, instead of from pack support
      --preset NAME         set options to values suited to a read type;
                            options given explicitly keep their values:
                            ont: --read-phasing --regenotype --gap-open 1
                            --gap-extend 1 --mismap-min 0.05 --read-min-mapq 5
                            --insertion-nats 0.9 --hp-prior 20
                            --off-panel-indels 7,0.25,5
                            hifi: --read-phasing --regenotype --gap-open 1
                            --gap-extend 1 --mismap-min 0.05 --read-min-mapq 5
                            --insertion-nats -1.8 --hp-prior 0
                            --linkage-weight 1 --off-panel-indels 7,0.25,5
      --enumerate-support   take candidate alleles from read support, which
                            needs -k, rather than from the GBZ haplotypes
  read input (give one of --gam, --gaf-reads or --gaf-base; for many reads,
  such as a whole genome, --gaf-reads with --gaf-index is recommended):
      --gam FILE            read alignments in GAM format
      --gaf-reads FILE      read alignments in GAF format, all loaded into
                            memory unless --gaf-index is given
      --gam-index FILE      index of --gam (from vg gamsort -i), to fetch
                            reads as sites need them instead of loading them
                            all
      --gaf-index FILE      tabix index of --gaf-reads, to fetch reads from the
                            GAF file itself as sites need them, with no
                            GAF-Base database. --gaf-reads must be sorted
                            (vg gamsort -G), compressed with bgzip and
                            indexed with tabix -p gaf
      --gaf-base FILE       GAF-Base database of read alignments (gaf-base
                            construct, from a sorted GAF), queried as sites
                            need them through gaf-base batch, which must be
                            on the PATH
      --gaf-base-binary P   gaf-base executable to run [gaf-base]
      --read-window N       node-ID window for indexed read fetches
                            [16384 for --gaf-base and --gaf-index, 256 for
                            --gam-index]
      --read-min-mapq N     ignore reads with MAPQ below N [0]
  nested snarls:
      --nested              genotype nested snarls in records of their own,
                            not as part of the enclosing snarl's alleles [on]
      --no-nested           report variation inside nested snarls as part of
                            the enclosing snarl's alleles
      --group-candidates    choose a snarl's genotype over groups of its
                            alleles that differ only inside nested snarls,
                            then the alleles within the chosen groups [on]
      --no-group-candidates
                            choose a snarl's genotype over its alleles alone
      --atomize-blocks      write one record per separate difference between
                            a called allele and the reference, rather than one
                            per snarl [on]
      --no-atomize-blocks   write one record per snarl
  read scoring:
      --gap-open N          gap-open penalty for scoring reads [6]
      --gap-extend N        gap-extension penalty for scoring reads [1]
      --insertion-nats X    add X nats to a read's log-likelihood for each gap
                            where the read has bases the allele lacks [0]
      --optimal-pairing     pair a read's node visits with an allele's
                            optimally, rather than greedily
      --no-optimal-pairing  pair them greedily (default)
      --no-mismap-term      do not model the chance that a read is mismapped
      --mismap-max P        cap on the mismapping probability derived from a
                            read's MAPQ [0.95]
      --mismap-min P        floor on any read's mismapping probability [0.02]
      --depth-term W        weight of the term ln P(read count | genotype) in
                            the likelihood; 0 disables it [0.1]
      --depth-count-raw     count each read as one in the read-count term,
                            instead of as its chance of being correctly mapped
  linkage between sites:
      --linkage-weight W    weight of the linkage model, which favours runs of
                            genotypes that the -z/-g haplotypes carry; 0
                            disables it [2]
      --linkage-scale N     distance scale of linkage decay, in bp [10000]
      --linkage-prior F     exponent on the haplotypes' allele-frequency prior
                            [5]
      --linkage-mutation P  chance that a strand carries another allele than the
                            haplotype it copies, so that an allele no haplotype
                            carries is a mutation on one [0.003]
      --hp-prior F          exponent used instead of --linkage-prior where an
                            allele differs from the reference only in the
                            length of a homopolymer run; 0 disables it [0]
      --hp-prior-run N      shortest homopolymer run for --hp-prior [11]
      --no-phased           write unphased genotypes, without FORMAT/PS
      --phased              write phased genotypes, failing if the linkage
                            model cannot run [on when the linkage model runs]
  off-panel variants:
      --off-panel           also call SNVs and indels of 1-49 bp that no graph
                            walk spells, found as edits recurring in the reads
                            [on]
      --no-off-panel        do not call off-panel variants
      --off-panel-bar B     call a candidate whose ALT is on >= K fragments
                            and a fraction >= F of them, at GQ >= G and a
                            depth ratio (DR) <= D (D 0: no limit), with B
                            given as K,F,G[,D] [7,0.25,0,3]
      --off-panel-indels B  call an indel candidate whose ALT is on >= K
                            fragments and a fraction >= F of them, unless its
                            tract starts with a run of >= H of one base (H 0:
                            no limit; 1: no indels), with B given as K,F,H
                            [7,0.25,0]
  read-based phasing (reliable heterozygous sites are joined into a phase
  chain by the reads they share; other sites are phased from the chain):
      --read-phasing        phase heterozygous sites with the reads that span
                            them, not only with the haplotypes
      --no-read-phasing     phase with the haplotypes only (default)
      --phase-min-q N       minimum mean read confidence (phred) for a site to
                            join the phase chain
                            [9.5, or 8.5 under --optimal-pairing]
      --phase-break N       break the phase chain where the reads linking two
                            neighbouring sites give under N log10 units of
                            evidence [20]
      --phase-relink N      sites of the chain used on each side of a break to
                            decide how to rejoin it [10]
      --phase-hang N        sites of the chain used to phase a site outside
                            it: the nearest N/2+1 on each side [4]
      --phase-prior N       weight, in log10 units, of the haplotypes' phase
                            when phasing a site that is not in the chain, where
                            too few sites measure how often it is wrong [3]
      --phase-cap N         maximum evidence, in log10 units, from the reads
                            linking two sites, or phasing a site outside the
                            chain against one read-linked stretch of it; 0 for
                            no maximum [0]
      --phase-coherence F   minimum fraction of a site's reads that agree with
                            their phase at other sites, for the site to stay
                            in the phase chain; 0 disables the check [0.70]
      --phase-coh-rounds N  maximum rounds of removing incoherent sites from
                            the phase chain [2]
  re-genotyping (a read's strand log-odds, in nats, say which haplotype its
  other heterozygous sites place it on):
      --regenotype          re-genotype sites after phasing, weighting each
                            read toward the haplotype its other sites put it
                            on (needs --read-phasing)
      --no-regenotype       do not re-genotype sites (default)
      --regeno-temper N     scale on each read's strand log-odds; 0 leaves the
                            genotypes unchanged [fitted to the data]
      --regeno-passes N     rounds to run, each with one linkage pass,
                            counting the first, which comes before any
                            re-genotyping; stops early if genotypes stop
                            changing. 1 only reports what re-genotyping
                            would change [2]
      --regeno-ceiling N    scale on how far a read's haplotype probability
                            may move from 1/2; 1 means no limit [1]
      --no-regeno-haploid   at a nested site that only one haplotype carries,
                            do not down-weight reads whose strand log-odds
                            place them on the other haplotype
  anchors:
      --anchors-out FILE    write assembly anchors to FILE: the reads at each
                            genotyped snarl's boundaries, grouped by the
                            called allele they fit, and at points spaced
                            along unbranched node runs
      --anchors-het-only    write anchors only at heterozygous sites
      --anchors-leaf-only   write anchors only at leaf snarls
      --anchors-reads N     minimum reads per anchor [2]
      --anchors-min-gqn F   minimum site GQN for a site's anchors [0]
      --anchors-min-q F     minimum confidence (phred) of a read's placement
                            [0]
      --anchors-keep-off-call
                            keep reads whose best-fitting allele was not
                            called
      --anchors-end-new N   write a snarl's end anchor only if it has at least
                            N reads that its start anchor lacks [0]
      --anchors-fill N      also pin points every N bp inside unbranched node
                            runs longer than N bp; 0 turns this off [1000]
      --anchors-hom-split   with --read-phasing, split the reads at a
                            homozygous site into two haplotypes by their
                            strand log-odds
      --split-min-q N       minimum |strand log-odds|, tempered, for a read
                            to count as confidently placed when splitting [0.5]
      --split-min-side N    confidently placed reads needed on each haplotype
                            to split a homozygous site [10]
      --no-anchors-phase-hets
                            place reads at a heterozygous site by allele
                            match alone, not also by strand log-odds
      --no-off-ref-nesting  do not genotype chains off the reference just to
                            write their anchors
  mosaic:
      --mosaic-out FILE     write the genome as a mosaic of the -z/-g
                            haplotypes to FILE (implies --phased)
      --mosaic-break-unexplained
                            end a mosaic segment where no haplotype explains
                            a stretch, instead of continuing the flanking one
      --no-mosaic-nested    ignore nested sites, following each enclosing
                            site's haplotype through its nested snarls
      --no-mosaic-patch-gaps
                            leave a gap where no haplotype can be followed,
                            instead of filling it with the reference
  quality reporting (does not change genotypes):
      --no-share-quality    do not scale GQ by the fraction of reads the
                            called genotype explains (GQI is never scaled)
      --depth-quality A     scale GQ by exp(-A * |ln DR|) at records whose
                            alleles differ in length by 50 bp or more [0]
      --min-confidence X    set FILTER to lowconf on records with GQN below X;
                            0 disables it [0]
  debugging and evaluation:
      --flat-mixture        weight a genotype's haplotypes equally, instead of
                            by the reads each is expected to produce
GAF options:
  -G, --gaf                 output GAF genotypes instead of VCF
  -T, --traversals          output all candidate traversals in GAF
                            without doing any genotyping
  -M, --trav-padding N      extend each flank of traversals (from -T) with
                            reference path by N bases if possible
general options:
  -v, --vcf FILE            VCF file to genotype (must have been used
                            to construct input graph with -a)
  -a, --genotype-snarls     genotype every snarl, including reference calls
                            (use to compare multiple samples)
  -A, --all-snarls          genotype every snarl, nested ones included, each
                            independently of the snarl it is nested in
      --max-snarl-edges N   call a snarl's children instead of the snarl when
                            it has more than N edges; 0 for no limit
                            [0 with --read-likelihood and -z/-g, else 10000]
  -c, --min-length N        genotype only snarls with
                            at least one traversal of length >= N
  -C, --max-length N        genotype only snarls where
                            all traversals have length <= N
  -f, --ref-fasta FILE      reference FASTA
                            (required if VCF has symbolic deletions/inversions)
  -i, --ins-fasta FILE      insertions (required if VCF has symbolic insertions)
  -s, --sample NAME         sample name [SAMPLE]
  -r, --snarls FILE         snarls (from vg snarls) to avoid recomputing.
  -g, --gbwt FILE           only call genotypes present in given GBWT index
  -z, --gbz                 only call genotypes present in GBZ index
                            (applies only if input graph is GBZ; on by
                            default with --read-likelihood)
  -N, --translation FILE    node ID translation (from vg gbwt --translation)
                            to apply to snarl names in output
  -O, --gbz-translation     use the ID translation from the input GBZ to
                            apply snarl names to snarl names/AT fields in output
  -p, --ref-path NAME       reference path to call on (may repeat; default all)
  -P, --path-prefix NAME    call on all paths with this prefix (may repeat)
  -S, --ref-sample NAME     call on all paths with this sample
                            (cannot use with -p or -P)
  -o, --ref-offset N        offset in reference path (may repeat; 1 per path)
  -l, --ref-length N        override reference length for output VCF contig
  -d, --ploidy N            ploidy wherever --ploidy-bed, --ploidy-preset and
                            -R give none {1, 2} [2]
      --ploidy-bed FILE     the sample's ploidy by region, overriding -d and
                            -R, as a BED of CHROM START END PLOIDY with the
                            VCF contig name as CHROM, intervals that do not
                            overlap, and ploidy 0 for no calls
      --ploidy-preset NAME  the sample's ploidy by region from a BED built
                            into vg for one assembly and karyotype:
                            chm13v2.XY, chm13v2.XX, grch38.XY, grch38.XX,
                            grch37.ucsc.XY, grch37.ucsc.XX, grch37.b37.XY or
                            grch37.b37.XX (cannot use with --ploidy-bed)
  -R, --ploidy-regex RULES  comma-separated REGEX:PLOIDY rules, each giving
                            the ploidy of every reference path whose whole
                            name REGEX matches. The first matching rule wins,
                            and unmatched paths get the ploidy from -d.
      --top-down            support-based caller only: genotype nested
                            snarls after their parents, each child's
                            candidate alleles taken from its parent's genotype
      --bottom-up           genotype nested snarls before their parents
  -I, --chains              call chains instead of snarls (experimental)
  -L, --cluster F           merge called alt alleles whose length-weighted
                            similarity is >= F, so 1/2 of two effectively
                            identical alleles becomes 1/1 [1.0; experimental]
      --cluster-min-len N   apply -L only at sites whose longest allele, less
                            the prefix and suffix all alleles share, is at
                            least N bp; 0 for every site [50]
  -Y, --star-allele         support-based caller only: use * alleles for
                            spanning haplotypes (requires --top-down)
      --progress            show progress
  -t, --threads N           number of threads to use
  -h, --help                print this help message to stderr and exit

```


<a id="chains"/>

## chains: extract handles in top-level chains


```
usage: vg chains [options] graph input > output

Extracts handles in top-level chains from a distance index or a snarl file.

Output options:
  -o, --output FILE  write the output to FILE
  -b, --binary       output binary format (default)
  -g, --gfa          output GFA paths using jumps

Other options:
  -h, --help         print this help message to stderr and exit
  -p, --progress     report progress to stderr


```


<a id="chunk"/>

## chunk: split graph or alignment into chunks


```
usage: vg chunk [options] > [chunk.vg]
Splits a graph and/or alignment into smaller chunks

Graph chunks are saved to .vg files, read chunks are saved to .gam files,
and haplotype annotations are saved to .annotate.txt files, of the form
<BASENAME>-<i>-<region name or "ids">-<start>-<length>.<ext>.
The BASENAME is specified with -b and defaults to "./chunks".

For a single-range chunk (-p or -r), the graph data is sent to
standard output instead of a file.

options:
  -x, --xg-name FILE            use this graph or XG index to chunk subgraphs
  -G, --gbwt-name FILE          use this GBWT haplotype index
                                for haplotype extraction (for -T)
  -a, --aln-name FILE           chunk alignments instead of graph (may repeat)
  -g, --aln-and-graph           when used in combination with -a,
                                both alignments and graph will be chunked
  -F, --in-gaf                  -a alignment is a sorted bgzipped GAF, not GAM
path chunking:
  -p, --path TARGET             write the chunk in the specified path range
                                (0-based inclusive, multiple allowed)
                                TARGET=path[:pos1[-pos2]] to standard output
  -P, --path-list FILE          for all paths in line separated file, 
                                write chunks for each as in -p
  -e, --input-bed FILE          write chunks for (0-based end-exclusive) regions
  -S, --snarls FILE             write given path-range(s) and all snarls 
                                fully contained in them, as alternative to -c
id range chunking:
  -r, --node-range N:M          write the chunk for this node range to stdout
  -R, --node-ranges FILE        write the chunk for each node range in
                                (newline or whitespace separated) file
  -n, --n-chunks N              generate N id-range chunks, determined via XG
simple alignment chunking:
  -m, --aln-split-size N        split alignments (-a, sort/index not required)
                                up into chunks with at most N reads each
component chunking:
  -C, --components              create a chunk for each connected component.
                                If targets given with (-p, -P, -r, -R),
                                limit to components containing them
  -M, --path-components         create a chunk for each path
                                in the graph's connected component
GBZ chunking:
      --gbz                     input graph (-x) is GBZ, output format is GBZ
                                implies -C, ignores other options except -b
      --contig STR              output only components containing this contig
general:
  -s, --chunk-size N            create chunks spanning N bases
                                (or nodes with -r/-R) for all input regions.
  -o, --overlap N               overlap between chunks when using -s [0]
  -E, --output-bed FILE         write all created chunks to a BED file
  -b, --prefix BASENAME         write output chunk files [./chunk]
                                Files for chunk i will be named
                                <BASENAME>-<i>-<name>-<start>-<length>.<ext> 
  -c, --context-steps N         expand the context of the chunk N node steps [1]
  -l, --context-length N        expand the context of the chunk by N bp [0]
  -T, --trace                   trace haplotype threads in chunks
                                (and only expand forward from input coordinates)
                                Produces .annotate.txt file
                                with haplotype frequencies for each chunk.
      --no-embedded-haplotypes  don't load haplotypes from the graph. It is
                                possible to -T without any haplotypes available.
  -H, --haplotype-paths         also include haplotype paths in graph chunks.
                                Slow and memory-hungry on big graphs, since
                                every haplotype gets a position index.
  -f, --fully-contained         only return GAM alignments that are
                                fully contained within chunk
  -u, --cut-alignments          cut alignments to be fully within the chunk
  -O, --output-fmt STR          output format {vg, pg, hg, gfa} [pg (vg for -T)]
  -t, --threads N               for parallel tasks, use this many threads [1]
  -h, --help                    print this help message to stderr and exit

```


<a id="circularize"/>

## circularize: circularize a path within a graph


```
usage: vg circularize [options] <graph.vg> > [circularized.vg]
Make specific paths or nodes in a graph circular by connecting head/tail.

options:
  -p, --path NAME         circularize the path [may repeat]
  -P, --pathfile FILE     circularize all paths in the provided file
  -a, --head ID           circularize a head and tail node (must provide a tail)
  -z, --tail ID           circularize a head and tail node (must provide a head)
  -h, --help              print this help message to stderr and exit

```


<a id="clip"/>

## clip: remove BED regions (other other nodes from their snarls) from a graph


```
usage: vg [options] <graph>
Chop out variation within path intervals of a vg graph

input options: 
  -b, --bed FILE             BED regions for path intervals of graph to target
  -r, --snarls FILE          snarls from vg snarls (recomputed if unspecified
                             and -n, -e, -N, -E, -a, -l, -L, or -D used)
depth clipping options: 
  -d, --depth N              clip out nodes and edges with path depth below N
                             use snarl selection/BED options to target regions
stub clipping options:
  -s, --stubs                clip out all stubs, i.e. nodes with degree-0 sides
                             that aren't on reference
  -S, --stubbify-paths       clip out the edges on the outer sides of selected
                             reference paths' end nodes, so the paths end in
                             stubs (edges a reference path walks are kept)
  -k, --keep-connected       with -S, only clip edges from an end back into
                             the graph, and edges tying a piece to more than one
                             end: a piece hanging off one end stays attached, so
                             no node is cut off the reference (a dead end of a
                             piece that only loops gets a tip, by cutting the
                             edges on one side of one node). run it after any
                             -s or -d, which can leave an end on a cycle again
snarl selection and clipping options:
  -n, --min-nodes N          clip out snarls with >N nodes
  -e, --min-edges N          clip out snarls with >N edges
  -i, --min-bases N          clip out snarls with >N bases
  -N, --min-nodes-shallow N  clip out snarls with >N nodes,
                             ignoring nested snarls
  -E, --min-edges-shallow N  clip out snarls with >N edges,
                             ignoring nested snarls
  -a, --min-avg-degree N     clip out snarls with average degree > N
  -A, --min-reflen N         ignore snarls with reference traversal span < N bp
  -l, --max-reflen-prop F    ignore snarls with reference traversal span > F
                             (0<=F<=1) of the whole reference path
  -L, --max-reflen N         ignore snarls with reference traversal span > N bp
  -g, --net-edges            only clip net-edges inside snarls
  -G, --top-net-edges        only clip net-edges inside top-level snarls
big deletion edge clipping options:
  -D, --max-deletion-edge N  clip out edges so that no jump found within the
                             -c context spans > N bp on a reference path
                             (one edge per jump, the one fewest paths cross;
                             edges that reference paths walk are never clipped)
  -c, --context N            search up to at most N steps from reference paths
                             for candidate deletion edges [the -D value]
general options: 
  -P, --path-prefix STR      do not clip out alleles on paths beginning with STR
                             (specify such references with -P or -b; may repeat)
  -m, --min-fragment-len N   don't write novel path fragment if < N bp long
                             (which can leave nodes no path covers)
  -B, --output-bed           write BED-style file of intervals,
                             instead of clipped grap. columns 4-9 are:
                             snarl node-count edge-count shallow-node-count
                             shallow-edge-count avg-degree
  -t, --threads N            number of threads to use [all available]
  -v, --verbose              print some logging messages
  -h, --help                 print this help message to stderr and exit

```


<a id="cluster"/>

## cluster: find and cluster mapping seeds


```
usage: vg cluster [options] input.gam > output.gam
Find and cluster mapping seeds.

basic options:
  -h, --help                    print this help message to stderr and exit
  -x, --xg-name FILE            use this XG index or graph (required)
  -f, --gbz-format              input graph is GBZ format (has graph & GBWT)
  -g, --gcsa-name FILE          use FILE & FILE.lcp GCSA2/LCP index pair
  -G, --gbwt-name FILE          use this GBWT
  -B, --gbwtgraph-name FILE     use this GBWTGraph
  -m, --minimizer-name FILE     use this minimizer index
  -l, --long-reads              minimizer index is for long reads
  -d, --dist-name FILE          cluster using this distance index (required)
  -p, --prefix PREFIX           prefix to find indexes at
  -c, --hit-cap INT             use all minimizers with at most INT hits [10]
  -C, --hard-hit-cap INT        ignore minimizers with more than INT hits [500]
  -a, --hits-above INT          output minimizers with at least INT hits [inf]
  -S, --sequences-only          only output -s sequences of minimizers,
                                no clustering/ziptree (overrides -Z)
  -F, --score-fraction FLOAT    select minimizers between -c/-C until
                                score is FLOAT of total [0.9]
  -U, --max-min INT             use at most INT minimizers, 0 for no limit [500]
  -b, --num-bp-per-min INT      use maximum of number minimizers calculated by
                                READ_LENGTH / INT and --max-min [1000]
  -D, --downsample-min INT      downsample minimizers with windows of length
                                read length/INT, 0 for no downsampling [0]
  -z, --zip-codes FILE          file containing ip codes not in the minimizers
  -Z, --zip-tree                create a zipcode tree instead of clustering
computational parameters:
  -t, --threads INT             number of compute threads to use

```


<a id="combine"/>

## combine: merge multiple graph files together


```
usage: vg combine [options] <graph1.vg> [graph2.vg ...] >merged.vg
Combines one or more graphs into a single file, regardless of input format.
Node IDs will be modified as needed to resolve conflicts (same as vg ids -j).

Options:
  -c, --cat-proto       merge by converting each to Protobuf (if not already)
                        and catting the results.
                        node IDs not modified [DEPRECATED]
  -p, --connect-paths   add edges necessary to connect paths with the same name
                        which are present in different graphs.
                        ex: If path x is present in graphs N-1 and N, then
                        an edge connecting the last node of x in N-1 
                        and the first node of x in N will be added.
  -h, --help            print this help message to stderr and exit

```


<a id="construct"/>

## construct: graph construction


```
usage: vg construct [options] >new.vg
options:
construct from a reference and variant calls:
  -r, --reference FILE   input FASTA reference (may repeat)
  -v, --vcf FILE         input VCF (may repeat)
  -n, --rename V=F       match contig V in the VCFs to contig F in the FASTAs
                         (may repeat)
  -a, --alt-paths        save paths for alts of variants by SHA1 hash
  -A, --alt-paths-plain  save paths for alts of variants by variant ID
                         if possible, otherwise SHA1
                         (IDs must be unique across all input VCFs)
  -R, --region REGION    specify a VCF contig name or 1-based inclusive region
                         (may repeat, if on different contigs)
  -C, --region-is-chrom  don't attempt to parse the regions (use when reference
                         sequence name could be parsed as a region)
  -z, --region-size N    variants per region to parallelize [1024]
  -t, --threads N        use N threads to construct graph [numCPUs]
  -S, --handle-sv        include structural variants in construction of graph.
                         (implies --flat-alts)
  -I, --insertions FILE  a FASTA file containing insertion sequences 
                         (referred to in VCF) to add to graph.
  -f, --flat-alts        don't chop up alternate alleles from input VCF
  -l, --parse-max N      don't chop up alternate alleles from input VCF
                         longer than N [100]
  -i, --no-trim-indels   don't remove the 1bp ref base from indel alt alleles
  -N, --in-memory        construct entire graph in memory before outputting it
construct from a multiple sequence alignment:
  -M, --msa FILE         input multiple sequence alignment
  -F, --msa-format STR   format of the MSA file {fasta, clustal} [fasta]
  -d, --drop-msa-paths   don't add paths for the MSA sequences into the graph
shared construction options:
  -m, --node-max N       limit maximum allowable node sequence size [32]
                         nodes greater than this threshold will be divided
                         note: nodes larger than ~1024 bp can't be GCSA2-indexed
  -p, --progress         show progress
  -h, --help             print this help message to stderr and exit

```


<a id="convert"/>

## convert: convert graphs between handle-graph compliant formats as well as GFA


```
usage: vg convert [options] <input-graph>
input options:
  -g, --gfa-in               input in GFA or GFAZ format
  -r, --in-rgfa-rank N       import rgfa tags with rank <= N as paths [0]
      --ref-sample STR       change haplotypes for this sample to
                             reference paths (may repeat)
      --hap-locus STR        change generic paths with this locus
                             to haplotype paths (must be used with --new-sample)
      --new-sample STR       when using --hap-locus, give the new haplotype
                             this sample name (must be used with --hap-locus)
gfa input options (use with -g):
  -T, --gfa-trans FILE       write gfa id conversions to FILE
output options:
  -v, --vg-out               output in VG's original Protobuf format
                             [DEPRECATED: use -p instead].
  -a, --hash-out             output in HashGraph format
  -p, --packed-out           output in PackedGraph format (default)
  -x, --xg-out               output in XG format
  -f, --gfa-out              output in GFA format
  -H, --drop-haplotypes      do not include haplotype paths in the output
                             (useful with GBWTGraph / GBZ inputs)
gfa output options (use with -f):
  -P, --rgfa-path STR        write given path as rGFA tags instead of lines
                             (may repeat, only rank-0 supported)
  -Q, --rgfa-prefix STR      write paths with this prefix as rGFA tags instead
                             of lines (may repeat, only rank-0 supported)
  -B, --rgfa-pline           paths written as rGFA tags also written as lines
  -W, --no-wline             write all paths as GFA P-lines instead of W-lines.
                             allows handling multiple phase blocks 
                             and subranges used together.
      --gbwtgraph-algorithm  always use the GBWTGraph library GFA algorithm.
                             not compatible with other GFA output options
                             or non-GBWT graphs.
      --vg-algorithm         always use the VG GFA algorithm. Works with all
                             options and graph types, but can't preserve
                             original GFA coordinates
      --no-translation       when using the GBWTGraph algorithm, convert graph
                             directly to GFA; do not use the translation
                             to preserve original coordinates
alignment options:
  -G, --gam-to-gaf FILE      convert GAM FILE to GAF
  -F, --gaf-to-gam FILE      convert GAF FILE to GAM
general options:
  -t, --threads N            use N threads [numCPUs]
  -h, --help                 print this help message to stderr and exit

```


<a id="deconstruct"/>

## deconstruct: create a VCF from variation in the graph


```
usage: vg deconstruct [options] [-p|-P] <PATH> <GRAPH>
Output VCF records for Snarls present in a graph (relative to a reference path).
options: 
  -p, --path NAME          a reference path to deconstruct against (may repeat).
  -P, --path-prefix NAME   all paths [minus GBWT threads / non-ref GBZ paths]
                           beginning with NAME used as reference (may repeat).
                           other non-ref paths not considered as samples. 
  -r, --snarls FILE        snarls file (from vg snarls) to avoid recomputing.
  -g, --gbwt FILE          consider alt traversals for GBWT haplotypes in FILE
                           (not needed for GBZ graph input).
  -T, --translation FILE   node ID translation (from vg gbwt --translation)
                           to apply to snarl names and AT fields in output
  -O, --gbz-translation    use the ID translation from the input GBZ to apply
                           snarl names to snarl names and AT fields in output
  -a, --all-snarls         process all snarls, including nested snarls
                           (by default only top-level snarls reported).
                           Uses hierarchical processing and writes LV/PS tags.
  -c, --context-jaccard N  set context mapping size used to disambiguate alleles
                           at sites with multiple reference traversals [10000]
  -u, --untangle-travs     use context mapping for reference-relative positions
                           of each step in allele traversals (AP INFO field).
  -K, --keep-conflicted    retain conflicted genotypes in output.
  -S, --strict-conflicts   drop genotypes when we have more than one haplotype
                           for any given phase (set by default for GBWT input).
  -C, --contig-only-ref    only use CONTIG name (not SAMPLE#CONTIG#HAPLOTYPE)
                           for reference if possible (i.e. only one ref sample)
  -L, --cluster F          cluster traversals whose length-weighted
                           similarity is >= F together [1.0; experimental]
      --cluster-min-len N  only apply -L clustering at sites whose core
                           length -- the longest allele after stripping
                           the prefix and suffix common to all alleles
                           -- is >= N bp (0 = every site) [50]
                           in a nested run (-a) a clustered parent
                           disagrees with its own child records by design
  -R, --star-allele        use *-alleles to represent haplotypes that span the
                           parent but don't traverse nested sites (requires -a)
  -t, --threads N          use N threads
  -v, --verbose            print some status messages
  -h, --help               print this help message to stderr and exit

```


<a id="dedup"/>

## dedup: content-aware node chopping to enable sequence deduplication


```
usage: vg dedup [options] graph

Content-aware node chopping to enable sequence deduplication in GBZ.
For best results, unchop the graph first.

Output options:
  -o, --output FILE       write the chopped graph to FILE in the input format
  -f, --fasta FILE        write the stored strings to FILE in FASTA format
  -G, --gfa FILE          write the chopped graph to FILE in GFA format, with
                          the sequences of chopped nodes stored externally
  -p, --prefix STR        name stored string i STR followed by i [superstring_]

Chopping options:
  -m, --max-length N      chop nodes over N bp into at most N bp pieces [1024]
  -w, --piece-weight X    cost of each piece in bp of stored sequence [16]
  -k, --kmer-length N     k-mers length for picking candidate cuts [16]
  -r, --anchor-radius N   a candidate cut is the minimum k-mer within N bp [32]

Other options:
  -t, --threads N         use N threads [160]
  -v, --verbose           print statistics, running time, and memory usage
  -h, --help              print this help message to stderr and exit


```


<a id="depth"/>

## depth: estimate sequencing depth


```
usage: vg depth [options] <graph>
options:
packed coverage depth (print 1-based positional depths along path):
  -k, --pack FILE        supports created from vg pack for given input graph
  -d, --count-dels       count deletion edges within the bin
                         as covering reference positions
GAM/GAF coverage depth (print <mean> <stddev> for depth):
  -g, --gam FILE         read alignments from this GAM file ('-' for stdin)
  -a, --gaf FILE         read alignments from this GAF file ('-' for stdin)
  -n, --max-nodes N      maximum nodes to consider [1000000]
  -s, --random-seed N    random seed for sampling nodes to consider
  -Q, --min-mapq N       ignore alignments with mapping quality < N [0]
path coverage depth (print 1-based positional depths along path):
   activate by specifiying -p without -k
  -c, --count-cycles     count each time a path steps on a position
                         (by default paths are only counted once)
common options:
  -p, --ref-path NAME    reference path to call on (may repeat; defaults all)
  -P, --paths-by STR     select the paths with the given name prefix
  -b, --bin-size N       bin size (in bases) [1]
                         2 extra columns printed when N>1: bin-end-pos & stddev
  -m, --min-coverage N   ignore nodes with less than N coverage depth [1]
  -t, --threads N        number of threads to use [all available]
  -h, --help             print this help message to stderr and exit

```


<a id="describe"/>

## describe: identify and describe files


```
usage: vg describe <file1> [<file2> ...]

Identify and describe files based on readily available information.

Options:
  -h, --help   print this help message to stderr and exit


```


<a id="dotplot"/>

## dotplot: generate the dotplot matrix from the embedded paths in an xg index


```
usage: vg dotplot [options]
options:
  -x, --xg FILE         use the graph or the XG index FILE
  -h, --help            print this help message to stderr and exit

```


<a id="filter"/>

## filter: filter reads and get statistics by read


```
usage: vg filter [options] <alignment.gam> > out.gam
Filter alignments by properties.

options:
  -M, --input-mp-alns          input is multipath alignments (GAMP), not GAM
  -n, --name-prefix NAME       keep only reads with this name prefix ['']
  -N, --name-prefixes FILE     keep reads with names with any of these prefixes,
                               one per nonempty line
  -e, --exact-name             match read names exactly instead of by prefix
  -a, --subsequence NAME       keep reads that contain this subsequence
  -A, --subsequences FILE      keep reads that contain one of these subsequences
                               one per nonempty line
  -p, --proper-pairs           keep reads annotated as being properly paired
  -P, --only-mapped            keep reads that are mapped
  -X, --exclude-contig REGEX   drop reads with refpos annotations on contigs
                               matching the given regex (may repeat)
  -F, --exclude-feature NAME   drop reads with the given feature
                               in the "features" annotation (may repeat)
  -s, --min-secondary N        minimum score to keep secondary alignment
  -r, --min-primary N          minimum score to keep primary alignment
  -L, --max-length N           drop reads with length > N
  -O, --rescore                re-score reads using default parameters
                               and only alignment information
  -f, --frac-score             normalize score based on length
  -u, --substitutions          use substitution count instead of score
  -W, --overwrite-score        replace stored GAM score with computed/normalized
                               score
  -o, --max-overhang N         drop reads whose alignments begin or end
                               with an insert > N [99999]
  -m, --min-end-matches N      drop reads without >=N matches on each end
  -S, --drop-split             remove split reads taking nonexistent edges
  -x, --xg-name FILE           use this XG index/graph (required for -S and -D)
  -v, --verbose                print out statistics on numbers of reads dropped
  -V, --no-output              print out -v statistics and do not write the GAM
  -T, --tsv-out FIELD[;FIELD]  write TSV of given fields instead of filtered GAM
                               See wiki page:
                               "Getting alignment statistics with vg filter"
  -q, --min-mapq N             drop alignments with mapping quality < N
  -E, --repeat-ends N          drop reads with tandem repeat (motif size <= 2N,
                               spanning >= N bases) at either end
  -D, --defray-ends N          clip back the ends of ambiguously aligned reads
                               up to N bases
  -C, --defray-count N         stop defraying after N nodes visited
                               (used to keep runtime in check) [99999]
  -d, --downsample S.P         drop all but the given portion 0.P of the reads.
                               S may be an integer seed as in SAMtools
  -R, --max-reads N            drop all but N reads. Use on a single thread
  -i, --interleaved            both ends will be dropped if either fails filter
                               assume interleaved input
  -I, --interleaved-all        both ends will be dropped if *both* fail filters
                               assume interleaved input
  -b, --min-base-quality Q:F   drop reads with where fewer than fraction F bases
                               have base quality >= PHRED score Q.
  -G, --annotation K[:V]       keep reads if the annotation is present and 
                               not false/empty. If a value is given, keep reads
                               if the values are equal similar to running
                               jq 'select(.annotation.K==V)' on the json
  -c, --correctly-mapped       keep only reads marked as correctly-mapped
  -l, --first-alignment        keep only the first alignment for each read
                               Must be run with 1 thread
  -U, --complement             apply opposite of the filter from other arguments
  -B, --batch-size N           work in batches of N reads [512]
  -t, --threads N              number of threads [1]
      --progress               show progress
  -h, --help                   print this help message to stderr and exit

```


<a id="find"/>

## find: use an index to find nodes, edges, kmers, paths, or positions


```
usage: vg find [options] >sub.vg
options:
  -h, --help                  print this help message to stderr and exit
graph features:
  -x, --xg-name FILE          use this xg index or graph
  -n, --node ID               find node(s), return 1-hop context as graph
  -N, --node-list FILE        whitespace or line delimited list of nodes to grab
      --mapping FILE          include nodes mapping to the selected node IDs
  -e, --edges-end ID          return edges on end of node with ID
  -s, --edges-start ID        return edges on start of node with ID
  -c, --context STEPS         expand the context of the subgraph this many steps
  -L, --use-length            treat STEPS in -c or M in -r as a length in bases
  -P, --position-in PATH      find the position of -n node in the given path
  -I, --list-paths            write out the path names in the index
  -r, --node-range N:M        get nodes from N to M
  -G, --gam GAM               accumulate the graph touched by GAM's alignments
      --connecting-start POS  find graph from POS (node ID, + or -, node offset)
                              connecting to --connecting-end
      --connecting-end POS    find graph to POS (node ID, + or -, node offset)
                              connecting from --connecting-start
      --connecting-range INT  traverse up to INT bases when going 
                              from --connecting-start to --connecting-end [100]
subgraphs by path range:
  -p, --path TARGET           find the node(s) in the specified path range(s)
                              TARGET=path[:pos1[-pos2]]
  -R, --path-bed FILE         read our targets from the given BED FILE
  -E, --path-dag              with -p or -R, gets any node in the partial order
                              from pos1 to pos2, assumes id sorted DAG
  -W, --save-to PREFIX        instead of writing target subgraphs to stdout,
                              write one per given target to a separate file
                              named PREFIX[path]:[start]-[end].vg
  -K, --subgraph-k K          instead of graphs, write kmers from the subgraphs
  -H, --gbwt FILE             when enumerating kmers from subgraphs, determine
                              their frequencies in this GBWT haplotype index
alignments:
  -l, --sorted-gam FILE       use this sorted, indexed GAM file
  -F, --sorted-gaf FILE       use this sorted, indexed GAF file
  -o, --alns-on N:M           write alignments which align to any of the
                              nodes between N and M (inclusive)
  -A, --to-graph VG           get alignments to the provided subgraph
sequences:
  -g, --gcsa FILE             use this GCSA2 (FILE) & LCP (FILE.lcp) indexes
                              of the graph's sequence space
                              (required for sequence queries)
  -S, --sequence STR          search for sequence STR
  -M, --mems STR              describe the super-maximal exact matches
                              of the STR (GCSA2) in JSON
  -B, --reseed-length N       find non-super-maximal MEMs inside SMEMs length>=N
  -f, --fast-reseed           use fast SMEM reseeding algorithm
  -Y, --max-mem N             maximum length of the MEM [GCSA2 order]
  -Z, --min-mem N             minimum length of the MEM [1]
  -D, --distance              return distance on path between pair of nodes (-n)
                              if -P not used, best path chosen heurstically
  -Q, --paths-named STR       return all paths with name prefix STR (may repeat)
                              (deprecated)

```


<a id="gamcompare"/>

## gamcompare: compare alignment positions


```
usage: vg gamcompare aln.gam truth.gam >output.gam

options:
  -d, --distance-index FILE  use distances from this distance index
                             instead of path position annotations
  -r, --range N              distance within which to consider reads correct
  -n, --rename Q=T           treat query contig Q as truth contig T (may repeat)
  -I, --ignore T             ignore the given truth contig name (may repeat)
  -o, --output-gam FILE      output GAM to FILE instead of standard output
  -T, --tsv                  output TSV (correct, mq, aligner, read)
                             compatible with plot-qq.R to standard output
  -a, --aligner STR          aligner name for TSV output ["vg"]
  -s, --score-alignment      get alignment correctness score (higher is better)
  -t, --threads N            number of threads to use
  -h, --help                 print this help message to stderr and exit

```


<a id="gampcompare"/>

## gampcompare: compare multipath alignment positions


```
usage: vg gampcompare [options] alngraph.xg aln.gamp truth.gam > output.tsv

options:
  -G, --gam          alignments are in GAM format rather than GAMP
  -r, --range N      distance within which to consider reads correct [100]
  -a, --aligner STR  aligner name for TSV output ["vg"]
  -d, --distance     report minimum distance along path rather than correctness
  -t, --threads N    number of threads to use [1]
  -h, --help         print this help message to stderr and exit

```


<a id="gamsort"/>

## gamsort: sort a GAM/GAF file or index a sorted GAM file


```
usage: vg gamsort [options] input > output

Sort a GAM/GAF file, or index a sorted GAM file.

General options:
  -p, --progress          show progress
  -s, --shuffle           shuffle reads by hash
  -t, --threads N         use N worker threads [4 for GAM, 1 for GAF]

GAM sorting options:
  -i, --index FILE        produce an index of the sorted GAM file
  -d, --dumb-sort         use naive sorting algorithm
                          (no tmp files, faster for small GAMs)

GAF sorting options:
  -G, --gaf-input         input is a GAF file
  -c, --chunk-size N      number of reads per chunk [1000000]
  -m, --merge-width N     number of files to merge at once [32]
      --two-merge-rounds  adjust --merge-width to guarantee <= 2 merge rounds
  -S, --stable            use stable sorting
  -g, --gbwt-output FILE  write a GBWT index of the paths to FILE
  -b, --bidirectional     make the GBWT index bidirectional
  -h, --help              print this help message to stderr and exit


```


<a id="gbwt"/>

## gbwt: build and manipulate GBWT and GBZ files


```
usage: vg gbwt [options] [args]

Manipulate GBWTs. Input GBWTs are loaded from input args
or built in earlier steps. See wiki page "VG GBWT Subcommand".
The input graph is provided with one of -x, -G, or -Z

General options:
  -h, --help              print this help message to stderr and exit
  -x, --xg-name FILE      read the graph from FILE
  -o, --output FILE       write output GBWT to FILE
  -d, --temp-dir DIR      use directory DIR for temporary files
  -p, --progress          show progress and statistics

GBWT construction parameters (for steps 1 and 4):
      --buffer-size N     construction buffer size in millions of nodes[100]
      --id-interval N     store path IDs at 1/N positions [1024]

Multithreading:
      --num-jobs N        use at most N parallel build jobs
                          (for -v, -G, -A, -l, -P) [80]
      --num-threads N     use N parallel search threads
                          (for -b and -r) [160]

Step 1: GBWT construction (requires -o and one of { -v, -G, -Z, -E, A }):
  -v, --vcf-input         index the haplotypes in the VCF files specified in
                          input args in parallel (requires -x, implies -f);
                          (inputs must be over different contigs,
                          does not store graph contigs in the GBWT)
      --preset X          use preset X (available: 1000gp)
      --inputs-as-jobs    create one build job for each input
                          instead of using first-fit heuristic
      --parse-only        store the VCF parses without building GBWTs
                          (use -o for file name prefix; skips later steps)
      --ignore-missing    don't warn when variants are missing from the graph
      --actual-phasing    don't treat unphased homozygous genotypes as phased
      --force-phasing     replace unphased genotypes with randomly phased ones
      --discard-overlaps  skip overlapping alternate alleles if the overlap
                          cannot be resolved instead of creating a phase break
      --batch-size N      index the haplotypes in batches of N samples [200]
      --sample-range X-Y  index samples X to Y (inclusive, 0-based)
      --rename V=P        VCF contig V matches path P in the graph (may repeat)
      --vcf-variants      variants in graph use VCF contig names, not path names
      --vcf-region C:X-Y  restrict VCF contig C to coordinates X to Y
                          (inclusive, 1-based; may repeat)
      --exclude-sample X  do not index the sample with name X
                          (faster than -R; may repeat)
  -G, --gfa-input         index walks or paths in the GFA file (one input arg)
      --max-node N        chop long segments into nodes of at most N bp
                          (use 0 to disable) [1024]
      --path-regex X      parse metadata as haplotypes from path names
                          using regex X instead of vg-parser-compatible rules
      --path-fields X     parse metadata as haplotypes, mapping regex submatches
                          to these fields instead of vg-parser-compatible rules
      --translation FILE  write the segment to node translation table to FILE
  -Z, --gbz-input         use GBZ as input GBWT and input graph (one input arg)
      --set-pggname       compute the pggname for the GBZ if not already present
      --subgraph-of FILE  mark the GBZ as a subgraph of the other GBZ in FILE
      --unset-pggname     clear the stored pggname for the GBZ if present
  -E, --index-paths       index the embedded non-alt paths in the graph
                          (requires -x, no input args)
  -A, --alignment-input   index the alignments in the GAF files specified
                          in input args (requires -x)
      --gam-format        input files are in GAM format instead of GAF format

Step 2: Merge multiple input GBWTs (requires -o):
  -m, --merge             use the insertion algorithm
  -f, --fast              fast merging algorithm (node ids must not overlap)
  -b, --parallel          use the parallel algorithm
      --chunk-size N      search in chunks of N sequences [1]
      --pos-buffer N      use N MiB position buffers for each search thread [64]
      --thread-buffer N   use N MiB thread buffers for each search thread [256]
      --merge-buffers N   merge 2^N thread buffers into one file per merge [6]
      --merge-jobs N      run N parallel merge jobs [4]

Step 3: Alter GBWT (requires -o and one input GBWT):
  -R, --remove-sample X   remove sample X from the index (may repeat)
      --set-tag K=V       set a GBWT tag (may repeat)
      --set-reference X   set sample X as the reference (may repeat)
      --wrap-contig NAME  double the origin (count 0) fragment of each haplotype
                          on contig NAME so its end wraps onto its start
                          (for circular contigs such as chrM; may repeat)

Step 4: Path cover GBWT construction 
(requires an input graph, -o, and one of { -a, -l, -P }):
  -a, --augment-gbwt      add path cover of missing components (one input GBWT)
  -l, --local-haplotypes  sample local haplotypes (one input GBWT)
  -P, --path-cover        build a greedy path cover (no input GBWTs)
  -n, --num-paths N       find N paths per component[64 for -l, 16 otherwise]
  -k, --context-length N  use N-node contexts [4]
      --pass-paths        include named graph paths in local haplotype
                          or greedy path cover GBWT

Step 5: GBWTGraph construction (requires an input graph and one input GBWT):
  -g, --graph-name FILE   build GBZ graph and store it in FILE
                          (makes -o unnecessary)
      --gbz-version N     write GBZ version N (1 to 3)

Step 6: R-index construction (one input GBWT):
  -r, --r-index FILE      build an r-index and store it in FILE

Step 7: Metadata (one input GBWT):
  -M, --metadata          print basic metadata
  -C, --contigs           print the number of contigs
  -H, --haplotypes        print the number of haplotypes
  -S, --samples           print the number of samples
  -L, --list-names        list contig/sample names (use with -C or -S)
  -T, --path-names        list path names
      --tags              list GBWT tags

Step 8: Paths (one input GBWT):
  -c, --count-paths       print the number of paths
  -e, --extract FILE      extract paths in SDSL format to FILE


```


<a id="giraffe"/>

## giraffe: fast haplotype-aware read alignment


```
usage:
  vg giraffe -Z graph.gbz [-d graph.dist [-m graph.withzip.min -z graph.zipcodes]] <input options> [other options] > output.gam
  vg giraffe -Z graph.gbz --haplotype-name graph.hapl --kff-name sample.kff <input options> [other options] > output.gam

Fast haplotype-aware read mapper.

basic options:
  -Z, --gbz-name FILE           map to this GBZ graph
  -m, --minimizer-name FILE     use this minimizer index
  -z, --zipcode-name FILE       use these additional distance hints
  -d, --dist-name FILE          cluster using this distance index
  -p, --progress                show progress
  -t, --threads N               number of mapping threads to use
  -b, --parameter-preset NAME   set computational parameters [default]
                                (blat / chaining-sr / default / fast / hifi / r10 / srold)
  -h, --help                    print full help with all available options
input options:
  -G, --gam-in FILE             read and realign these GAM-format reads
  -f, --fastq-in FILE           read and align these FASTQ/FASTA-format reads
                                (two are allowed, one for each mate)
  -i, --interleaved             GAM/FASTQ/FASTA input is interleaved pairs,
                                for paired-end alignment
      --comments-as-tags        treat comments in name lines as SAM-style tags
                                and annotate alignments with them
      --index-basename STR      name prefix for autodetected and generated
                                graph/index files (default: from graph and
                                sample)
haplotype sampling:
      --haplotype-sampling      use per-sample personalized graph (will be
                                built if not found)
      --haplotype-name FILE     sample from haplotype information in FILE
                                (implies --haplotype-sampling)
      --kff-name FILE           sample according to kmer counts in FILE (implies
                                --haplotype-sampling)
      --set-reference STR       include this sample as a reference
                                in the personalized graph (may repeat)
      --sampling-preset STR     use this haplotype sampling preset
                                {default / haploid / diploid / hifi / ont}
      --num-haplotypes N        override the number of sampled haplotypes
      --no-diploid-sampling     turn off downsampling candidates to best diploid
alternate graphs:
  -x, --xg-name FILE            map to this graph (if no -Z / -g),
                                or use this graph for HTSLib output
  -g, --graph-name FILE         map to this GBWTGraph (if no -Z)
  -H, --gbwt-name FILE          use this GBWT index (when mapping to -x / -g)
output options:
  -N, --sample NAME             add this sample name
  -R, --read-group NAME         add this read group
  -o, --output-format NAME      write the alignments to standard output in
                                NAME format [gam]
                                {gam / gaf / json / tsv / SAM / BAM / CRAM} 
  -O, --output-file FILE        write the alignments to FILE instead of standard
                                output. File must have a supported extension.
                                {gam / gaf / json / tsv / sam / bam / cram}
                                (may repeat, one file per format)
      --ref-paths FILE          ordered list of paths in the graph, one per line
                                or HTSlib .dict, for HTSLib @SQ headers
      --ref-name NAME           name of reference in the graph for HTSlib output
      --named-coordinates       make GAM/GAF output in named-segment (GFA) space
      --add-graph-aln           annotate linear formats with graph alignment
      --left-align              attempt to left-align indels in linear formats
                                in the GR tag as a cs-style difference string
      --off-ref-position        annotate off-reference mappings in HTSLib output
                                with the nearest reference position in NR tag
  -n, --discard                 discard all output alignments (for profiling)
      --report-name FILE        write a TSV of output files and mapping speed
      --show-work               log how the mapper comes to its conclusions
                                about mapping locations (use one read at a time)

Setting values for many options can be provided as ranges in the format
start[:end[:step]], with end being inclusive. This maps the reads for eachcombination of values, to files with the settings added before the extension.
Giraffe parameters:
  -E, --rec-mode                activate recombination-aware mode
      --no-rec-mode             deactivate recombination-aware mode
  -A, --rescue-algorithm NAME   use this rescue algorithm [dozeu]
                                {none / dozeu / gssw}
      --fragment-mean FLOAT     force fragment length distribution to have this
                                mean (requires --fragment-stdev)
      --fragment-stdev FLOAT    force fragment length distribution to have this
                                standard deviation (requires --fragment-mean)
      --set-refpos              set refpos field on reads
                                to reference path positions they visit
      --track-provenance        track how internal intermediate alignment
                                candidates were arrived at
      --track-correctness       track if internal intermediate alignment
                                candidates are correct
                                (implies --track-provenance)
      --track-position          coarsely track linear reference positions of
                                good intermediate alignment candidates
                                (implies --track-provenance)
      --haplotype-positions     index all haplotypes for position reporting
program options:
  --watchdog-timeout INT                    complain after INT seconds working on a read or read pair [10]
  --log-reads                               log each read being mapped
  --no-log-reads                            opposite of --log-reads
  -B, --batch-size INT                      complain after INT seconds working on a read or read pair [512]
  -P, --prune-low-cplx                      prune short and low complexity anchors during linear format realignment (on by default for long reads)
  --no-prune-low-cplx                       opposite of --prune-low-cplx
scoring options:
  --match INT                               use this match score [1]
  --mismatch INT                            use this mismatch penalty [4]
  --gap-open INT                            use this gap open penalty [6]
  --gap-extend INT                          use this gap extension penalty [1]
  --full-l-bonus INT                        the full-length alignment bonus [5]
result options:
  -M, --max-multimaps INT                   produce up to INT alignments for each read [1]
  --supplementary                           identify and report supplementary alignments
  --no-supplementary                        opposite of --supplementary
computational parameters:
  -c, --hit-cap INT                         use all minimizers with at most INT hits [10]
  -C, --hard-hit-cap INT                    ignore all minimizers with more than INT hits [500]
  -F, --score-fraction FLOAT                select minimizers between hit caps until score is FLOAT of total [0.9]
  -U, --max-min INT                         use at most INT minimizers, 0 for no limit [500]
  --min-coverage-flank INT                  when trying to cover the read with minimizers, count INT towards the coverage of each minimizer on each side [250]
  --num-bp-per-min INT                      use maximum of number minimizers calculated by READ_LENGTH / INT and --max-min [1000]
  --downsample-window-length INT            maximum window length for downsampling [18446744073709551615]
  --downsample-window-count INT             downsample minimizers with windows of length read_length/INT, 0 for no downsampling [0]
  -D, --distance-limit INT                  cluster using this distance limit [200]
  --min-extensions INT                      extend at least INT clusters [2]
  -e, --max-extensions INT                  extend up to INT clusters [800]
  -a, --max-alignments INT                  align up to INT extensions [8]
  -s, --cluster-score FLOAT                 only extend clusters if they are within INT of the best score [50]
  -S, --pad-cluster-score FLOAT             also extend clusters within INT of above threshold to get a second-best cluster [20]
  -u, --cluster-coverage FLOAT              only extend clusters if they are within FLOAT of the best read coverage [0.3]
  --max-extension-mismatches INT            maximum number of mismatches to pass through in a gapless extension [4]
  -v, --extension-score INT                 only align extensions if their score is within INT of the best score [1]
  -w, --extension-set FLOAT                 only align extension sets if their score is within INT of the best score [20]
  --no-dp                                   disable all gapped alignment
  --dp                                      opposite of --no-dp
  -r, --rescue-attempts INT                 attempt up to INT rescues per read in a pair [15]
  -L, --max-fragment-length INT             assume that fragment lengths should be smaller than INT when estimating the fragment length distribution [2000]
  --exclude-overlapping-min                 exclude overlapping minimizers
  --no-exclude-overlapping-min              opposite of --exclude-overlapping-min
  --paired-distance-limit FLOAT             cluster pairs of read using a distance limit FLOAT standard deviations greater than the mean [2]
  --rescue-subgraph-size FLOAT              search for rescued alignments FLOAT standard deviations greater than the mean [4]
  --rescue-seed-limit INT                   attempt rescue with at most INT seeds [100]
  --explored-cap                            use explored minimizer layout cap on mapping quality
  --no-explored-cap                         opposite of --explored-cap
  --mapq-score-window INT                   window to rescale score to for mapping quality, or 0 if not used [0]
  --mapq-score-scale FLOAT                  scale scores for mapping quality [1]
  --min-mapq0-score INT                     discard MAPQ 0 alignments with scores lower than threshold [0]
long-read/chaining parameters:
  --align-from-chains                       chain up extensions to create alignments, instead of doing each separately
  --no-align-from-chains                    opposite of --align-from-chains
  --zipcode-tree-score-threshold FLOAT      only chain trees if they are within INT of the best score [50]
  --pad-zipcode-tree-score-threshold FLOAT  also chain trees within INT of above threshold to get a second-best cluster [20]
  --zipcode-tree-coverage-threshold FLOAT   only chain trees if they are within FLOAT of the best read coverage [0.3]
  --zipcode-tree-scale FLOAT                at what fraction of the read length should zipcode trees be split up [2]
  --gapless-extension-limit INT             do gapless extension to seeds in a tree before chaining if the read length is less than this [0]
  --min-chaining-problems INT               ignore score threshold to get this many chaining problems [1]
  --max-chaining-problems INT               do no more than this many chaining problems [2147483647]
  --max-graph-lookback-bases INT            maximum distance to look back in the graph when chaining [3000]
  --max-graph-lookback-bases-per-base FLOAT maximum distance to look back in the graph when chaining, per read base [0.3]
  --max-read-lookback-bases INT             maximum distance to look back in the read when chaining [18446744073709551615]
  --max-read-lookback-bases-per-base FLOAT  maximum distance to look back in the read when chaining, per read base [1]
  --max-indel-bases INT                     maximum indel length in a transition when chaining [2000]
  --max-indel-bases-per-base FLOAT          maximum indel length in a transition when chaining, per read base [0.2]
  --allow-seed-overlap                      allow seeds to overlap when chaining
  --no-allow-seed-overlap                   opposite of --allow-seed-overlap
  --item-bonus INT                          bonus for taking each item when chaining [0]
  --gap-scale FLOAT                         scale for gap scores when chaining [1]
  --rec-penalty INT                         penalty for a recombination in recombination-aware mode [0]
  --rec-consistency-bonus INT               untracked bonus for chains staying consistent with haplotypes to avoid recombinations in recombination-aware mode [0]
  --chain-score-threshold INT               only align chains if their score is within this many points of the best score [100]
  --target-alignment-attempts INT           ignore score threshold (but not min score) to get this many chains aligned [4]
  --min-chain-score-per-base FLOAT          do not align chains with less than this score per read base [0.01]
  --max-min-chain-score INT                 accept chains with this score or more regardless of read length [200]
  --min-indel-avoid-bases INT               skip seeds in a chain for alignment which would force an indel of INT bases or more [0]
  --max-skipped-bases INT                   when skipping seeds in a chain for alignment, connect seeds at most INT bases apart [0]
  --max-chains-per-tree INT                 align up to this many chains from each tree [1]
  --max-chain-connection INT                maximum distance across which to connect seeds with WFAExtender when aligning a chain [100]
  --max-tail-length INT                     maximum length of a tail to align with WFAExtender when aligning a chain [100]
  --max-dp-cells INT                        maximum number of alignment cells to allow in a tail or BGA connection [18446744073709551615]
  --max-tail-gap INT                        maximum number of gap bases to allow in a Dozeu tail [18446744073709551615]
  --max-middle-gap INT                      maximum number of gap bases to allow in a middle connection [18446744073709551615]
  --max-tail-dp-length INT                  maximum number of bases in a tail to do DP for, to avoid score overflow [30000]
  --max-middle-dp-length INT                maximum number of bases in a middle connection to do DP for, before making it a tail [2147483647]
  --wfa-max-mismatches INT                  maximum mismatches (or equivalent-scoring gaps) to allow in the shortest WFA connection or tail [2]
  --wfa-max-mismatches-per-base FLOAT       maximum additional mismatches (or equivalent-scoring gaps) to allow per involved read base in WFA connections or tails [0.1]
  --wfa-max-max-mismatches INT              maximum mismatches (or equivalent-scoring gaps) to allow in the longest WFA connection or tail [20]
  --wfa-distance INT                        band distance to allow in the shortest WFA connection or tail [10]
  --wfa-distance-per-base FLOAT             band distance to allow per involved read base in WFA connections or tails [0.1]
  --wfa-max-distance INT                    band distance to allow in the longest WFA connection or tail [200]
  --rec-penalty-aln INT                     penalty per recombination for final alignment scoring in recombination-aware mode [0]
  --softclip-penalty FLOAT                  penalize candidate alignment scores this many points per softclipped base [0]
  --min-unique-node-fraction FLOAT          minimum fraction of an alignment that must be from distinct oriented nodes for the alignment to be distinct [0]

```


<a id="giraffe-server"/>

## giraffe-server: server-style in-process giraffe mapper


```
usage: vg giraffe-server [options]
Loads Giraffe indexes once and maps sequence batches from stdin.

required options:
  -Z, --gbz FILE               GBZ index path
  -m, --minimizer FILE         minimizer index path
  -d, --distance FILE          distance index path
  -z, --zipcodes FILE          zipcode index path

optional:
  -t, --threads N              threads for mapping and surjection [1]
  -M, --max-multimaps N        max mappings per read (reporting is capped by
                               max-alignments) [the preset's value]
  -b, --batch-size N           input reads per mapping batch [256]
      --emit-header            emit GAF header lines before output
      --parameter-preset NAME  vg giraffe parameter preset [hifi]
      --set NAME[=VALUE]       set any vg giraffe option by its long name,
                               e.g. mapq-score-window=150; a flag takes no
                               value (may repeat)
  -E, --rec-mode               map recombination-aware, as vg giraffe does
      --no-rec-mode            don't (default: on for long-read presets when
                               the minimizer index stores paths)
  -S, --surject-target NAME    pre-index this haplotype path for surjection
                               (may be repeated; required for per-read targets)
  -h, --help                   show help

stdin protocol:
  SEQUENCE
  NAME<TAB>SEQUENCE
  NAME<TAB>SEQUENCE<TAB>QUALITY
  NAME<TAB>SEQUENCE<TAB>QUALITY<TAB>SURJ_TARGET
                               (QUALITY may be empty when SURJ_TARGET is set)
  QUALITY is FASTQ phred+33 ASCII; if non-empty, must match SEQUENCE length.
  Without QUALITY, MAPQ is not capped by base quality (as for FASTA input).
  PROCESS_BATCH   (map any buffered reads now)
  Reads are buffered, and mapped when --batch-size of them have come, at
  PROCESS_BATCH, before a SURJECT_WITH_ANCHORS request, or at end of input.

  SURJECT_WITH_ANCHORS<TAB>NAME<TAB>TARGET<TAB>PATH_LEN<TAB>N_ANCHORS
    followed by N_ANCHORS tab-separated anchor lines (6 fields each):
      step_begin_node, step_begin_offset, step_end_node, step_end_offset,
      path_off_begin, path_off_end
    followed by ONE graph-alignment GAF line.
    Response: READ<TAB>NAME<TAB>1 then one GAF line
    carrying the surjection tags (sj:Z:..., sn:Z:..., etc.).

stdout:
  GAF header lines first, with --emit-header. Then one frame per request:
    READ<TAB>NAME<TAB>N, then N GAF lines, one per reported alignment (an
      unmapped read gets one unmapped line)
    ERROR<TAB>NAME<TAB>MESSAGE for a request that failed. NAME is * for a
      line that is not a request.
  Reads are answered in input order. The answer to a SURJECT_WITH_ANCHORS
  request can come after the answers to later requests.
  Each GAF line of a read has extra tags. They describe the longest segment of
  the path that some haplotype follows without a break:
    hp:Z haplotypes that follow it (comma-separated)  hn:i their count
    hb:Z representative haplotype  hf:i 1 if it is a reference
    hc:i GBWT sequences that follow it  ht:i 1 if hp was capped
    hl:i, hr:i enclosing snarl's boundary nodes (only when found)
    hq:i 1 if the segment is the whole path  hv:i % of the path it covers
    hs:i number of segments  hm:Z bp:count:name per segment (if several)
  With a SURJ_TARGET: sj:Z status (ok, empty, unknown_path, not_indexed,
    incompatible or failed), and if ok sn:Z path, sp:i position, sr:i reverse,
    ss:i score, sm:i MAPQ, sc:Z CIGAR, sM/sX/sI/sD:i matched, mismatched,
    inserted and deleted bases.

The requests, the frames and every tag are described in full at
https://github.com/vgteam/vg/wiki/Giraffe-server-protocol


```


<a id="haplotypes"/>

## haplotypes: haplotype sampling based on kmer counts


```
usage:
    vg haplotypes [options] -k kmers.kff -g output.gbz graph.gbz
    vg haplotypes [options] -H output.hapl graph.gbz
    vg haplotypes [options] -i graph.hapl -k kmers.kff -g output.gbz graph.gbz
    vg haplotypes [options] -i graph.hapl --statistics ref_sample graph.gbz > output.tsv
    vg haplotypes [options] -i graph.hapl --density graph.gbz > output.txt

Haplotype sampling based on kmer counts.

Output files:
  -g, --gbz-output FILE        write the output GBZ to file (requires -k)
  -H, --haplotype-output FILE  write haplotype information to file

Input files:
  -d, --distance-index FILE    use this distance index [<basename>.dist]
  -r, --r-index FILE           use this r-index [<basename>.ri]
  -i, --haplotype-input FILE   use this .hapl file (default: generate)
  -k, --kmer-input FILE        use kmer counts from this KFF file

Options for generating haplotype information:
      --kmer-length N          kmer length for building minimizer index[29]
      --window-length N        window length for building minimizer index [11]
      --subchain-length N      target length (in bp) for subchains [10000]
      --linear-structure       extend subchains to avoid haplotypes
                               visiting them multiple times

Options for sampling haplotypes:
      --preset STR             preset X (use as the first sampling option)
                               {default, haploid, diploid, hifi, ont}
      --coverage N             kmer coverage in KFF file (default: estimate)
      --num-haplotypes N       generate N haplotypes [4]
                               with --diploid-sampling, use N candidates [32]
      --present-discount F     discount scores for present kmers by factor F
                               [0.9]
      --het-adjustment F       adjust scores for heterozygous kmers by F [0.05]
      --absent-score F         score absent kmers -F/+F [0.8]
      --ignore-homopolymers N  ignore homopolymers of length N or more 
      --haploid-scoring        use a scoring model without heterozygous kmers
      --diploid-sampling       choose the best pair from the sampled haplotypes
      --extra-fragments        select all candidates in bad subchains
                               in --diploid-sampling
      --badness F              threshold for badness of a subchain [4]
      --include-reference      include named and reference paths in the output
      --set-reference NAME     use sample X as a reference sample (may repeat)
      --min-gref-len N         minimum length of a clipped gref fragment [50]
      --ban-sample NAME        don't use NAME haplotypes, no matter the score
      --high-cov-contig NAME   sample contig/path NAME with the high-coverage
                               model: frequent kmers are the signal, no diploid
                               sampling (may repeat)
      --high-cov-num-haps N    number of haplotypes for high-coverage contigs [4]
      --half-cov-contig NAME   sample contig/path NAME with the half-coverage
                               model: for heterogametic allosomes, no diploid
                               sampling (may repeat)
      --half-cov-num-haps N    number of haplotypes for half-coverage contigs
                               [2]
      --exclude-contig NAME    copy the chain for contig/path NAME through
                               verbatim instead of personalizing it (may repeat)
      --wrap NAME              double the origin fragment of each haplotype on
                               contig/path NAME so its end wraps onto its start
                               (for circular contigs such as chrM; may repeat)

Other options:
  -v, --verbosity N            verbosity level [0]
                               {0 = silent, 1 = basic, 2 = detailed, 3 = debug}
  -t, --threads N              approximate number of threads [16 on this system]
  -h, --help                   print this help message to stderr and exit

Developer options:
      --validate               validate the generated information (may be slow)
      --statistics NAME        output subchain statistics over reference sample
      --density                output statistics on kmer presence matrix density


```


<a id="help"/>

## help: show all subcommands


```
vg: variation graph tool, version v1.79.0 "Rooter"

usage: vg <command> [options]

main mapping and calling pipeline:
  -- autoindex         mapping tool-oriented index construction from interchange formats
  -- construct         graph construction
  -- rna               construct splicing graphs and pantranscriptomes
  -- index             index graphs or alignments for random access or mapping
  -- map               MEM-based read alignment
  -- giraffe           fast haplotype-aware read alignment
  -- mpmap             splice-aware multipath alignment of short reads
  -- augment           augment a graph from an alignment
  -- pack              convert alignments to a compact coverage index
  -- call              call or genotype VCF variants
  -- help              show all subcommands

useful graph tools:
  -- deconstruct       create a VCF from variation in the graph
  -- gbwt              build and manipulate GBWT and GBZ files
  -- giraffe-server    server-style in-process giraffe mapper
  -- haplotypes        haplotype sampling based on kmer counts
  -- ids               manipulate node ids
  -- minimizer         build a minimizer index or a syncmer index
  -- mod               filter, transform, and edit the graph
  -- prune             prune the graph for GCSA2 indexing
  -- sim               simulate reads from a graph
  -- snarls            compute snarls and their traversals
  -- stats             metrics describing graph and alignment properties
  -- view              format conversions for graphs and alignments

specialized graph tools:
  -- align             local alignment
  -- annotate          annotate alignments with graphs and graphs with alignments
  -- chains            extract handles in top-level chains
  -- chunk             split graph or alignment into chunks
  -- circularize       circularize a path within a graph
  -- clip              remove BED regions (other other nodes from their snarls) from a graph
  -- combine           merge multiple graph files together
  -- convert           convert graphs between handle-graph compliant formats as well as GFA
  -- dedup             content-aware node chopping to enable sequence deduplication
  -- depth             estimate sequencing depth
  -- describe          identify and describe files
  -- dotplot           generate the dotplot matrix from the embedded paths in an xg index
  -- filter            filter reads and get statistics by read
  -- gamcompare        compare alignment positions
  -- gampcompare       compare multipath alignment positions
  -- gamsort           sort a GAM/GAF file or index a sorted GAM file
  -- inject            lift over alignments for the graph
  -- mask              mask out sequences in a graph with N's
  -- paths             traverse paths in the graph
  -- primers           filter primers for low variation
  -- simplify          graph simplification
  -- surject           map alignments onto specific paths
  -- trace             trace haplotypes
  -- unitigs           cover haplotype k-mers with walks for linear scanning
  -- vectorize         transform alignments to simple ML-compatible vectors

developer commands:
  -- bench-dist-query  benchmark distance query speed across multiple indexes
  -- benchmark         run and report on performance benchmarks
  -- cluster           find and cluster mapping seeds
  -- find              use an index to find nodes, edges, kmers, paths, or positions
  -- test              run unit tests
  -- validate          validate the semantics of a graph or GAM
  -- version           version information
  -- zipcode           find distances between seeds using zipcodes

For technical support, please visit: https://www.biostars.org/tag/vg/


```


<a id="ids"/>

## ids: manipulate node ids


```
usage: vg ids [options] <graph1.vg> [graph2.vg ...] >new.vg
options:
  -c, --compact        minimize the space of integers used by the ids
  -i, --increment N    increase ids by N
  -d, --decrement N    decrease ids by N
  -j, --join           make a joint ID space for all supplied graphs
                       by iterating through the supplied graphs and incrementing
                       their ids to be non-conflicting (modifies original files)
  -m, --mapping FILE   create an empty node mapping for vg prune
  -s, --sort           assign new node IDs in generalized topological sort order
  -h, --help           print this help message to stderr and exit

```


<a id="index"/>

## index: index graphs or alignments for random access or mapping


```
usage: vg index [options] <graph1.vg> [graph2.vg ...]
Creates an index on the specified graph or graphs. All graphs indexed must 
already be in a joint ID space.
general options:
  -h, --help                print this help message to stderr and exit
  -b, --temp-dir DIR        use DIR for temporary files
  -t, --threads N           number of threads to use
  -p, --progress            show progress
xg options:
  -x, --xg-name FILE        use this file to store a succinct, queryable version
                            of graph(s), or read for GCSA or distance indexing
  -L, --xg-alts             include alt paths in XG
gcsa options:
  -g, --gcsa-out FILE       output GCSA2 (FILE) & LCP (FILE.lcp) indexes
  -f, --mapping FILE        use this node mapping in GCSA2 construction
  -k, --kmer-size N         index kmers of size N in the graph [16]
  -X, --doubling-steps N    use N doubling steps for GCSA2 construction [4]
  -Z, --size-limit N        limit temp disk space usage to N GB [2048]
  -V, --verify-index        validate the GCSA2 index using the input kmers
                            (important for testing)
GAM indexing options:
  -l, --index-sorted-gam    input is sorted .gam format alignments,
                            store a GAI index of the sorted GAM in INPUT.gam.gai
vg in-place indexing options:
      --index-sorted-vg     input is ID-sorted .vg format graph chunks
                            store a VGI index of the sorted vg in INPUT.vg.vgi
snarl distance index options
  -j, --dist-name FILE      use this file to store a snarl-based distance index
      --snarl-limit N       don't store distances for snarls > N nodes [50000]
                            if 0 then don't store distances, only the snarl tree
      --no-nested-distance  only store distances along the top-level chain
  -w, --upweight-node N     upweight the node with ID N to push it to be part
                            of a top-level chain (may repeat)
  -P, --path-prefix NAME    upweight tips of paths with given prefix to orient
                            snarl tree. often necessary when running vg
                            haplotypes downstream

```


<a id="inject"/>

## inject: lift over alignments for the graph


```
usage: vg inject -x graph.xg [options] input.[bam|sam|cram] >output.gam

options:
  -x, --xg-name FILE          use this graph or XG index (required, non-XG okay)
  -i, --add-identity          calculate & add 'identity' statistic to output GAM
  -r, --rescore               re-score alignments
  -o, --output-format NAME    output alignment format {gam / gaf / json} [gam]
  -a, --allow-missing-contig  treat alignments to missing contigs as unmapped
  -t, --threads N             number of threads to use
  -h, --help                  print this help message to stderr and exit

```


<a id="map"/>

## map: MEM-based read alignment


```
usage: vg map [options] -d idxbase -f in1.fq [-f in2.fq] >aln.gam
Align reads to a graph.

graph/index:
  -d, --base-name BASE             use indexes BASE.xg, BASE.gcsa, and BASE.gbwt
                                   (overrides all other inputs)
  -x, --xg-name FILE               use this XG index or graph [<graph>.vg.xg]
  -g, --gcsa-name FILE             use this GCSA2 index [<graph>.gcsa]
  -1, --gbwt-name FILE             use this GBWT haplotype index [<graph>.gbwt]
                                   (optional; turns on hap consistency scores)
algorithm:
  -t, --threads N                  number of compute threads to use
  -k, --min-mem INT                minimum MEM length (if 0 estimate via -e) [0]
  -e, --mem-chance FLOAT           this fraction of -k length hits
                                   will be by chance [5e-4]
  -c, --hit-max N                  ignore MEMs who have >N hits in our index
                                   (0 for no limit) [2048]
  -Y, --max-mem INT                ignore MEMs longer than INT (unset if 0) [0]
  -r, --reseed-x FLOAT             look for internal seeds inside a seed
                                   longer than FLOAT*--min-seed [1.5]
  -u, --try-up-to INT              attempt to align up to the INT best candidate
                                   chains of seeds (1/2 for paired) [128]
  -l, --try-at-least INT           attempt to align at least the INT best
                                   candidate chains of seeds [1]
  -E, --approx-mq-cap INT          weight MQ by suffix tree based estimate
                                   when estimate less than FLOAT [0]
  -7, --id-mq-weight N             scale mapping quality by the alignment score
                                   identity to this power [2]
  -W, --min-chain INT              discard a chain if seeded bases are
                                   shorter than INT [0]
  -C, --drop-chain FLOAT           drop chains shorter than FLOAT fraction of
                                   the longest overlapping chain [0.45]
  -n, --mq-overlap FLOAT           scale MQ by count of alignments with FLOAT
                                   overlap in the query with the primary [0]
  -P, --min-ident FLOAT            accept alignment only if the alignment
                                   identity is >= FLOAT [0]
  -H, --max-target-x N             skip cluster subgraphs with
                                   length > N*read_length [100]
  -w, --band-width INT             band width for long read alignment [256]
  -O, --band-overlap INT           band overlap for long read alignment [{-w}/8]
  -J, --band-jump INT              the maximum number of bands of insertion we
                                   consider in the alignment chain model [128]
  -B, --band-multi INT             consider this many alignments of each band
                                   in banded alignment [16]
  -Z, --band-min-mq INT            treat bands with < INT MQ as unaligned [0]
  -I, --fragment STR               fragment length distribution specification
                                   STR=m:μ:σ:o:d [5000:0:0:0:1]
                                   max:mean:stdev:orientation (1=same/0=flip):
                                   direction (1=forward, 0=backward)
  -U, --fixed-frag-model           don't learn the pair fragment model online,
                                   use -I without update
  -p, --print-frag-model           suppress alignment output and print the
                                   fragment model on stdout as per -I format
  -4, --frag-calc INT              update the fragment model
                                   every INT perfect pairs [10]
  -3, --fragment-x FLOAT           calculate max fragment size as
                                   frag_mean+frag_sd*FLOAT [10]
  -0, --mate-rescues INT           attempt up to INT mate rescues per pair [64]
  -S, --unpaired-cost INT          penalty for an unpaired read pair [17]
  -8, --no-patch-aln               do not patch banded alignments by
                                   locally aligning unaligned regions
      --xdrop-alignment            use X-drop heuristic
                                   (much faster for long-read alignment)
      --max-gap-length INT         maximum gap length allowed in each contiguous
                                   alignment (for X-drop alignment) [40]
scoring:
  -q, --match INT                  use this match score [1]
  -z, --mismatch INT               use this mismatch penalty [4]
      --score-matrix FILE          use this 4x4 integer substitution scoring
                                   matrix (in the order ACGT)
  -o, --gap-open INT               use this gap open penalty [6]
  -y, --gap-extend INT             use this gap extension penalty [1]
  -L, --full-l-bonus INT           the full-length alignment bonus [5]
  -2, --drop-full-l-bonus          remove the full length bonus from the score
                                   before sorting and MQ calculation
  -a, --hap-exp FLOAT              the exponent for haplotype consistency
                                   likelihood in alignment score [1]
      --recombination-penalty NUM  use this log recombination penalty
                                   for GBWT haplotype scoring [20.7]
  -A, --qual-adjust                perform base quality adjusted alignments
                                   (requires base quality input)
preset:
  -m, --alignment-model STR        use a preset alignment scoring model, either
                                   "short" (default) or "long" (ONT/PacBio)
                                   "long" is equivalent to
                                   `-u 2 -L 63 -q 1 -z 2 -o 2 -y 1 -w 128 -O 32`
input:
  -s, --sequence STR               align a string to the graph in graph.vg
                                   using partial order alignment
  -V, --seq-name STR               name the sequence STR
                                   (for graph modification with new named paths)
  -T, --reads FILE                 take reads (one per line) from FILE,
                                   write alignments to stdout
  -b, --hts-input FILE             align reads from stdin htslib-compatible FILE
                                   (BAM/CRAM/SAM), alignments to stdout
  -G, --gam-input FILE             realign GAM input
  -f, --fastq FILE                 input FASTQ or (2-line format) FASTA, maybe
                                   compressed; two allowed, one for each mate
  -F, --fasta FILE                 align the sequences in a FASTA file that may
                                   have multiple lines per reference sequence
      --comments-as-tags           intepret comments in name lines as SAM-style
                                   tags and annotate alignments with them
  -i, --interleaved                FASTQ or GAM is interleaved paired-ended
  -N, --sample NAME                for --reads input, add this sample
  -R, --read-group NAME            for --reads input, add this read group
output:
  -j, --output-json                output JSON rather than an alignment stream
                                   (helpful for debugging)
  -%, --gaf                        output alignments in GAF format
  -5, --surject-to TYPE            surject the output into the graph's paths,
                                   writing TYPE {bam, sam, cram}
      --ref-paths FILE             ordered list of paths in graph, one per line
                                   or HTSlib .dict, for HTSLib @SQ headers
      --ref-name NAME              reference assembly in graph for HTSlib output
  -X, --compare                    realign -G GAM input, writing alignment with
                                   "correct" field set to overlap with input
  -v, --refpos-table               for efficient testing output a table of
                                   name, chr, pos, mq, score
  -K, --keep-secondary             produce alignments for secondary input
                                   alignments in addition to primary ones
  -M, --max-multimaps INT          produce up to INT alignments per read [1]
  -Q, --mq-max INT                 cap the mapping quality at INT [60]
      --exclude-unaligned          exclude reads with no alignment
  -D, --debug                      print debugging information to stderr
  -^, --log-time                   print runtime to stderr
  -h, --help                       print this help message to stderr and exit

```


<a id="mask"/>

## mask: mask out sequences in a graph with N's


```
usage: vg [options] <graph>
Mask out specified regions of a graph with N's

input options: 
  -b, --bed FILE       BED regions corresponding to path intervals
                       of the graph to target (required)
  -g, --gbz-input      input graph is in GBZ format
  -s, --snarls FILE    snarls from vg snarls (computed directly if not provided)
  -h, --help           print this help message to stderr and exit

```


<a id="minimizer"/>

## minimizer: build a minimizer index or a syncmer index


```
usage: vg minimizer [options] -d graph.dist -o graph.min graph.gbz

Builds a (w, k)-minimizer index or a (k, s)-syncmer index.

Required options:
  -d, --distance-index FILE  annotate hits with positions in this distance index
  -o, --output-name FILE     store the index in a file

Minimizer options:
  -k, --kmer-length N        length of the kmers in the index [29] (max 31)
  -w, --window-length N      choose minimizer from a window of N kmers [11]
  -c, --closed-syncmers      index closed syncmers instead of minimizers
  -s, --smer-length N        use smers of length N in closed syncmers [18]

Weighted minimizers:
  -W, --weighted             use weighted minimizers
      --threshold N          downweight kmers with more than N hits [500]
      --iterations N         downweight frequent kmers by N iterations [3]
      --fast-counting        use the fast kmer counting algorithm (default)
      --save-memory          use the space-efficient kmer counting algorithm
      --hash-table N         use 2^N-cell hash tables for kmer counting
                             (default: guess)

Other options:
  -z, --zipcode-name FILE    store the distances that are too big in a file
                             if no -z, some distances may be discarded
  -p, --progress             show progress information
  -t, --threads N            use N threads for index construction [16]
                             (using more than 16 threads rarely helps)
      --no-dist              build the index without distance index annotations
                             (not recommended)
  -E, --rec-mode             assert MinimizerIndex will support
                             recombination-aware mapping
  -h, --help                 print this help message to stderr and exit


```


<a id="mod"/>

## mod: filter, transform, and edit the graph


```
usage: vg mod [options] <graph.vg> >[mod.vg]
Modifies graph, outputs modified on stdout.

options:
  -c, --compact-ids        should we sort and compact the ID space? (default no)
  -b, --break-cycles       break graph cycles with approximate topological sort
  -n, --normalize          normalize graph so edges are always non-redundant
                           (nodes have unique starting and ending bases relative
                           to neighbors, edges that do not introduce new paths
                           are removed, and neighboring nodes are merged)
  -U, --until-normal N     iterate normalization at most N times
  -z, --nomerge-pre STR    do not let normalize (-n/-U) zip up any pair of nodes
                           that both belong to path with prefix STR
  -E, --unreverse-edges    flip doubly-reversing edges so that they are
                           represented on the forward strand of the graph
  -s, --simplify           remove redundancy from the graph
                           that will not change its path space
  -d, --dagify-step N      copy strongly connected components of graph N times,
                           forwording edges from old to new copies
                           to convert the graph into a DAG
  -w, --dagify-to N        copy strongly connected components of the graph,
                           forwarding edges from old to new copies
                           to convert the graph into a DAG
                           until shortest path through each SCC is N bases long
  -L, --dagify-len-max N   stop a dagification step if the unrolling component
                           has this much sequence
  -f, --unfold N           represent inversions accessible up to N from
                           the forward component of the graph
  -O, --orient-forward     orient the nodes in the graph forward
  -N, --remove-non-path    keep only nodes and edges which are part of paths
  -A, --remove-path        keep only nodes and edges which aren't part of a path
  -k, --keep-path NAME     keep only nodes and edges in the path (may repeat)
  -V, --invert-keep-path   keep only nodes and edges in paths not passed to -k
  -R, --remove-null        remove nodes with no sequence, forwarding their edges
  -g, --subgraph ID        gets the subgraph rooted at node ID (may repeat)
  -x, --context N          steps the subgraph out by N steps [1]
  -p, --prune-complex      remove nodes that are reached by paths of --length
                           which cross more than --edge-max edges
  -S, --prune-subgraphs    remove subgraphs which are shorter than --length
  -l, --length N           for pruning complex regions and short subgraphs
  -X, --chop N             chop nodes in the graph so they are <=N bp long
  -u, --unchop             where two nodes are only connected to each other and
                           by only one edge, replace the pair with a single node
                           that is the concatenation of their labels
  -e, --edge-max N         consider paths which make edge choices at <= N points
  -M, --max-degree N       unlink nodes that have edge degree greater than N
  -m, --markers            join all head and tails nodes to marker nodes
                           (### starts and $$$ ends) of --length, for debugging
  -y, --destroy-node ID    remove node with given id
  -a, --cactus             convert to cactus graph representation
  -v, --sample-vcf FILE    for a graph with allele paths,
                           compute the sample graph from the given VCF
  -G, --sample-graph FILE  subset augmented graph to sample graph via Locus file
  -t, --threads N          for parallel tasks, use this many threads
  -h, --help               print this help message to stderr and exit

```


<a id="mpmap"/>

## mpmap: splice-aware multipath alignment of short reads


```
usage: vg mpmap [options] -x graph.xg -g index.gcsa [-f reads1.fq [-f reads2.fq] | -G reads.gam] > aln.gamp
Multipath align reads to a graph.

basic options:
  -h, --help                print this help message to stderr and exit
graph/index:
  -x, --graph-name FILE     graph (required; XG recommended but other formats
                            are acceptable: see `vg convert`)
  -g, --gcsa-name FILE      use this GCSA2 (FILE) & LCP (FILE.lcp) index pair
                            for MEMs (required; see `vg index`)
  -d, --dist-name FILE      use this snarl distance index for clustering
                            (recommended, see `vg index`)
  -s, --snarls FILE         align to alternate paths in these snarls
                            (unnecessary if providing -d, see `vg snarls`)
input:
  -f, --fastq FILE          input FASTQ (possibly gzipped), can be given twice
                            for paired ends (for stdin use -)
  -i, --interleaved         input contains interleaved paired ends
  -C, --comments-as-tags    intepret comments in name lines as SAM-style tags
                            and annotate alignments with them
algorithm presets:
  -n, --nt-type TYPE        sequence type preset: 'DNA' for genomic data,
                            'RNA' for transcriptomic data [RNA]
  -l, --read-length TYPE    read length preset: {very-short, short, long}
                            (approx. <50bp, 50-500bp, and >500bp) [short]
  -e, --error-rate TYPE     error rate preset: {low, high}
                            (approx. PHRED >20 and <20) [low]
output:
  -F, --output-fmt TYPE     format to output alignments in:
                            'GAMP' for multipath alignments,
                            'GAM'/'GAF' for single-path alignments,
                            'SAM'/'BAM'/'CRAM' for linear reference alignments
                            (may also require -S) [GAMP]
  -S, --ref-paths FILE      paths in graph are 1) one per line in a text file
                            or 2) in an HTSlib .dict, to treat as
                            reference sequences for HTSlib formats (see -F)
                            [all reference paths, all generic paths]
      --ref-name NAME       reference assembly in graph to use for
                            HTSlib formats (see -F) [all references]
  -N, --sample NAME         add this sample name to output
  -R, --read-group NAME     add this read group to output
  -p, --suppress-progress   do not report progress to stderr
computational parameters:
  -t, --threads INT         number of compute threads to use [all available]

advanced options:
algorithm:
  -X, --not-spliced         do not form spliced alignments, even with -n RNA
  -M, --max-multimaps INT   report up to INT mappings per read [10 RNA / 1 DNA]
  -a, --agglomerate-alns    combine separate multipath alignments into
                            one (possibly disconnected) alignment
  -r, --intron-distr FILE   intron length distribution
                            (from scripts/intron_length_distribution.py)
  -Q, --mq-max INT          cap mapping quality estimates at this much [60]
  -b, --frag-sample INT     look for INT unambiguous mappings to
                            estimate the fragment length distribution [1000]
  -I, --frag-mean FLOAT     mean for pre-determined fragment length distribution
                            (also requires -D)
  -D, --frag-stddev FLOAT   standard deviation for pre-determined fragment
                            length distribution (also requires -I)
  -G, --gam-input FILE      input GAM (for stdin, use -)
  -u, --map-attempts INT    perform up to INT mappings per read (0 for no limit)
                            [24 paired / 64 unpaired]
  -c, --hit-max INT         use at most this many hits for any match seeds
                            (0 for no limit) [1024 DNA / 100 RNA]
scoring:
  -A, --no-qual-adjust      do not perform base quality adjusted alignments
                            even when base qualities are available
  -q, --match INT           use INT match score [1]
  -z, --mismatch INT        use INT mismatch penalty [4 low error, 1 high error]
  -o, --gap-open INT        use INT gap open penalty [6 low error, 1 high error]
  -y, --gap-extend INT      use INT gap extension penalty [1]
  -L, --full-l-bonus INT    add INT score to alignments that align each
                            end of the read [mismatch+1 short, 0 long]
  -w, --score-matrix FILE   use this 4x4 integer substitution scoring matrix
                            (in the order ACGT)
  -m, --remove-bonuses      remove full length alignment bonus in reported score

```


<a id="pack"/>

## pack: convert alignments to a compact coverage index


```
usage: vg pack [options]
options:
  -x, --xg FILE          use this basis graph (does not have to be xg format)
  -o, --packs-out FILE   write compressed coverage packs to this output file
  -i, --packs-in FILE    begin by summing coverage packs from each provided FILE
  -g, --gam FILE         read alignments from this GAM file ('-' for stdin)
  -a, --gaf FILE         read alignments from this GAF file ('-' for stdin)
  -d, --as-table         write table on stdout representing packs
  -D, --as-edge-table    write table on stdout representing edge coverage
  -u, --as-qual-table    write table on stdout representing average node mapqs
  -e, --with-edits       record and write edits
                         rather than only recording graph-matching coverage
  -b, --bin-size N       number of sequence bases per CSA bin [inf]
  -n, --node ID          write table for only specified node(s)
  -N, --node-list FILE   white space or line delimited list of nodes to collect
  -Q, --min-mapq N       ignore reads with MAPQ < N
                         and positions with base quality < N [0]
  -c, --expected-cov N   expected coverage.  used only for memory tuning [128]
  -s, --trim-ends N      ignore the first and last N bases of each read
  -t, --threads N        use N threads [numCPUs]
  -h, --help             print this help message to stderr and exit

```


<a id="paths"/>

## paths: traverse paths in the graph


```
usage: vg paths [options]
  -h, --help                print this help message to stderr and exit
input:
  -x, --xg FILE             use the paths and haplotypes in this graph FILE
                            Supports GBZ haplotypes. (also accepts -v, --vg)
  -g, --gbwt FILE           use the threads in the GBWT index in FILE instead 
                            of graph paths (graph also required for most output 
                            options)
output graph (.vg format):
  -d, --drop-paths          output a graph with the selected paths removed
  -r, --retain-paths        output a graph with only the selected paths retained
  -n, --normalize-paths     output a graph where equivalent paths in a site are
                            merged (using selected paths to snap to if possible)
output path data:
  -X, --extract-gam         print (as GAM alignments) stored paths in the graph
  -A, --extract-gaf         print (as GAF alignments) stored paths in the graph
  -L, --list                print (one per line) path (or thread) names
  -E, --lengths             print a list of path names (as with -L)
                            but paired with their lengths
  -M, --metadata            print a table of path names and their metadata
  -C, --cyclicity           print a list of path names (as with -L)
                            but paired with flag denoting the cyclicity
  -F, --extract-fasta       print the paths in FASTA format
  -c, --coverage            print the coverage stats for selected paths
                            (not including cycles)
  -N, --node-list FILE      given a set of nodes (one per line), print the path
                            offsets of each selected path traversing each node
path selection:
  -p, --paths-file FILE     select paths named in a file (one per line)
  -Q, --paths-by STR        select paths with the given name prefix
  -S, --sample STR          select haplotypes or reference paths for this sample
  -a, --variant-paths       select variant paths added by 'vg construct -a'
  -G, --generic-paths       select generic, non-reference, non-haplotype paths
  -R, --reference-paths     select reference paths
  -H, --haplotype-paths     select haplotype paths
      --exclude-sample STR  exclude paths belonging to this sample
graph reference computation:
  -u, --compute-gref        compute graph reference path cover, written as
                            a gref_ copy of each reference path plus the
                            fragments hanging off it (GRCh38#0#chr1 gives
                            gref_GRCh38#0#chr1, gref_GRCh38#0#chr1_1_alt...)
                            (use -Q to select reference paths)
  -l, --min-gref-len N      minimum gref fragment length [50]
      --gref-segs FILE      write a table of the gref fragments to FILE, one
                            row each, with a '#' header naming the columns.
                            Columns 1-6 are a BED6 on the source haplotype
configuration:
  -o, --overlay             apply a ReferencePathOverlayHelper to the graph
  -t, --threads N           number of threads to use [all available]
                            applies to -n (snarl finding) and -u (gref)
      --progress, --verbose print progress and gref coverage summary

```


<a id="primers"/>

## primers: filter primers for low variation


```
usage: vg primers [options] input.primer3 > filtered_primers.out

options:
  -x, --xg-path FILE               use this XG graph (required)
  -d, --dist-index FILE            use this distance index (required)
  -r, --r-index FILE               use this r index (required)
  -g, --gbz FILE                   use this GBZ file (required)
  -M, --minimizers FILE            use this minimizer file for mapping
                                   the template sequence, if necessary
  -Z, --zipcodes FILE              use this zipcode file for mapping
                                   the template sequence, if necessary
  -v, --variation-threshold FLOAT  output primers that work for at least
                                   this share of haplotypes [0.8]
  -l, --tolerance INT              allow INT difference between min & max sizes
                                   compared to the linear product size [10]
  -n, --minimum-size INT           minimum product size allowed (overrides -l)
  -m, --maximum-size INT           maximum product size allowed (overrides -l)
  -a, --all-primers                output all primers
  -h, --help                       print this help message to stderr and exit

```


<a id="prune"/>

## prune: prune the graph for GCSA2 indexing


```
usage: vg prune [options] <graph.vg> >[output.vg]

Prunes the complex regions of the graph for GCSA2 indexing.
Pruning the graph removes embedded paths.

Pruning parameters:
  -k, --kmer-length N    kmer length used for pruning
                         defaults: 24 with -P; 24 with -r; 24 with -u
  -e, --edge-max N       remove the edges on kmers making > N edge choices
                         defaults: 3 with -P; 3 with -r; 3 with -u
  -s, --subgraph-min N   remove subgraphs of < N bases
                         defaults: 33 with -P; 33 with -r; 33 with -u
  -M, --max-degree N     if N > 0, remove nodes with degree > N before pruning
                         defaults: 0 with -P; 0 with -r; 0 with -u

Pruning modes (-P, -r, and -u are mutually exclusive):
  -P, --prune            simply prune the graph (default)
  -r, --restore-paths    restore the edges on non-alt paths
  -u, --unfold-paths     unfold non-alt paths and GBWT threads
  -v, --verify-paths     verify that the paths exist after pruning
                         (potentially very slow)

Unfolding options:
  -g, --gbwt-name FILE   unfold the threads from this GBWT index
  -m, --mapping FILE     store node mapping for duplicates (required with -u)
  -a, --append-mapping   append to the existing node mapping

Other options:
  -p, --progress         show progress
  -t, --threads N        use N threads [160]
  -d, --dry-run          determine the validity of the combination of options
  -h, --help             print this help message to stderr and exit


```


<a id="rna"/>

## rna: construct splicing graphs and pantranscriptomes


```
usage: vg rna [options] graph.[vg|pg|hg|gbz] > splicing_graph.[vg|pg|hg]

General options:
  -t, --threads INT          number of compute threads to use [1]
  -p, --progress             show progress
  -h, --help                 print this help message to stderr and exit

Input options:
  -n, --transcripts FILE     transcript file(s) in gtf/gff format (may repeat)
  -m, --introns FILE         intron file(s) in bed format (may repeat)
  -y, --feature-type NAME    parse only this feature type in the GTF/GFF
                             (parses all if empty) [exon]
  -s, --transcript-tag NAME  use this attribute tag in the GTF/GFf file(s) as ID
                             to group exons and name paths [transcript_id]
  -l, --haplotypes FILE      project transcripts onto haplotypes in GBWT index
  -z, --gbz-format           input graph is GBZ format (has graph & GBWT index)

Construction options:
  -j, --use-hap-ref          use haplotype paths in GBWT index as references
                             (disables projection)
  -e, --proj-embed-paths     project transcripts onto embedded haplotype paths
  -c, --path-collapse TYPE   collapse identical transcript paths across
                             no|haplotype|all paths [haplotype]
  -k, --max-node-length INT  chop nodes longer than INT (disable with 0) [0]
  -d, --remove-non-gene      remove intergenic and intronic regions
                             (deletes all paths in the graph)
  -o, --do-not-sort          do not topological sort and compact the graph
DON'T FORGET TO EMBED PATHS:
  -r, --add-ref-paths        add reference transcripts as embedded paths
  -a, --add-hap-paths        add projected transcripts as embedded paths

Output options:
  -b, --write-gbwt FILE      write pantranscriptome transcript paths as GBWT
  -v, --write-hap-gbwt FILE  write input haplotypes as a GBWT
                             with node IDs matching the output graph
  -f, --write-fasta FILE     write pantranscriptome transcript sequences to here
  -i, --write-info FILE      write pantranscriptome transcript info table as TSV
  -q, --out-exclude-ref      exclude reference transcripts from pantranscriptome
  -g, --gbwt-bidirectional   use bidirectional paths in GBWT index construction


```


<a id="sim"/>

## sim: simulate reads from a graph


```
usage: vg sim [options]
Samples sequences from an XG-indexed graph.

basic options:
  -h, --help                  print this help message to stderr and exit
  -x, --xg-name FILE          use the graph in FILE (required)
  -n, --num-reads N           simulate N reads or read pairs
  -l, --read-length N         simulate reads of length N
  -r, --progress              show progress information
output options:
  -a, --align-out             write alignments in GAM-format
  -q, --fastq-out             write reads in FASTQ format
  -J, --json-out              write alignments in JSON-format GAM (implies -a)
      --multi-position        annotate with multiple reference positions
simulation parameters:
  -F, --fastq FILE            match the error profile of NGS reads in FILE,
                              repeat for paired reads (ignores -l,-f)
  -I, --interleaved           reads in FASTQ (-F) are interleaved read pairs
  -s, --random-seed N         use this specific seed for the PRNG
  -e, --sub-rate FLOAT        base substitution rate [0.0]
  -i, --indel-rate FLOAT      indel rate [0.0]
  -d, --indel-err-prop FLOAT  proportion of trained errors from -F
                              that are indels [0.01]
  -S, --scale-err FLOAT       scale trained error probs from -F by FLOAT [1.0]
  -f, --forward-only          don't simulate from the reverse strand
  -p, --frag-len N            make paired end reads with fragment length N
  -v, --frag-std-dev FLOAT    use this standard deviation
                              for fragment length estimation
  -N, --allow-Ns              allow reads to be sampled with Ns in them
  -L, --use-average-length    with -F, auto-detect read length
                              as mean instead of mode
      --max-tries N           attempt sampling operations up to N times [100]
  -t, --threads N             number of compute threads (only when using -F) [1]
simulate from paths:
  -P, --path NAME             simulate from this path
                              (may repeat; cannot also give -T)
  -A, --any-path              simulate from any path (overrides -P)
  -m, --sample-name NAME      simulate from this sample (may repeat)
  -R, --ploidy-regex RULES    use this comma-separated list of colon-delimited
                              REGEX:PLOIDY rules to assign ploidies to contigs
                              not visited by the selected samples, or to all
                              contigs simulated from if no samples are used.
                              Unmatched contigs get ploidy 2
  -g, --gbwt-name FILE        use samples from this GBWT index
  -T, --tx-expr-file FILE     simulate from an expression profile formatted as
                              RSEM output (cannot also give -P)
  -H, --haplo-tx-file FILE    transcript origin info table from vg rna -i
                              (required for -T on haplotype transcripts)
  -u, --unsheared             sample from unsheared fragments
  -E, --path-pos-file FILE    output a TSV with sampled position on path
                              of each read (requires -F)

```


<a id="simplify"/>

## simplify: graph simplification


```
usage: vg simplify [options] old.vg >new.vg
general options:
  -h, --help              print this help message to stderr and exit
  -a, --algorithm NAME    simplification algorithm (small, rare) [small]
  -t, --threads N         use N threads to construct graph [numCPUs]
  -p, --progress          show progress
  -b, --bed-in FILE       BED file with the cordinates of the original paths
  -B, --bed-out FILE      output transformed features with new path coordinates
path snarl simplifier options:
  -P, --path-prefix STR   [NECESSARY TO SCALE PAST TINY GRAPHS]
                          all paths with this prefix selected as reference paths
                          (default: all reference-sense paths)
small snarl simplifier options:
  -m, --min-size N        remove leaf sites with fewer than N bases
                          (with -P, uses max allele length) involved [10]
  -i, --max-iterations N  perform up to N iterations of simplification [10]
  -L, --cluster F         cluster traversals whose length-weighted
                          similarity is >= F together [1.0]
  -k, --keep-paths        non-reference (-P) paths are removed by default.
                          use this flag to keep them (the resulting graph will
                          be more complex and possibly more difficult to load)
rare variant simplifier options:
  -v, --vcf FILE          use this VCF to determine variant frequency (required)
  -f, --min-freq FLOAT    remove variants with total alt frequency <FLOAT [0]
  -c, --min-count N       remove variants with total alt occurrence count <N [0]

```


<a id="snarls"/>

## snarls: compute snarls and their traversals


```
usage: vg snarls [options] graph > snarls.pb
       By default, a list of protobuf Snarls is written
general options:
  -A, --algorithm NAME      snarl algorithm {cactus/integrated} [integrated]
  -n, --named-coordinates   produce all outputs in named-segment (GFA) space
  -T, --include-trivial     report snarls that consist of a single edge
  -s, --sort-snarls         return snarls in sorted order by node ID
                            (for topologically ordered graphs)
  -w, --upweight-node N     upweight the node with ID N to push it to be part
                            of a top-level chain (may repeat)
  -P, --path-prefix NAME    upweight tips of paths with given prefix to orient
                            snarl tree. often necessary when running vg
                            haplotypes downstream
  -t, --threads N           number of threads to use [all available]
  -h, --help                print this help message to stderr and exit
traversals output options (note that these have no effect on the 
stdout .pb file):
  -r, --traversals OUTFILE  output SnarlTraversals for ultrabubbles
                            to OUTFILE (inspect with vg view -Ej)
  -e, --path-traversals     only consider traversals that correspond to paths in
                            the graph (-m ignored)
  -l, --leaf-only           limit --traversals output to leaf ultrabubbles
  -o, --top-level           limit --traversals output to top level ultrabubbles
  -a, --any-snarl-type      include any snarl type in --traversals output
                            (not limiting to ultrabubbles)
  -m, --max-nodes N         only compute traversals for snarls with <= N nodes
                            (with degree > 1) [10]
  -v, --vcf FILE            for -r, use VCF-based traversal finder instead of
                            exhaustive traversal finder with -r
  -f, --fasta FILE          reference as FASTA (required for SVs by -v)
  -i, --ins-fasta FILE      insertions as FASTA (required for SVs by -v)

```


<a id="stats"/>

## stats: metrics describing graph and alignment properties


```
usage: vg stats [options] [<graph file>]
options:
  -z, --size               size of graph
  -N, --node-count         number of nodes in graph
  -E, --edge-count         number of edges in graph
  -l, --length             length of sequences in graph
  -L, --self-loops         number of self-loops
  -s, --subgraphs          describe subgraphs of graph
  -H, --heads              list the head nodes of the graph
  -T, --tails              list the tail nodes of the graph
  -e, --nondeterm          list the nondeterministic edge sets
  -c, --components         print the strongly connected components of the graph
  -A, --is-acyclic         print if the graph is acyclic or not
  -n, --node ID            consider node with the given id
  -d, --to-head            show distance to head for each provided node
  -t, --to-tail            show distance to tail for each provided node
  -a, --alignments FILE    compute stats for reads aligned to the graph
  -r, --node-id-range      X:Y where X and Y are the smallest and largest
                           node id in the graph, respectively
  -o, --overlap PATH       for each overlapping path mapping in the graph write:
                              PATH, other_path, rank1, rank2
                           multiple allowed; limit comparison to those provided
  -O, --overlap-all        print overlap table for cartesian product of paths
  -R, --snarls             print statistics for each snarl
      --snarl-contents     print table of <snarl, depth, parent, node ids>
      --snarl-sample NAME  print BED-like reference coordinates on given sample
  -C, --chains             print statistics for each chain
  -F, --format             graph type {VG-Protobuf, PackedGraph, HashGraph, XG}
                           Can't detect Protobuf if graph read from stdin
  -D, --degree-dist        print degree distribution of the graph.
  -b, --dist-snarls FILE   print sizes/depths of the snarls in distance index
  -p, --threads N          number of threads to use [all available]
  -v, --verbose            output longer reports
  -P, --progress           show progress
  -h, --help               print this help message to stderr and exit

```


<a id="surject"/>

## surject: map alignments onto specific paths


```
usage: vg surject -x graph.gbz --read-length [short|long] [options] <aln.gam> >out.gam
Transforms alignments to be relative to particular paths.

options:
  -x, --xg-name FILE            use this graph or XG index (required)
  -t, --threads N               number of threads to use
  -D, --read-length TYPE        read length preset: {short, long}
  -p, --into-path NAME          surject into this path or its subpaths (may
                                  repeat)
                                  default: reference, then non-alt generic
  -F, --into-paths FILE         surject into path names listed in
                                  HTSlib sequence dictionary or path list
                                  FILE
  -n, --into-ref NAME           surject into this reference assembly
  -d, --diploid-map NAME        jointly surject placements into a diploid
                                  assembly NAME
                                  use -i for consecutive interleaved
                                  placement pairs
      --fragment-mean X         paired diploid fragment mean (requires
                                  --fragment-stdev)
      --fragment-stdev X        paired diploid fragment standard deviation
                                  default: learn from confident pairs;
                                  otherwise score-only
      --fragment-sample-size N  confident pairs for learning [1000]
      --fragment-buffer-size N  max read pairs to hold while learning
                                  fragment lengths [10000]
  -M, --multimap                include secondary alignments to all
                                  overlapping paths instead of just primary
  -G, --gaf-input               input file is GAF instead of GAM
  -m, --gamp-input              input file is GAMP instead of GAM
  -c, --cram-output             write CRAM instead of GAM to stdout
  -b, --bam-output              write BAM instead of GAM to stdout
  -s, --sam-output              write SAM instead of GAM to stdout
  -i, --interleaved             input is interleaved paired-ended, so pair
                                  reads
                                  when outputting HTS formats (SAM/BAM/CRAM)
  -U, --force-unpaired          surject reads as unpaired even if they
                                  appear paired
  -f, --max-frag-len N          reads with fragment lengths greater than N
                                  won't be
                                  marked properly paired in HTS formats.
                                  0 for unlimited. Paired diploid mode
                                  defaults to
                                  mean + 6 standard deviations when a
                                  fragment-length
                                  model is available; otherwise unlimited.
  -u, --supplementary           divide into supplementary alignments as
                                  necessary
  -B, --left-align              attempt to left-align indels
  -l, --subpath-local           let the multipath mapping surjection produce
                                  local
                                  (rather than global) alignments
  -T, --max-tail-len N          only align up to N bases of read tails
                                  [10000]
  -g, --max-graph-scale X       make reads unmapped if alignment target
                                  subgraph
                                  size exceeds read length by a factor of X 
                                  (default: 819.2 or 134218 with -S)
  -P, --prune-low-cplx          prune short/low complexity anchors in
                                  realignment
                                  (on by default for long reads)
      --no-prune-low-cplx       disable anchor pruning
  -j, --prune-tail-region       prune anchors lying fully inside
                                  mapper-declared
                                  tail regions
  -I, --max-slide N             look for offset duplicates of anchors up to
                                  N bp
                                  away when pruning (default: 6)
  -a, --max-anchors N           use <= N anchors per target path [unlimited]
  -S, --spliced                 interpret long deletions against paths
                                  as spliced alignments
  -A, --qual-adj                adjust scoring for base qualities, if
                                  available
  -E, --extra-gap-cost N        for dynamic programming, add N to the gap
                                  open cost
                                  of the 10x-scaled scoring parameters
  -N, --sample NAME             set this sample name for all reads
  -R, --read-group NAME         set this read group for all reads
  -L, --list-all-paths          annotate SAM records with a list of all
                                  attempted
                                  re-alignments to paths in SS tag
  -H, --graph-aln               annotate SAM records with cs-style
                                  difference string
                                  of the pre-surjected graph alignment in GR
                                  tag
      --off-ref-position        annotate SAM records that become unmapped
                                  during
                                  surject with the nearest ref. position in
                                  the NR tag
  -C, --compression N           level for compression [0-9]
  -V, --no-validate             skip checking whether alignments plausibly
                                  are
                                  against the provided graph
  -w, --watchdog-timeout N      warn when reads take more than N seconds to
                                  surject
  -r, --progress                show progress
  -h, --help                    print this help message to stderr and exit

```


<a id="test"/>

## test: run unit tests


```

```


<a id="trace"/>

## trace: trace haplotypes


```
usage: vg trace [options]
Trace and extract haplotypes from an index

options:
  -x, --index FILE            use this XG index or graph
  -G, --gbwt-name FILE        use GBWT haplotype index instead of any in graph
  -n, --start-node INT        start at this node ID
  -d, --extend-distance INT   extend search this many nodes [50]
  -a, --annotation-path FILE  output file for haplotype frequency annotations
  -j, --json                  output subgraph in json instead of protobuf
  -h, --help                  print this help message to stderr and exit

```


<a id="unitigs"/>

## unitigs: cover haplotype k-mers with walks for linear scanning


```
usage: vg unitigs [options] graph.gbz > tigs.fa
Cover every k-mer spelled by the haplotypes in a GBZ with graph walks.
Scanning the FASTA output sees each canonical haplotype k-mer once.

options:
  -k, --kmer-length N   k-mer length, at least 2 (required)
  -r, --gref            leave out k-mers that lie along a gref path (made by
                        vg paths -u), so the output complements the gref
  -g, --gaf FILE        write the graph walk of each tig to FILE as GAF, with
                        the graph's name and this command in its header
  -n, --name-prefix S   name the tigs S1, S2, ... [u]
  -t, --threads N       number of threads to use [all available]
  -p, --progress        show progress and statistics
  -h, --help            print this help message to stderr and exit

output:
  With --gref, the FASTA header of a tig has its name and its segments:
    >u7 PATH:START-END:STRAND[,PATH:START-END:STRAND...]
  There is one segment for each stretch of the tig that aligns to one gref
  path, in order along the tig. START-END is the part of the path that the
  stretch aligns to, 1-based and inclusive, with START <= END. STRAND is - if
  the tig reads the path in reverse. PATH has no subrange and the coordinates
  are on the full path, so PATH:START-END is a samtools region for a gref
  path with no subrange. A tig with no base on the gref has * for its
  segments. Without --gref the header is the name alone.

  Each tig is written in the orientation that reads more of its gref bases
  forward. The tigs are numbered in order of their first segment: by PATH
  without any _<N>_alt, in byte order, with that path before its fragments
  (PATH_<N>_alt) and the fragments in order of N, then by START. Tigs with
  no base on the gref come last.

  Each line of the GAF has these tags:
    sp:i  number of times the paths of the GBZ contain the walk of the tig,
          in either orientation
    gr:Z  with --gref, the segments with a CIGAR each, as
          PATH:START-END:STRAND:CIGAR. The CIGAR (=, X, I, D) aligns the
          stretch to the path and reads from START to END, so on the -
          strand it is in the reverse of tig order. Tig bases off the gref
          are insertions: before the first segment they go at its start,
          and otherwise at the end, along the tig, of the segment before
          them. Bases that take the place of the start or the end of a
          fragment are edits against the fragment instead. A tig with no
          base on the gref has *:<length>I.

```


<a id="validate"/>

## validate: validate the semantics of a graph or GAM


```
usage: vg validate [options] [graph]
Validate the graph.

options:
default: check all aspects of the graph; if options are specified do only those
  -o, --orphans    verify that all nodes have edges
  -a, --gam FILE   verify that edits in the alignment fit on nodes in the graph
  -A, --gam-only   do not verify the graph itself, only the alignment
  -c, --check-seq  check that the edits in alignment correctly report matches
  -h, --help       print this help message to stderr and exit

```


<a id="vectorize"/>

## vectorize: transform alignments to simple ML-compatible vectors


```
usage: vg vectorize [options] -x <index.xg> <alignments.gam>
Vectorize a set of alignments to a variety of vector formats.

options: 
  -x, --xg FILE              an XG index or graph of interest
  -g, --gcsa FILE            a GCSA2 index to use if generating MEM sketches
  -l, --aln-label LABEL      output all alignments with name LABEL
  -f, --format               tab-delimit output so it can be used in R.
  -A, --annotate             create a header with each node/edge's name
                             and a column with alignment names.
  -a, --a-hot                instead of a 1-hot, output a vector of {0|1|2}
                             for covered, reference, or alt.
  -w, --wabbit               output a format that's friendly to vowpal wabbit
  -M, --wabbit-mapping FILE  output the mappings used for vowpal wabbit classes
                             (default: print to stderr)
  -m, --mem-sketch           generate a MEM sketch of a given read based on GCSA
  -p, --mem-positions        add the positions to the MEM sketch of a given read
                             based on the GCSA
  -H, --mem-hit-max N        ignore MEMs with more than this many hits when
                             extracting poisitions
  -i, --identity-hot         output a score vector for each alignment based on
                             percent identity and coverage
  -h, --help                 print this help message to stderr and exit

```


<a id="version"/>

## version: version information


```
usage: vg version
options: 
  -s, --slug           print only the one-line, whitespace-free version string
  -h, --help           print this help message to stderr and exit


```


<a id="view"/>

## view: format conversions for graphs and alignments


```
usage: vg view [options] [ <graph> | <aln.gam> | <read1.fq> [<read2.fq>] ]
options:
  -g, --gfa                 output GFA format (default)
  -F, --gfa-in              input GFA format, reducing overlaps if they occur
  -v, --vg                  output VG format [DEPRECATED, use vg convert]
  -V, --vg-in               input VG format only
  -j, --json                output JSON format
  -J, --json-in             input JSON format (use with e.g. -a as necessary)
  -c, --json-stream         streaming conversion of a VG format graph
                            in line delimited JSON format
                            (this cannot be loaded directly via -J)
  -G, --gam                 output GAM format (vg alignment format)
  -Z, --translation-in      input is a graph translation description
  -t, --turtle              output RDF/turtle format (can not be loaded by VG)
  -T, --turtle-in           input turtle format.
  -r, --rdf-base-uri URI    set base uri for the RDF output
  -a, --align-in            input GAM format, or JSON version of GAM format
  -A, --aln-graph GAM       add alignments from GAM to the graph
  -q, --locus-in            input is Locus format, or JSON version of it
  -z, --locus-out           output is Locus format
  -Q, --loci FILE           input is Locus format for use by dot output
  -d, --dot                 output dot format
  -S, --simple-dot          simple alignments & no node labels in dot output
  -u, --noseq-dot           show size instead of sequence in dot output
  -e, --ascii-labels        label paths/superbubbles with char/colors vs. emoji
  -Y, --ultra-label         label nodes with emoji/colors for ultrabubbles
  -m, --skip-missing        skip mappings to nodes not in the graph
                            when drawing alignments
  -C, --color               color nodes not in reference path (DOT OUTPUT ONLY)
  -p, --show-paths          show paths in dot output
  -w, --walk-paths          add labeled edges to represent paths in dot output
  -n, --annotate-paths      add labels to edges to represent paths in dot output
  -M, --show-mappings       with -p, print the mappings in each path in JSON
  -I, --invert-ports        invert edge ports in dot so that ne->nw is reversed
  -s, --random-seed N       use this seed for path symbols in dot output
  -b, --bam                 input BAM or other htslib-parseable alignments
  -f, --fastq-in            input fastq (output defaults to GAM). Takes two
                            positional file arguments if paired
  -X, --fastq-out           output fastq (input defaults to GAM)
  -i, --interleaved         fastq is interleaved paired-ended
  -L, --pileup              output VG Pileup format
  -l, --pileup-in           input VG Pileup format, or JSON version of it
  -B, --distance-in         input distance index
  -R, --snarl-in            input VG Snarl format
  -E, --snarl-traversal-in  input VG SnarlTraversal format
  -K, --multipath-in        input VG MultipathAlignment format (GAMP),
                            or JSON version of it
  -k, --multipath           output VG MultipathAlignment format (GAMP)
  -D, --expect-duplicates   don't warn about duplicate nodes or edges
  -x, --extract-tag TAG     extract and concatenate messages with the given tag
      --first               only extract first message with the requested tag
      --verbose             explain the file being read with --extract-tag
  -7, --threads N           for parallel operations use this many threads [1]
  -h, --help                print this help message to stderr and exit

```


<a id="zipcode"/>

## zipcode: find distances between seeds using zipcodes


```
usage: vg test zipcodes on minimizers from reads [options] input.gam > output.gam

basic options:
  -h, --help                    print this help message to stderr and exit
  -x, --xg-name FILE            use this XG index or graph (required)
  -m, --minimizer-name FILE     use this minimizer index
  -d, --dist-name FILE          use this distance index (required)
  -c, --hit-cap INT             ignore minimizers with >INT locations [10]
computational parameters:
  -t, --threads INT             number of compute threads to use

```


BUGS
====

Bugs can be reported at: https://github.com/vgteam/vg/issues

For technical support, please visit: https://www.biostars.org/tag/vg/





