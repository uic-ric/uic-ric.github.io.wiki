Diversity analyses come in two main modes.

* [Alpha Diversity](#alpha-diversity---diversity-within-a-sample)- Measure of diversity within a sample, For example, are there many features that are evenly distributed or are there only one or two main features?
* [Beta diversity](#beta-diversity---dissimilarity-between-samples) - Measure of dissimilarity between samples.  How similar or dissimilar are two give samples based on the features present and their relative abundances.

# Alpha diversity - Diversity within a sample.

Alpha diversity analyses will compute a diversity index for each sample.  Then the compute diversity indices are compared with any experimental factors/covariates to determine if there is a significant effect/difference in the diversity (feature complexity of the sample) associated with the experimental design.

## Overview of results

Typically the following files are provided for an alpha diversity analysis performed by RIC.

* **HTML report** - Contains the results of the analyses including the following key items.
  * Description methods performed, e.g. diversity index computed and statistical tests.
  * Results from any statistical tests.  Typically perform the following.
    * Modelling of the computed diversity indices as a function of all factors using a generalized linear model (GLM)
    * Group and pairwise non-parametric tests using Kruskal-Wallis and Mann-Whitney/Wilcox tests.
  * Dot/box plots of the diversity indices plotted as a function of the experimental factors/covariates 
  * List of other files in the results
* **PDF plot file** - Contains a copy of all plots in the report.
* **_values.txt** - Tab separated values (tsv) files with the computed diversity indices for each of the samples.

## Diversity indices

A number of different diversity indices can used to compute a quantitative diversity measure.  Granted each of the methods will express or weight different aspects of the diversity of a sample.  While, some indices, e.g. Shannon index, are very good at computing a usable diversity index in most situations other methods may be more applicable based upon the specific goal(s) or hypothesis(es) for your project.



# Beta diversity - Dissimilarity between samples.

## Overview of results

Typically the following files are provided for an alpha diversity analysis performed by RIC.

* **HTML report** - Contains the results of the analyses including the following key items.
  * Description methods performed, e.g. diversity metric computed and statistical tests.
  * Results from any statistical tests.  Typically perform the following.
    * ADONIS/PERMANOVA - Models the computed dissimilarity indices as a function of the experimental factors/covariates.
    * ANOSIM - Non-parametric test of dissimilarity comparing two or more defined groups.  This test is used for both pairwise comparisons as well as general group tests.
  * Ordination plots using either _Non-metric Multidimensional Scaling_ (NMDS) or _Principal Coordinate Analysis_ (PCoA) to help simplify the high-dimensional data from the compute dissimilarity matrix.  See [Visualizations](#visualizations) for more information about these techniques.
  * List of other files in the results
* **PDF plot file** - Contains a copy of all plots in the report.
* **_values.txt** Tab separated values (tsv) files with the computed dissimilarity indices for the samples.  This file contains a symmetrical matrix, a.k.a. distance matrix, of the values with sample IDs on the columns and rows and at each intersecting cell is the computed dissimilarity index between the two samples.
* **_plotdata.txt** Tab separated values (tsv) files with plot coordinates for the ordination plots.

## Visualizations

_Non-metric Multidimensional Scaling_ (NMDS) and _Principle Coordinate Analysis_ (PCoA) are the two main methods use to reduce a high-dimensional dissimilarity/distance matrix into something that can be plotted in few (2 - 3) dimensions.  These two techniques have different ways of generating the ordination plots from the dissimilarity matrix and while the results maybe be mostly similar, there can be slight differences.

### Non-metric Multidimensional Scaling (NMDS)

The goal of the NMDS algorithm is to project points in a multi-dimensional space in a fixed set of dimensions, e.g. 2 or 3 dimensions.  This can be thought of as a "flattening" of the multidimensional space.  Is some ways, this akin to the projection of places/features on the round Earth onto a two-dimensional map.  Due to this process, the resulting "projection" may be skewed and apparent distances on the "projection" do not always directly correspond to the actual distances between points/features.  Thus, if two points are a certain distance away on the plot and two other points are twice the distance on the plot one CANNOT assume that the second set of samples were twice as far in the original dissimilarity matrix. 

The amount of "skew" in the distances is typically assess using a stressplot.  This plots the _Ordination distance_ (distance between two given points on the plot) as a function of the _Observed dissimilarity_ (distance between the two entities in the original dissimilarity matrix) for all possible pairs of points.   While it is very unlikely there to be a direct, linear relationship between the _Ordination distance_ and the _Observed dissimilarity_, the fit in the stress plot, as measured by R<sup>2</sup>, can be used to assess how well the NMDS plot is depicting the computed dissimilarity matrix.  Values of 0.9 or higher can be considered very good.

The end result is that while there may be some skew in distances presented in the plot, one is guaranteed a set number of dimensions, e.g. 2 or 3, for the final visualization.

[[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/beta_div_nmds.png|height=325px]] [[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/beta_div_stressplot.png|height=325px]]

### Principal Coordinate Analysis (PCoA)

This algorithm is related to the Principal Component Analysis (PCA) method used to generate ordination plots from data with multiple features, e.g. gene expression data.  The main difference is that PCoA will utilize a dissimilarity/distance matrix computed between each of the entities (samples) rather than the original feature table for the samples.  Similar to PCA, it computes a set of eigenvectors to set a series of orthogonal axes such that the first axis (PC1) of the ordination space describes the greatest amount of dissimilarity, the second axis (PC2) describes the second greatest amount of dissimilarity.  

The use of eigenvectors results in an ordination space in which the original distance between points is preserved in the space, however there is no limit on the number or dimensions in the ordination space.  Thus, only a portion of the dissimilarity can be depicted if only using the first 2 or 3 ordination axes, e.g. PC1, PC2 and PC3.  A scree plot can be used to assess the amount of dissimilarity that is depicted in the first couple of dimensions and how much dissimilarity is "hidden" in the higher ordination axes, e.g. PC4, PC5, PC6, etc.  The scree plot displays the relative eigenvalues (fraction of dissimilarity depicted) for each axis.  If the first few axes, e.g. PC1 and PC2, account for the majority of the relative eigenvalues then a PCoA plot of the first few axes would be a good representation of the computed dissimilarities.

The end results is that while some fraction of the computed dissimilarities may not be able to be depicted in a only a few dimensions, PCoA preserves the original dissimilarity in the new ordination space and will "prioritize" the dimensions of the dissimilarity space.

[[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/beta_div_pcoa.png|height=325px]] [[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/beta_div_scree.png|height=325px]]

