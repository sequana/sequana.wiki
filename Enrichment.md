Here are some useful definition for the enrichment analysis used within Sequana

# Gene set

A _gene set_ refers to a predefined group or collection of genes that share a common biological characteristic, function, or regulatory mechanism. These sets are typically used to analyze and interpret large-scale genomic data, such as those generated from RNA sequencing. It can also be an annotated set from prior knowledge. A well-known gene set is the Gene Ontology (GO) gene set, which categorizes genes into three main domains: biological processes, molecular functions, and cellular components. Researchers can use these GO gene sets to analyze the functional roles of genes in their experiments.

When assigning a gene to a gene set, we can consider two categories: _crisp_ and _fuzzzy_. A crisp set has clear, binary membership values (0 or 1) and represents sets with well-defined boundaries. A fuzzy set allows for degrees of membership between 0 and 1, accommodating uncertainty and representing sets with vague or gradual boundaries. 

# What is enrichment analysis

Enrichment analysis assesses whether a specific input set of genes is statistically associated with predefined gene sets representing biological functions or pathways, revealing their functional relevance. In other terms, enrichment analysis checks whether the input set of genes overlaps with any of the input gene sets.

# scores

There are quite a few metrics used in enrichments. 

The **p-value** uses standard statistical method such as Fisher's exact test or hypergeometric test. This is usually based on a binomial proportion test that assumes a binomial distribution and independence for probability of any gene belonging to any set.
The test assess the likelihood of observing the overlap between the input set and the predefined set by random chance.

The **q-value** is the adjusted p-value using e.g. BH method for correction for multiple hypotheses testing. 

The **odds ratio** is copumted using the formula:

    oddsRatio = (A * D ) / (B * C)

or equivalently:

    oddsRatio = (A /  B ) / (C / D)


where A, B, C, D can be placed in a contingency table as follows:

|                  | In Predefined Gene Set | Not in Predefined Gene Set |
|------------------|------------------------|---------------------------|
| In Input Set     | A                      | B                         | 
| Not in Input Set | C                      | D                         |

This formula first computes the odds of finding genes in the input set that are also in the predefined gene set (A) to the input set that are not in the predefined gene set (B). It then computes a second odds that is the number of genes outside the input set that are in the predefined gene set (C) compared to the genes outside the input set that are not in the predefined gene set (D). The odd ratio is the ratio of these two odds.


Finally, there is also a common metric called **combined score** that is  the combination of the p-value and odds ratio calculated  as follows:

    c = -log(p) * oddsRatio


The combined score provides a compromise between both methods and in several benchmarks we show that it reports the best rankings when compared with the other scoring schemes.


# background

background should be all genes available in the annotated database.
