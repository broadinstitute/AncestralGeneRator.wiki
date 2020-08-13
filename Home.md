## Welcome to the AncestralGeneRator wiki!

This repo contains two programs for studying evolutionary gene flux across a phylogeny:

* **`GeneFluxAnalysis.py`** : Wrapper program to automate gene flux analysis using PAUP and post-process results.
* **`CorStrictor.py`**: Program to determine the size of the number of single-copy-core genes at each inner-node of the phylogeny.

## Citations

If you use `GeneFluxAnalysis.py`, which uses PAUP (https://paup.phylosolutions.com/) for parsimony based ancestral state reconstruction, please cite:

> Swofford, D. L. 2003. PAUP*. Phylogenetic Analysis Using Parsimony (*and Other Methods).
> Version X. Sinauer Associates, Sunderland, Massachusetts.
> _Note: Because there are a number of beta and test versions of the program_
> _you should mention the specific version of PAUP* somewhere in the methods._

If you use the interactive tree of life (https://itol.embl.de/) for visualization, please cite:

> Letunic I and Bork P (2019) Nucleic Acids Res doi: 10.1093/nar/gkz239 Interactive Tree Of Life (iTOL) v4: recent updates and new developments (full article)


## Other Available Options for Ancestral State Reconstruction of Homolog Group Copy-Counts

`GeneFluxAnalysis.py` performs a very simple maximum parsimony based inference of ancestral copy-counts for each homolog-group. It uses the ACCTRAN algorithm as implemented in [PAUP](https://paup.phylosolutions.com/about/) by David Swofford.

There are several alternative software specifically designed for predicting the copy-count of homolog-groups in ancestral (extinct) nodes of a phylogeny using their counts among current (extant) leafs of the phylogeny. These include maximum-likelihood approaches, most notably Count by Miklós Csűös ( [Csűös 2010](https://academic.oup.com/bioinformatics/article/26/15/1910/189891) ; [main website for download](http://www.iro.umontreal.ca/~csuros/gene_content/count.html) ) or CAFE by Matthew Hahn ( [Han et al. 2013](https://academic.oup.com/mbe/article/30/8/1987/1017616) ; [git repo for CAFE](https://github.com/hahnlab/CAFExp)) . These approaches offer significant advantages for improving the accuracy of reconstruction inferences compared to parsimony with ACCTRAN and are also less reliant on initial cost estimates for gene gain/loss events; however, they can also be computationally intensive for large datasets involving many species (>30). 

Several implementations of ancestral reconstruction methods, ranging from simple parsimony to advanced maximum-likelihood or Bayesian approaches, are available across various libraries in the R framework. However, leveraging these requires familiarity with R as well as the specific input formats, which are sometimes library-specific objects.

Finally, inferring ancestral states of homolog groups can also be performed using software designed for performing gene-tree to species-tree reconciliation, such as [AnGST](https://www.nature.com/articles/nature09649) by David and Alm 2010 or [RANGER-DTL](https://academic.oup.com/bioinformatics/article/34/18/3214/4983062) by Bansal and Kellis. For bacterial datasets, these methods have the critical advantage of also allowing for inference of horizontal gene transfer events and are therefore perhaps the most accurate for predicting bacterial evolutionary gene flux; however, despite rapid implementations made available, the generation of the input (maximum likelihood gene trees, with leafs formatted in a precise way to maintain relations to species tree) can be laborious and computationally intensive. 