

draft notes to be cleaned
-------------------------------
pipeline tasks: we need a benchmark to test the effect of short/long reads (100bp/300bp)
fine analysis with report countage analysis. what are the zone covered/ not covered ? Zone unique 

- report with covered and unvovered regions
- Shall we do mapping on unique region ? Search repeated regions.
- repeated Detection region is not systematic
- modules load pg1-tools/graph-coverage sophie
- chute de couverture 15kB pbl for  SNPs
- pbl snipf --> takes only vcf as input. Besides, new genbank format causes trouble with snepf (Pierre)
- see  beatrice for eukaryote may needs recalibration

BWA flags
---------------
BWA generates its specific flag in bam files:

https://gist.github.com/davfre/8596159

We can use XT tag to obtain uniquely mappings reads and all repeats reads.
