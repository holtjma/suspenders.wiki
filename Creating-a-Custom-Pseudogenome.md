## Overview

The end result of the Lapels and Suspenders pipeline is a merged alignment file in the reference coordinate system (such as build 38 for a mouse genome).  However, the original alignments are done to what we call "pseudogenomes", custom genomes that incorporate known variants with respect to the reference.  To build the pseudogenome, all that's needed is a "MOD" file.  The MOD file is basically a list of instructions (base changes, insertions, and deletions) to go from the reference genome to the pseudogenome.  Given the MOD files, one can construct the corresponding pseudogenomes and then perform the Lapels and Suspenders pipeline.  In general, these steps all require access to the [Modtools](https://pypi.python.org/pypi/modtools) package.

## Generating a MOD File

### From a VCF file

The easiest way to create a MOD file is to use a VCF file containing the variants.  Then, using two commands from the Modtools package, we can simply convert from VCF to the MOD file:

    get_refmeta -o build38.meta build38 build38.fa  
    vcf2mod -o CASTEiJ.mod build38 build38.meta CASTEiJ mySNPs.vcf myIndels.vcf

These functions will build a meta file from "build38.fa".  Then it will create a MOD file by going through the *.vcf files looking for variants labeled under "CASTEiJ" and add all of them to the MOD file.

### From scratch

It is possible to create a MOD file from scratch.  For details, please refer to the research paper or contact James Holt, holtjma@cs.unc.edu.

## Create the Pseudogenome

Given a MOD file, it's very easy to create the corresponding FASTA file using "insilico" from Modtools:

    insilico -o CASTEiJ.fa CASTEiJ.mod build38.fa

Now the MOD and FASTA files are both ready for the [Lapels and Suspenders Pipeline](https://github.com/holtjma/suspenders/wiki/Lapels-and-Suspenders-Pipeline).