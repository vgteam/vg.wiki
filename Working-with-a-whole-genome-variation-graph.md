<!-- Tutorial -->

These are the steps you'd require to generate, map to, and call variants from [[variation graphs]] based on GRCh37 and the 1000G phase 3 release.

**Last update:** September 2026. Run on [`vg v1.76.1 - Chomper`](https://github.com/vgteam/vg/releases/tag/v1.76.1).

***

> [!TIP]
> If you plan to call variants from a VCF that was used in graph construction (regenotype), you'll have to do things differently. See the alternate tutorial [here](https://github.com/vgteam/vg/wiki/Variation-graph-construction-for-regenotyping). 

Three files are required:
- the reference [`hs37d.fa`](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz) (3G uncompressed)
- the [p3v5b sites list from the 1000G](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz) (1.4G compressed)
- some [reads](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/data/HG00096/alignment/HG00096.chrom11.ILLUMINA.bwa.GBR.low_coverage.20120522.bam) to align (660M)

You'll need a system with at least 300G of RAM for indexing. To prepare, let's download the source files and unzip the reference:

```shell
# get the reference
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz
# and the 1000G VCF
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5c.20130502.sites.vcf.gz
# and its index
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5c.20130502.sites.vcf.gz.tbi
# and some reads
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/data/HG00096/alignment/HG00096.chrom11.ILLUMINA.bwa.GBR.low_coverage.20120522.bam
# unpack the reference
gunzip hs37d5.fa.gz
```

## Construction / indexing

If you want to construct the graph "by hand", so to speak, there are instructions in another wiki page: [[Construction Examples]]. However, most users should construct graphs via our [[streamlined automatic workflow|Automatic indexing for read mapping and downstream inference]]. 

```bash
ref=hs37d5.fa
vars=ALL.wgs.phase3_shapeit2_mvncall_integrated_v5c.20130502.sites.vcf.gz

vg autoindex --threads 24 -r "$ref" -v "$vars" --workflow sr-giraffe --prefix thousand_genomes
```

This step should take about four hours when using 24 cores. The result will be a 7G pangenome graph (`thousand_genomes.giraffe.gbz`) and about 85G of indexes (`thousand_genomes.dist`, `thousand_genomes.shortread.withzip.min`, `thousand_genomes.shortread.zipcodes`).

## Alignment

With the index created, we can map reads against it. In this case we'll use paired-end mapping based off of an interleaved FASTQ file. An easy way to generate one is to use `samtools sort -n` on an existing SAM/BAM/CRAM file, and then stream it into an interleaved FASTQ format with `samtools bam2fq`.

Assuming we a 32-core machine, we can use this command line to run mapping:

```bash
# sort the BAM file by read name so we can use the pairs in mapping
samtools sort -@ 16 -n HG00096.chrom11.ILLUMINA.bwa.GBR.low_coverage.20120522.bam > aln.rnsrt.bam
# convert the alignments to interleaved fastq and map
samtools bam2fq aln.rnsrt.bam | vg giraffe -if - -Z thousand_genomes.giraffe.gbz -t 32 > aln.gam
```

It should take around 8 minutes and a negligible amount of RAM to run on 32 threads.

We can then inspect the resulting alignments:

```bash
vg stats -a aln.gam
```

## Call VCF Variants

To call variants, we need to augment the graph with the paths generated during alignment. However, `vg augment` can take upwards of 10 hours on human-genome sized graphs. To get around this, we will first split up the graph and the alignments, so that each piece can then be called in parallel.

### Chunking the graph
First, we'll convert the gbz graph to xg format, as gbz graphs don't work with `vg augment`. 
```bash
vg convert -x thousand_genomes.giraffe.gbz > thousand_genomes.xg
```
This takes about 130GB of RAM and two hours to run on a negligible number of threads. 

Now that we have the graph in `.xg` format, we can split it into chunks along with the GAM.
```bash
# sort the GAM
vg gamsort aln.gam > aln.sorted.gam
# create a chunk for each connected component in the graph.
vg chunk -x thousand_genomes.xg -C -b chunk -g -a aln.sorted.gam
```
Chunking takes about 130GB of RAM and three hours to run on 24 threads.

This will create `.vg` graph files and corresponding GAM files for each chunk. There should be 86 chunks in total, where chunks 0-22 correspond to chromosomes and the others to unplaced contigs.

### Call variants on a chunk 
As an example, we'll call variants `chunk_0`, or chromosome 1.
```bash
# augment the graph chunk, filtering out mappings and bases with quality < 5, and breakpoints with coverage < 4
# the -s option is crucial
vg augment chunk_0.vg chunk_0.gam -s -m 4 -q 5 -Q 5 -A chunk_0_aug.gam > chunk_0_aug.vg

# compute the support
vg pack -x chunk_0_aug.vg -g chunk_0_aug.gam -o chunk_0_aug.pack

# call variants on the component
vg call chunk_0_aug.vg -k chunk_0_aug.pack -s HG00096 > 0.vcf 
```
Variant calling takes about 40GB of RAM and one hour to run on a negligible number of threads. 

### Merging VCFs
Once you have the VCFs for your desired chunks, you can merge them:
```bash
# merge chromosomes 0 through 22
bcftools concat -o HG00096.vcf {0..22}.vcf
```

Now that we have a whole-genome VCF, we can take a look at our variant calling results. For example, the total number of variants across the genome:
```bash
bcftools view -H HG00096.vcf | wc -l
```

>[!NOTE]
>To make it simpler to run this process at scale, check out [toil vg](https://github.com/vgteam/toil-vg).