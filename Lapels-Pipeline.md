## Overview

The [Lapels](https://pypi.python.org/pypi/lapels) pipeline is a single-alignment process created for alignments of inbred organisms.  We first align the reads to a custom genome that incorporates known variants for the inbred sample.  Then, Lapels uses a special MOD file to transfer the coordinates of each mapping back to a standard reference genome.  The primary purpose of using this pipeline is to incorporate known variants prior to alignment, enabling the aligner to treat known variants as matching sequence instead of a mismatch error.

## Acquiring Pseudogenomes and MOD Files

For a selection of mouse samples, the easiest way to get a pseudogenome and corresponding MOD file is to simply download it from our [CC Status](http://www.csbio.unc.edu/CCstatus/index.py?run=Pseudo) webpage.  If a pseudogenome is not readily available, it needs to be created.  If a VCF file is available, we recommend using the "vcf2mod" tool that is packaged with [Modtools](https://pypi.python.org/pypi/modtools/1.0.2).  This will create the MOD file for the pseudogenome.  Using another tool packaged in Modtools, "insilico", one can create the FASTA file corresponding to the pseudogenome.  

## Alignment

Once the pseudogenome has been created (both the MOD and FASTA files), the next step is to align the data to each pseudogenome separately.  We have tested our package with [Tophat2](https://ccb.jhu.edu/software/tophat/index.shtml) for RNA-seq and [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) for DNA-seq.

We will assume the MOD file and FASTA files are simply downloaded for CAST/EiJ from the CC Status website and that this is paired-end RNA-seq data.  These two commands will build the index for the pseudogenome and then align the data using standard Tophat2 parameters:

    bowtie2-build ref/CASTEiJ_b38_f.fa ref/CASTEiJ_b38_f
    tophat2 -o matAlignmentDir ref/CASTEiJ_b38_f fastq/reads1.fq fastq/reads2.fq

## Conversion to Reference Coordinates (Lapels)

After aligning to the pseudogenome, the alignment is in a different coordinate system due to insertions and deletions specific to the pseudogenome, so the next step is to convert the alignment back to the standard reference coordinate system for comparison.  For this step, we use a software called Lapels.  With the pseudogenome we used earlier, there is an associated MOD file that can also be downloaded from the CC Status website.  Given the MOD file, the following commands will convert the alignments back to the standard reference coordinates (build 38 in this example):

    pylapels -o lapels/CASTEiJ_align.bam ref/CASTEiJ_b38_f.mod matAlignmentDir/accepted_hits.bam

## Analyzing the Alignments

After the above steps, there should be one file named "lapels/CASTEiJ_align.bam" that contains all the reads from the alignment.  Each mapping has been tagged with original alignment information and re-annotated to match the standard reference coordinate system (build 38 in our example).  For details on how Lapels annotates the reads, please refer to the research paper.
