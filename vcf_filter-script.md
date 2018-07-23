VCF filter
==========

Introduction
----------------

On TARs (Pasteur cluster), you can load sequana as follows:

    module load sequana/X.Y.Z

It provides the **sequana_vcf_filter** standalone that is a simple VCF filter tool for VCF file version 4.1

It can filter the quality and any INFO field based on simple criteria. You can add as many filters as you want. 

Simple filters
-----------------

For instance, to filter the DP field, one can use:

    --filter "DP<50"

The quality itself has its own argument:

    --quality 50

See **sequana_vcf_filter --help** for other possible syntax including AND and OR logic. 

In addition to common comparison with scalar field, one can filter variants on fields that are list. 
For instance the DP4 field is actually a list of 4 items. To apply a filter based on the first item only, one can 
do:

    --filter "DP4[0]<10"

One can also add items and apply a filter:

    --filter "sum(DP4[0], DP4[1])<20"


PV4 filter
--------------

The PV4 INFO is a list of 4 items that are P-values for strand bias, baseQ bias, mapQ bias and tail distance bias.
Only the first, third and fourth one are required to be less than 0.001 and should be provided as follows:
 
    --filter "PV4[0]<0.001"
    --filter "PV4[2]<0.001"
    --filter "PV4[3]<0.001"

Note that index starts at I-1 so the first element is 0, third element is 2 and so one.

INDEL
----------

All entries that contains the word "INDEL" are considered as INDELs. 
All reference and alternate that contains commas are considered INDELs

INDELs can be filtered out using the *--apply-indel-filter** argument.


Other non-simple filters
-------------------------------
There are 4 others optional filters that can be applied: 

* ratio
* depth
* depth_strand
* af1

Those criteria depends on the polymorphic nature of the SNP and needed to be hard-coded. 

**polymorphic** A variant is polymorphic if the alternate is NOT equal to "." character.

If a variant is polymorphic, computation should be performed on the alternate, otherwise on the reference. 


af1
----
The minimum *af1* is 0.95 if we are on a variant site. 
this serves to evaluate positions where mapped isolate has an alternative allele (non ref.)

If we are in a non polymorphic case, we use the af1 complement (1-af1) as a filter. In such case, the non variant site AF1 value must be > 1-af1  (0.05)

depth
-------

This is not the DP field but is based on the DP4 field list.
The DP4 field is made of 4 items: the reference forward, reference reverse, alternate forward, alternate reverse.
We will denote them RF, RR, AF, AR.

If not polymorphic, we use the reference and therefore the criteria is::

    RF + RR < depth

if polymorphic, we use the alternate::

    AF + AR < depth
    
minimum depth strand 
--------------------

Here again, we need to distinguish between reference and alternate and use the DP4 field.
For the non-polymorphic case:

    RF < minimum_depth_strand
    RR < minimum_depth_strand

while for polymorphic case, we need to us the alternate:

    AF < minimum_depth_strand
    AR < minimum_depth_strand

ratio
-----

Again, two cases. 
For non polymorphic case, we test the reference divided by sum of reference and alternate, for the 
forward and the reverse cases:

    RF / (RF + AF) < ratio
    RR / (RR + AR) < ratio
  
similarly for the polymorphic case:
  
    AF / (RF + AF) < ratio
    AR / (RR + AR) < ratio



Usage
-----

The usage for sequana_vcf_filter should look like:

    sequana_vcf_filter --input CNRVC100246_AGTCAA_L001_R1_001.fq.vcf  --output filtered.vcf 
        --level DEBUG --apply-indel-filter --apply-dp4-filter --apply-af1-filter 
        --quality 50 
        --filter "MQ<30" 
        --filter "PV4[0]<0.001" --filter "PV4[2]<0.001" --filter "PV4[3]<0.001" 

