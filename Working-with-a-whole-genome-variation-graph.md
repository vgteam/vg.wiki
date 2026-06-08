<!-- Tutorial -->

These are the steps you'd require to generate and map to [[variation graphs]] based on GRCh37 and the 1000G phase 3 release.

Three files are required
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

This step should take about six hours when using 24 cores. The result will be a 7G pangenome graph (`thousand_genomes.giraffe.gbz`) and about 85G of indexes.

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