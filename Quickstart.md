<!-- !test program bash -eo pipefail -->

<!-- Tutorial -->

Here's a sampling of a few things you can use `vg` to do. Check out `vg help` for a full list of commands, or see the [manpage](https://github.com/vgteam/vg/wiki/vg-manpage).

These commands use the files in the `vg/test` directory; run from within that directory.

First, let's [construct](https://github.com/vgteam/vg/wiki/Construction-Examples) a pangenome graph:

<!-- !test check construct a small graph -->
```
# Construct pangenome graph from a multiple sequence alignment
vg construct --msa small/xy.fa > xy.vg
# Print out information about the graph
vg paths --metadata -x xy.vg
```

Look, our graph has two paths in it!

```
#NAME   SENSE   SAMPLE  HAPLOTYPE       LOCUS   PHASE_BLOCK     SUBRANGE
x       GENERIC NO_SAMPLE_NAME  NO_HAPLOTYPE    x       NO_PHASE_BLOCK  NO_SUBRANGE
y       GENERIC NO_SAMPLE_NAME  NO_HAPLOTYPE    y       NO_PHASE_BLOCK  NO_SUBRANGE
```

We can import graphs from other formats into vg-land too. For example, here we take a GFA and end up with a [fully indexed](https://github.com/vgteam/vg/wiki/Automatic-indexing-for-read-mapping-and-downstream-inference) GBZ.

<!-- !test check autoindex a GFA -->
```
vg autoindex --workflow sr-giraffe --gfa graphs/cactus-BRCA2.gfa --prefix BRCA2
```

Now we can [align reads](https://github.com/vgteam/vg/wiki/Mapping-short-reads-with-Giraffe) to that GBZ:

<!-- !test check align to GBZ -->
```
vg giraffe --gbz BRCA2.giraffe.gbz --fastq reads/cactus-BRCA2.fastq \
    --progress --threads 10 > aligned.gam
```

And print out statistics about those alignments:

<!-- !test check run alignment stats -->
```
vg stats -a aligned.gam
```

Looking good!

```
Total alignments: 1000
Total primary: 1000
Total secondary: 0
Total aligned: 1000
Total perfect: 851
Total gapless (softclips allowed): 1000
Total paired: 0
Total properly paired: 0
Alignment score: mean 109.175, median 110, stdev 2.08432, max 110 (851 reads)
Mapping quality: mean 59.986, median 60, stdev 0.312736, max 60 (998 reads)
Insertions: 0 bp in 0 read events
Deletions: 0 bp in 0 read events
Substitutions: 165 bp in 165 read events
Matches: 99835 bp (99.835 bp/alignment)
Softclips: 0 bp (0% of bases, 0 bp/alignment) in 0 read events
Total time: 0.0560591 seconds
Speed: 17838.3 reads/second
```

Finally, let's compute coverage/depth along the graph:

<!-- !test check coverage -->
```
vg pack -x BRCA2.giraffe.gbz --gam aligned.gam --as-table > cov.table
head cov.table
```

Some nice info here:

```
seq.pos node.id node.offset     coverage
0       1156    0       2
1       1156    1       2
2       1156    2       2
3       1156    3       2
4       1156    4       2
5       1156    5       2
6       1156    6       2
7       1156    7       2
8       1156    8       2
```

This isn't a full list of operations, but hopefully it got you excited about what vg can do. Go forth and explore!