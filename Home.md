Welcome to the `vg` wiki!

**In a hurry? Check our [[Quickstart]] guide or some [[Basic Operations]].**

[[Variation graphs]] are powerful objects capable of describing populations of genomes. `vg` provides a set of tools to construct, manipulate, and visualize them in the context of genome informatics.

Please feel free to edit and extend this wiki! For any questions or concerns please use the issues page in this repository, or drop by [the vg chat on gitter](https://gitter.im/vgteam/vg) or irc (#vg in freenode).

## Tutorials

* Creating a graph from two *E. coli* assemblies: [[Graph & annotations for two E. coli strains]]
* Large genomes, from graph construction to read alignment: [[Working with a whole genome variation graph]]
* Simulate reads from a graph: [[Simulating reads with vg sim]]
* Linear vs. pangenome alignment comparisons: [[Evaluating alignment performance using simulation]]
* Aligning long RNA-seq reads to a GBZ-format pangenome: [[Long‐read RNA‐seq with pre‐existing pangenome]]

## Main pipeline

1. Get graph: [[Construction examples]] (or download a graph such as from [the HPRC](https://humanpangenome.org/)).  
    WARNING! Note that **nodes must be no more than 1024bp long**. `vg construct -m 1024` or `vg mod -X 1024` will chop nodes down to size. Or construct with `vg autoindex` to do it automatically.
2. Simplify graph for better read alignment: [[Haplotype Sampling]]
3. Index graph:
    - automatically (`vg autoindex`): [[Automatic index construction|Automatic indexing for read mapping and downstream inference]]
    - manually: [[Manual index construction|Index Construction]]
    - special considerations for large data: [[Dealing with huge datasets|Indexing Huge Datasets]]
4. Align reads:
    - short DNA-seq: [[Mapping short reads with Giraffe]]
    - short RNA-seq: [[Multipath alignments and vg mpmap]] (also see [[Transcriptomic analyses]])
    - long: [[Mapping long reads with Giraffe]]
5. Call variants: [[SV genotyping and variant calling]]

## Things you might need

* Export human-readable alignment information: [[Getting alignment statistics with vg filter]]
* Import and export linear references: [[Linear references and vg]]
* Modify which paths are considered "references": [[Changing references]] (also see [[Path Metadata Model]])
* Visualize graphs: [[Introduction to visualization]] & [[Complex graph visualization]]
* Turn a graph into a VCF: [[VCF export with vg deconstruct]]
* Filter primers based on the pangenome: [[Primer Filter]]

## General reference

* [[vg manpage]]
* [[Troubleshooting]]
* [[Giraffe best practices]]
* [[Building and manipulating GBWTs with vg gbwt|VG GBWT Subcommand]]
* [[Sequence deduplication in GBZ version 4]]
* [[Our internal Protobuf data model|Data Model]]
* [GRef](https://github.com/vgteam/vg/wiki/Graph-Coordinates-(gRef))
* [RDF](https://github.com/vgteam/vg/wiki/RDF%3A-for-VG)
* File formats
    - master table: [[File Types]] 
    - detailed descriptions: [[Extra details on vg file formats]]
    - GAF format (human-readable graph alignments): [[Graph Alignment Format in vg]] (or [full GAF specification](https://github.com/vgteam/vg/blob/master/doc/static/GAF.md))
    - GAMP format (multipath graph alignments): [[Multipath alignments and the GAMP format]]
* [[Giraffe server protocol]] (what a client of `vg giraffe-server` sends and gets back)

## Understanding our data formats

* How we conceptualize graphs: [[Variation graphs]]
* How we break down graphs: [[Snarls and chains]]
* How we store paths: [[Path Metadata Model]]

## VG Development

* [[Releases]]
* [[Roadmap]]
* [[Draft Changelog]]
* [[Testable Documentation]]
* [[Debian Packaging]]
* [[Programming with the vg API]] (extend our code yourselves!)