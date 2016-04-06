## Default Filters

Suspenders works through a series of "filters" to determine the best mapping for a particular read.  Each filter performs a series of tests to determine if there is a single best mapping.  If so, it will select that mapping and move to the next set of mappings.  If there is no best mapping, some filters try to eliminate poor mappings from the set for future filters.

Below is an overview of our default pipeline: Unique, Quality, and Random filters.  In the image, each mapping is labeled with <read ID><mapping ID>:<mapping score>, so "1a:100" means it's the first mapping of the first read and it has a mapping score of 100.

![Overview of the Default Filter Pipeline](http://www.csbio.unc.edu/holtjma/img/merging_filters_wo_pileup.png)

### Unique Filter

The unique filter checks if there is only one mapping of the read across all alignments.  Note that prior to our filtering step, all mappings are compared against each other to check for identical mappings in the alignments.  Mappings that are identical in both alignments are collapsed into a single mapping originating from both alignments (i.e. the "PO" tag will be 3).  In general, this filter catches reads which uniquely map in only one alignment and reads that uniquely map to the same location in both alignments.  In our figure above, reads 1, 2, and 3 are all captured by the Unique filter despite having different parental origins.  

Usage - this filter is always active

    pysuspenders ...

### Quality Filter

The quality filter is the primary filter for disambiguating mappings.  In the case of multiple mappings, this filter compares all of the mappings based on their mapping scores.  We use the same scoring scheme as Tophat2 by default.  If only one mapping has the highest score, then that mapping is saved and the rest are discarded.  If multiple mappings have the highest score, then all other mappings are discarded and only the highest scoring mappings are passed on.  In our figure above, read 4 has two mappings with different scores (4a has a score of 100, 4b has a score of 90) and only the highest (4a) is passed on to the final alignment.

Usage - this filter is active by default or it can be explicitly activated:

    pysuspenders ...
    pysuspenders -s ...
    pysuspenders --quality ...

### Random Filter

The random filter is used to randomly select one of the remaining mappings.  In our figure above, read 5 has three mappings that all have equal mapping scores, so one of them is randomly chosen for output.

Usage - this filter is active by default or it can be explicitly activated:

    pysuspenders ...
    pysuspenders -r ...
    pysuspenders --random-filter ...

## Other Filters

### Union and Keep-all Filters

The Keep-all filter replaces the Random filter.  Instead of randomly choosing a mapping, this one will save all mappings in the final alignment.  Note that with this option, it is possible (and likely) to create multiply mapped reads in the final alignment.  If using the union filter ("-u"), then the entire filter set will be Unique->Keep-all.  In other words, the _Quality filter is disabled_.

Usage - active for Unique->Union pipeline or can replace Random filter in other pipelines:

    pysuspenders -u ...
    pysuspenders --union ...
    pysuspenders -k ...
    pysuspenders --keep-all ...

### Pileup Filter

This filter is added to the default pipeline in after the Quality filter but before the Random filter.  First, all reads that were captured by the Unique or Quality filters are used in a temporary alignment file to create a pileup.  In a second pass, all reads that were not filtered are then analyzed based on the pileups surrounding their mappings.  The mapping with the highest pileup is then greedily selected.  If multiple are tied, then they are passed on to the Random filter.

Usage - can be inserted in between the Quality and Random filters:

    pysuspenders -t ...
    pysuspenders --pileup ...
