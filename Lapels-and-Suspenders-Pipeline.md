# Lapels and Suspenders Pipeline

## Overview

![Pipeline Overview](http://www.csbio.unc.edu/holtjma/img/F2.medium.gif)

The [Lapels](https://pypi.python.org/pypi/lapels) and Suspenders pipeline is a multi-alignment process created for alignments of heterozygous organisms.  For explanatory purposes, we will assume an F1 organism.  We first align the reads to two separate custom genomes corresponding to the maternal and paternal genomes.  Then, Lapels uses a special MOD file to transfer the coordinates of each mapping back to a standard reference genome.  Finally, Suspenders compares all of the mappings on a per read basis and selects the best mapping for each read.  During this process, each read is tagged with information indicating both why it was chosen and which alignment that mapping originated from.

## Acquiring Pseudogenomes and MOD Files

For a selection of mouse samples, the easiest way to get a pseudogenome and corresponding MOD file is to simply download it from our [CC Status](http://www.csbio.unc.edu/CCstatus/index.py?run=Pseudo) webpage.  If a pseudogenome is not readily available, it needs to be created.  If a VCF file is available, we recommend using the "vcf2mod" tool that is packaged with [Modtools](https://pypi.python.org/pypi/modtools/1.0.2).  This will create the MOD file for the pseudogenome.  Using another tool packaged in Modtools, "insilico", one can create the FASTA file corresponding to the pseudogenome.  

## Alignment

Once the two pseudogenomes have been created (both the MOD and FASTA files), the next step is to align the data to each pseudogenome separately.  We have tested our package with [Tophat2](https://ccb.jhu.edu/software/tophat/index.shtml) for RNA-seq and [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) for DNA-seq.

We will assume the MOD file and FASTA files are simply downloaded for CAST/EiJ and PWK/PhJ from the CC Status website and that this is paired-end RNA-seq data.  These four commands will build the index for the two pseudogenomes and then align the data using standard Tophat2 parameters:

bowtie2-build ref/CASTEiJ_b38_f.fa ref/CASTEiJ_b38_f  
bowtie2-build ref/PWKPhJ_b38_f.fa ref/PWKPhJ_b38_f  
tophat2 -o matAlignmentDir ref/CASTEiJ_b38_f fastq/reads1.fq fastq/reads2.fq  
tophat2 -o patAlignmentDir ref/PWKPhJ_b38_f fastq/reads1.fq fastq/reads2.fq  

## Conversion to Reference Coordinates (Lapels)

After aligning to the two pseudogenomes, each alignment is in a different coordinates system due to insertions and deletions specific to each pseudogenome, so the next step is to convert both alignments back to the standard reference coordinate system for comparison.  For this step, we use a software called Lapels.  With each of the pseudogenomes we used earlier, there is an associated MOD file that can also be downloaded from the CC Status website.  Given these two files, the following commands will convert the alignments back to the standard reference coordinates (build 38 in this example):

pylapels -n -o lapels/CASTEiJ_align.bam ref/CASTEiJ_b38_f.mod matAlignmentDir/accepted_hits.bam  
pylapels -n -o lapels/PWKPhJ_align.bam ref/PWKPhJ_b38_f.mod patAlignmentDir/accepted_hits.bam  

Note: we included the '-n' parameter here to automatically sort the reads by read name for the next step.  If this option is not used, then another program (such as "samtools sort") must be used to sort the alignments by read name prior to running Suspenders.

## Merging the Alignments (Suspenders)

The final processing step is to use Suspenders to compare and merge the separate alignments.  This command will combine the two alignments:

pysuspenders suspenders/merged_align.bam lapels/CASTEiJ_align.bam lapels/PWKPhJ_align.bam

After suspenders is finished, the reads are still sorted by read name, so use samtools to sort them by reference coordinates for analysis:

samtools sort suspenders/merged_align.bam suspenders/merged_sorted_align

## Analyzing the Alignments

After the above steps, there should be one file named "suspenders/merged_sorted_align.bam" that contains all the reads from the pipeline.  Inside this file, each read will be tagged with two labels: 'CT' and 'PO'.  Here is a brief explanation of their meaning:

'CT' - Choice Type
* U - Unique; there was only one mapping for this read
* Q - Quality; this mapping was chosen because it had a higher mapping score than other mappings
* R - Random; there were multiple mappings and all had equal mapping scores, this one was selected at random

'PO' - Parent of Origin
* 1 - This mapping was found ONLY in the CAST/EiJ alignment
* 2 - This mapping was found ONLY in the PWK/PhJ alignment
* 3 - This mapping was found in both the CAST/EiJ and PWK/PhJ alignments

For details on how Suspenders annotates the reads, please refer to the research paper.

### References

Huang, S., Holt, J., Kao, C. Y., McMillan, L., & Wang, W. (2014). A novel multi-alignment pipeline for high-throughput sequencing data. _Database_, 2014, bau057.