Here are some useful definition for the enrichment analysis used within Sequana

# Gene set

A _gene set_ refers to a predefined group or collection of genes that share a common biological characteristic, function, or regulatory mechanism. These sets are typically used to analyze and interpret large-scale genomic data, such as those generated from RNA sequencing. It can also be an annotated set from prior knowledge. A well-known gene set is the Gene Ontology (GO) gene set, which categorises genes into three main domains: biological processes, molecular functions, and cellular components. Researchers can use these GO gene sets to analyse the functional roles of genes in their experiments.

When assigning a gene to a gene set, we can consider two categories: _crisp_ and _fuzzzy_. A crisp set has clear, binary membership values (0 or 1) and represents sets with well-defined boundaries. A fuzzy set allows for degrees of membership between 0 and 1, accommodating uncertainty and representing sets with vague or gradual boundaries. 

# What is enrichment analysis

Enrichment analysis assesses whether a specific input set of genes is statistically associated with predefined gene sets representing biological functions or pathways, revealing their functional relevance. In other terms, enrichment analysis checks whether the input set of genes overlaps with any of the input gene sets. The input set of genes is referred to as the query hereafter.

# scores

There are quite a few metrics used in enrichments. 

The **p-value** uses standard statistical method such as Fisher's exact test or hypergeometric test. This is usually based on a binomial proportion test that assumes a binomial distribution and independence for probability of any gene belonging to any set.
The test assess the likelihood of observing the overlap between the input set and the predefined set by random chance.

The **q-value** is the adjusted p-value using e.g. BH method for correction for multiple hypotheses testing. 

The **odds ratio** is the statistic used by the fisher test.

If we consider this contingency matrix

|                 | In query               | Not in query              |   row total           |
|-----------------|------------------------|---------------------------|-----------------------|
| In Gene Set     | A                      | B                         |    n                  |
| Not in Gene Set | C                      | D                         |   c+d                 |
| column total    |      N                      |                        |  a+b+c+d=background   |

we can derive some useful extra variables:

- n = a + b, that is the length of a gene set to be tested for enrichment (e.g, a COG set, a pathway).
- N = a + c, that is the length of the genes to be tested for enrichment (e.g. differentially expressed genes).

- x = a, number of overlapping genes between the gene set (e.g. from a GO term, a pathway) and the query (gene to test for enrichment).
- b (n-x) are the genes in the annotated set - overlapping genes,
- c (N-x) are the genes in the input set - overlapping genes,
- d (bg-n-N+x) are the 20,000 genes (or total genes in the background) - genes in the annotated set - genes     in the input set + overlapping genes

background (total number of genes) is : a+b+c+d.

The odds ratio is computed as 

    oddsRatio = (A * D ) / (B * C) = ( A / B ) / ( C / D)

Other formula may add a 0.5 correction to A, B, C, and D for  contiguity correction. 

    oddsRatio = ((A + 0.5) * (D + 0.5)) / (
            (B + 0.5) * (C + 0.5)
        )  

where the 0.5 is used as a Haldane-Anscombe correction.

Another method (gseapy v1.1.4):

    oddsRatio = (a* x * d) / max( 1*b*c,1)

this prevent the oddsRatio to be infinite if B or C is null (e.g. x==N). 


Finally, there is also a common metric called **combined score** that is  the combination of the p-value and odds ratio calculated  as follows:

    c = -log(p) * oddsRatio

this requires that oddsRatio is defined. this may not be the case when e.g. b or c is null. hence the max() function in gseapy. this may lead to  different pvalue .


The combined score provides a compromise between both methods and in several benchmarks we show that it reports the best rankings when compared with the other scoring schemes.


# background

background should be all genes available in the annotated database.

# Fold enrichment

This is simply a ratio  of number of genes with the term within a set, and the number of genes with the term in the background.

    fold enrichment = (x/n) / (N/M)

Numerical example with 3 genes in your set and no others in the background would give a high fold enrichment (x100): 

    (3 / 100) / (3 /10000)

Note that you may also have a small contiguity correction that would explain slight differences.



