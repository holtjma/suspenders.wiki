## Choice Type (CT)

Every mapping has the CT tag to describe how Suspenders processed the mappings for a read.  The CT tag is always associated with a specific filter as shown below:

* 'U' - Unique filter; across all alignments, there was only one possible mapping of the read
* 'Q' - Quality filter; there were multiple mappings across the alignments, but one mapping had a higher mapping score than all the others
* 'R' - Random filter; there were multiple mappings across the alignments and previous filters could not select one, so this mapping was chosen at random
* 'K' - Union/Keep-all filter; there were multiple mappings across the alignments and previous filters could not select one, so all mappings (including this one) were saved
* 'P' - Pileup filter; there were multiple mappings across the alignments, but this one had a higher pileup count than all the others

## Parent-of-Origin (PO)

Every mapping has the PO tag to describe where Suspenders found each mapping in the alignment files.  Usually, we only invoke Suspenders with only two alignments (maternal and paternal alignments) as follows:

    pysuspenders merged.bam mother.bam father.bam

Under these conditions, the PO tag values are defined as follows:

* '1' - this mapping only came from the 'mother.bam' file
* '2' - this mapping only came from the 'father.bam' file
* '3' - this mapping came from both the 'mother.bam' and 'father.bam' files

There are some conditions which may require more than two input files.  In these cases, the PO tag stores a binary vector with one bit per input file (least significant bit is the first file).  If the bit is set (i.e. 1) then the mapping was found in the corresponding alignment file.  For example, with three input files we get the following breakdown of values:

    pysuspenders merged.bam 1.bam 2.bam 3.bam

* '1', 001 - only from 1.bam
* '2', 010 - only from 2.bam
* '3', 011 - from both 1.bam and 2.bam
* '4', 100 - only from 3.bam
* '5', 101 - from both 1.bam and 3.bam
* '6', 110 - from both 2.bam and 3.bam
* '7', 111 - from 1.bam, 2.bam, and 3.bam

This pattern can be extended out such that for _N_ files, there will be _(2^N-1)_ possible values in the PO tag.