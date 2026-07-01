Welcome to the `vg` wiki!

**In a hurry? Check our [[Quickstart]] guide.**

Variation graphs are powerful objects capable of describing populations of genomes. `vg` provides a set of tools to construct, manipulate, and visualize them in the context of genome informatics.

Please feel free to edit and extend this wiki! For any questions or concerns please use the issues page in this repository, or drop by [the vg chat on gitter](https://gitter.im/vgteam/vg) or irc (#vg in freenode).

## VG's formats and some basic usage

* Formats:
  * [[File Types]]
  * [[Extra details on vg file formats]]
  * [[Graph Alignment Format in vg]] (or [full GAF specification](https://github.com/vgteam/vg/blob/master/doc/static/GAF.md))
  * [[Multipath alignments and the GAMP format]]
* [[Basic Operations]]
* [[Working with Long Reads|Mapping long reads with Giraffe]]
* [[Haplotype Sampling]]
* [[Troubleshooting]]
* [[Programming with the vg API]]
* [[Path Metadata Model]]

## Graph / index construction

* [[Construction examples]]
* [[Automatic index construction|Automatic indexing for read mapping and downstream inference]]
* [[Manual index construction|Index Construction]]
* [[Building and manipulating GBWTs with vg gbwt|VG GBWT Subcommand]]
* [[Dealing with huge datasets|Indexing Huge Datasets]]

## Read alignment

* `vg giraffe`: [[Mapping short reads with Giraffe]]
* `vg giraffe`: [[Mapping long reads with Giraffe]]
* `vg giraffe`: [[Giraffe best practices]]
* `vg giraffe`: [[Mapping to a personalized reference with Haplotype Sampling|Haplotype Sampling]]
* `vg mpmap`: [[Multipath alignments and vg mpmap]]
* Large genomes tutorial: [[Working with a whole genome variation graph]]
* Comparisons: [[Evaluating alignment performance using simulation]]

## Other VG tools

* Visualizing graphs:
    * [[Introduction to visualization]]
    * [[Complex graph visualization]]
* [[SV genotyping and variant calling]]
* [[Simulating reads with vg sim]]
* [[Transcriptomic analyses]] and RNASeq
* [[Long‐read RNA‐seq with pre‐existing pangenome]]
* [[Changing references]] (How to modify which paths in a GBWT or GBZ are considered a "reference")
* [[Linear references and vg]]
* [[VCF export with vg deconstruct]]
* [[Getting alignment statistics with vg filter]]

## VG Project Management

* [[Releases]]
* [[Roadmap]]
* [[Draft Changelog]]
* [[Testable Documentation]]
* [[Debian Packaging]]

## VG RDF

* [[RDF:-for-VG]]
* [2 ecoli genomes, with ensembl and uniprot annotation](/vgteam/vg/wiki/VG-RDF,-the-Ensembl-bacteria-E.-coli-genome-hack-attack)

## Understanding variation graphs

* [[Variation graphs]]
* [[Snarls and chains]]