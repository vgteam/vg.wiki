<!-- !test program bash -eo pipefail -->

This page covers how to manipulate "reference paths" in vg graphs, particularly the GBZ and GBWT formats. This may be useful if you, for example, wish to call against a path that is not a reference; you can artificially mark it as a reference and then pretend it is such.

- [Changing reference paths at GBZ build time](https://github.com/vgteam/vg/wiki/Changing-References#-at-gbz-build-time)
- [Changing reference paths in large GBZ and GBWT files with many haplotypes](https://github.com/vgteam/vg/wiki/Changing-References#-in-large-gbz-and-gbwt-files-with-many-haplotypes)
- [Changing reference paths to have multiple references](https://github.com/vgteam/vg/wiki/Changing-References#-to-have-multiple-references)

<!-- Reference -->

## What is a reference path?

Some [vg formats](https://github.com/vgteam/vg/wiki/File-Types), like GBZ, distinguish between paths of different types, or "senses". For example, we can put a P-line path `chr1` and a haplotype for sample `sample` on contig `chr1` into a GBZ file:

<!-- !test check Build a demonstration GBZ -->
```sh
cat >demo.gfa <<EOF
H	VN:Z:1.1
S	1	GATTACT
S	2	A
S	3	T
S	4	CATTAG
L	1	+	2	+	*
L	1	+	3	+	*
L	2	+	4	+	*
L	3	+	4	+	*
P	chr1	1+,2+,4+	*
W	sample1	0	chr1	0	14	>1>3>4
W	sample2	0	chr1	0	14	>1>2>4
EOF
vg gbwt -G demo.gfa --gbz-format -g demo.gbz
rm demo.gfa
```

Then we can inspect the path metadata as a TSV with `vg paths -M`:

<!-- !test in Dump path metadata -->
```sh
vg paths -M -x demo.gbz
```

The result will be:

<!-- !test out Dump path metadata -->
```
#NAME	SENSE	SAMPLE	HAPLOTYPE	LOCUS	PHASE_BLOCK	SUBRANGE
chr1	GENERIC	NO_SAMPLE_NAME	NO_HAPLOTYPE	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample1#0#chr1#0	HAPLOTYPE	sample1	0	chr1	0	NO_SUBRANGE
sample2#0#chr1#0	HAPLOTYPE	sample2	0	chr1	0	NO_SUBRANGE
```

## Changing reference paths...

Note that all of these methods operate at the sample level. They take all paths associated with a given sample and set them to a reference sense. As a result, if a path does not have an associated sample, it cannot be set as a reference. This may occur if you are importing from a GFA which has paths such as "chr9" with no associated sample.

Recommended method to get around this requirement is to produce an edited version of the GFA file. If the path is instead named "ref#0#chr9", then vg will notice the [PanSN format](https://github.com/pangenome/PanSN-spec) and set the sample name as "ref". Then, you can set "ref" as the reference sample.

### ... at GBZ build time

Tools like `vg surject` won't operate on haplotype paths by default. If we want to change the graph to make a haplotype path into a reference path, we can apply a transformation when converting formats to promote haplotypes for a sample:

<!-- !test check Convert to HashGraph while changing path sense -->
```sh
vg convert -a --ref-sample sample1 demo.gbz > demo-promoted.vg
```

If we check the path metadata again:

<!-- !test in Dump path metadata a second time -->
```sh
vg paths -M -x demo-promoted.vg
```

The result will be:

<!-- !test out Dump path metadata a second time -->
```
#NAME	SENSE	SAMPLE	HAPLOTYPE	LOCUS	PHASE_BLOCK	SUBRANGE
chr1	GENERIC	NO_SAMPLE_NAME	NO_HAPLOTYPE	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample1#0#chr1	REFERENCE	sample1	0	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample2#0#chr1#0	HAPLOTYPE	sample2	0	chr1	0	NO_SUBRANGE
```

Note that the sense of the path for sample `sample1` has changed to reference, and that its phase block information has been removed. Converting the resulting graph back to GBZ format, for use with `vg giraffe`, can be done like this:

<!-- !test check Rebuild gbwt -->
```sh
vg gbwt -x demo-promoted.vg --index-paths -g demo-reindexed.gbz --gbz-format 
```

### ... in large GBZ and GBWT files with many haplotypes

When there are a lot of haplotypes stored in a GBWT or GBZ, it can be infeasible to convert to `.vg` format and back to manipulate the references. In this case, you can edit the GBWT or GBZ file to adjust how the stored paths are interpreted.

In a GBWT or GBZ, some samples have reference paths, and other samples have haplotype paths. The samples which have reference paths are stored in a `reference_samples` tag in the GBWT tags section, analogous to the `RS` GFA header tag that vg supports. This tag contains a [space-separated](https://github.com/jltsiren/gbwtgraph/blob/58e22d6ff078e7326bf44ddf58a98c6592681ba6/src/utils.cpp#L31-L32) list of reference sample names (e.g. `RS:Z:GRCh38 CHM13`). See [[Extra details on vg file formats]] for further information.

If we look at this tag in the GBZ file with a reference that we just prepared:

<!-- !test in Dump tags -->
```sh
vg gbwt -Z --tags demo-reindexed.gbz | grep "^reference_samples"
```

The result will be:

<!-- !test out Dump tags -->
```
reference_samples	sample1
```

We can adjust the tag and write a modified GBZ file. (**Before version 1.53.0**, replace `--set-reference sample2` with `--set-tag "reference_samples=sample2`.)

<!-- !test check Change tags -->
```sh
vg gbwt -Z --set-reference sample2 --gbz-format -g demo-retagged.gbz demo-reindexed.gbz
```

Note that **the sample name should not contain any `#` characters**; [these are used in PanSN sequence names](https://github.com/pangenome/PanSN-spec) to delimit sample, phase, and contig portions of the name, and additionally in vg to append a phase block number to haplotypes. (See [[Path Metadata Model]].) If your graph has a path `HG002#1#ctg1234#0` which you would like to make into a reference path, add the tag `reference_samples=HG002`. 

After that, if we inspect the path metadata:

<!-- !test in Dump retagged path metadata -->
```sh
vg paths -M -x demo-retagged.gbz
```

The result will be:

<!-- !test out Dump retagged path metadata -->
```
#NAME	SENSE	SAMPLE	HAPLOTYPE	LOCUS	PHASE_BLOCK	SUBRANGE
chr1	GENERIC	NO_SAMPLE_NAME	NO_HAPLOTYPE	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample1#0#chr1#0	HAPLOTYPE	sample1	0	chr1	0	NO_SUBRANGE
sample2#0#chr1	REFERENCE	sample2	0	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
```

**Note that path name has changed** to reflect its new status as a reference. Haplotypes have a `#0` (or `#1`, `#2`, etc.) at the end to denote "phase block", in case the entire underlying contig is not phased together in the sample. Reference paths do not have this, but can instead have a trailing bracketed number to indicate that they represent only part of a full contig, starting at that offset (as would be found in an extracted subgraph or if part of the graph is removed). See [[Path Metadata Model]] for more information on how these names are generated for GBZ graphs from the GBZ's structured metadata.

### ... to have multiple references

Instead of a single reference sample name, we can use a list of them. (**Before version 1.53.0**, use `--set-reference sample2` with `--set-tag "reference_samples=sample1 sample2"`.)

<!-- !test check Tag multiple references -->
```sh
vg gbwt -Z --set-reference sample1 --set-reference sample2 --gbz-format -g demo-multi.gbz demo-reindexed.gbz
```

Starting from **version 1.53.0**, you can instead use the `--set-reference` option multiple times: `--set-reference sample1 --set-reference sample2`.

If we inspect the path metadata once again:

<!-- !test in Dump multi-sample path metadata -->
```sh
vg paths -M -x demo-multi.gbz
```

The result will be:

<!-- !test out Dump multi-sample path metadata -->
```
#NAME	SENSE	SAMPLE	HAPLOTYPE	LOCUS	PHASE_BLOCK	SUBRANGE
chr1	GENERIC	NO_SAMPLE_NAME	NO_HAPLOTYPE	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample1#0#chr1	REFERENCE	sample1	0	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
sample2#0#chr1	REFERENCE	sample2	0	chr1	NO_PHASE_BLOCK	NO_SUBRANGE
```

You can use this to allow you to `vg surject` into paths from different references using the same GBZ, or to `vg annotate -p` a set of GAM reads with their positions along paths from multiple samples. But, be careful when using *very large* numbers of references in a GBZ. There is per-reference startup overhead when loading a GBZ, because each path in each reference sample needs to be traced to build position lookup data.

## Cleanup

To clean up:

<!-- !test check Clean up -->
```
rm demo.gbz demo-promoted.vg demo-reindexed.gbz demo-retagged.gbz demo-multi.gbz
```
