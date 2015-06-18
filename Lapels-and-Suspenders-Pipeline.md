# Lapels and Suspenders Pipeline

## Overview

The [Lapels](https://pypi.python.org/pypi/lapels) and Suspenders pipeline is a multi-alignment process created for alignments of heterozygous organisms.  Given an F1 organism, we first align the reads to two separate custom genomes corresponding to the maternal and paternal genomes.  Then, Lapels uses a special MOD file to transfer the coordinates of each mapping back to a standard reference genome.  Finally, Suspenders compares all of the mappings on a per read basis and selects the best mapping for each read.  During this process, each read is tagged with information indicating both why it was chosen and which alignment that mapping originated from.

## Acquiring Pseudogenomes and MOD Files

For a selection of mouse samples, the easiest way to get a pseudogenome and corresponding MOD file is to simply download it from our [CC Status](http://www.csbio.unc.edu/CCstatus/index.py?run=Pseudo) webpage.  If a pseudogenome is not readily available, it needs to be created.  If a VCF file is available, we recommend using the "vcf2mod" tool that is packaged with [Modtools](https://pypi.python.org/pypi/modtools/1.0.2).  This will create the MOD file for the pseudogenome.  Using another tool packaged in Modtools, "insilico", one can create the FASTA file corresponding to the pseudogenome.

## Alignment

Once the two pseudogenomes have been created (both the MOD and FASTA files), the next step is to align the data to each pseudogenome separately.  We have tested our package with [Tophat2](https://ccb.jhu.edu/software/tophat/index.shtml) for RNA-seq and [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) for DNA-seq.

## Conversion to Reference Coordinates (Lapels)

Under construction.

## Merging the Alignments (Suspenders)

Under construction.