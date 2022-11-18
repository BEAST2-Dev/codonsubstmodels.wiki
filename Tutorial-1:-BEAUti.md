# Codon Substitution Models Tutorial

Walter Xie (18 November, 2022)

## Introduction

This tutorial introduces the BEAST 2 [CodonSubstModels](https://github.com/BEAST2-Dev/codonsubstmodels) package for codon substitution models through a simple tutorial. 
The tutorial involves understanding of models describing evolution at the codon level allowing 
the estimation of measures of the selective forces acting on proteins 
([Kosiol et. al. 2000](https://academic.oup.com/mbe/article-abstract/24/7/1464/986344)). 

You will need the following software at your disposal:

* BEAST, BEAUti, TreeAnnotator and other utility programs. 
This tutorial is written for BEAST v2.7.x, which is available for download from [beast2.org](http://www.beast2.org/).

* Tracer - this program is used to explore the output of BEAST (and other Bayesian MCMC programs). 
It graphically and quantitively summarizes the distributions of continuous parameters and provides diagnostic information. At the time of writing, the current version is [v1.7](http://tree.bio.ed.ac.uk/software/).

* FigTree - this is an application for displaying and printing molecular phylogenies, in particular those obtained using BEAST. At the time of writing, the current version is [v1.4.3](http://tree.bio.ed.ac.uk/software/).

You also need a basic knowledge of using BEAST and BEAUti. The tutorials are available from [beast2.org/tutorials](http://www.beast2.org/tutorials/) or [Taming the BEAST](http://taming-the-beast.github.io/tutorials) website.

## Installation

The `CodonSubstModels` package can be installed from BEAUti's package manager (`File => Manage Packages`), using the `Install/Upgrade` button. Please remember to restart the BEAUti after you install the CodonSubstModels package.

![Package Manager](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/PackageManager.png)

## BEAUti

The `CodonSubstModels` template has to be used (`File => Template => CodonSubstModels`) before you are going to setup an analysis from the BEAUti. Make sure the title of BEAUti on the top is changed to "CodonSubstModels".

![Load Template](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/LoadTemplate.png)

### Loading the NEXUS file
Load the example NEXUS file [codon.nex](https://github.com/BEAST2-Dev/codonsubstmodels/raw/master/examples/codon.nex) (click to download) from `File => Codon Alignment`. 

![Partitions](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/LoadAlignment.png)

After you choose the file, there will be a pop-up menu to ask the genetic code. This dataset contains nucleotide sequences of 2 humans, 2 chimpanzees and 2 gorillas, so we need to choose `Vertebrate Mitochondrial`.

<p align="center"><img src="https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/GeneticCode.png" width="600" alt="Genetic Code"></p>

All codes are defined by the standard genetic code tables from [GenBank](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi).
Please make sure you are selecting the correct genetic code, otherwise some sequences may incorrectly translate into stop codons (*). 
As a consequence, it causes the exception in BEAST. 

If the data is valid, you will see the partition appeared in the panel. This example dataset has 6 taxa and 333 triplets. The data type is `codon`. 

![Partitions](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/Partitions.png)

### Setting the codon substitution model
Now choose the `Site Model` panel to specify codon substitution model for your analysis.
At the moment, only M0 is available, which is also known as GY94, first published by 
[Goldman & Yang 1994](https://academic.oup.com/mbe/article-abstract/11/5/725/1008711), 
and late designated to be one of the M-series (M0-M13) proposed by 
[Yang et al. 2000](http://www.genetics.org/content/155/1/431.short).
We keep both `omega` and `kappa` the same as the default setting.

The type of equilibrium codon frequencies _π<sub>j</sub>_ consists of 
"equal", "F1X4", "F3X4", and "F60/F61" 
([Yang 2006](https://www.amazon.com/Computational-Molecular-Evolution-Oxford-Ecology/dp/0198567022/ref=ed_oe_p/102-1394520-6676140)). 
We choose `F60/F61` which is also the default value for the codon frequencies model.

![Codon Site Model](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/SiteModel.png)

### Setting the clock model
The rest of models are using the same models in the standard BEAST analysis including the clock model. In this analysis we are going to leave the selection at the default value of a `strict molecular clock`.

### Priors
Then, we simply change the tree prior to `Coalescent Constant Population`, and keep the other priors as the default.  

![Priors](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/Priors.png)

### Setting the MCMC options
In this exercise, setting 500,000 for `Chain Length` and 1,000 for `Log Every` will be good enough to provide reasonable ESS. You can also rename the log to `m0.log` and tree log to `m0.trees`.

![MCMC](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/MCMC.png)

Save the xml in the end.


***

Next -> [BEAST](https://github.com/BEAST2-Dev/codonsubstmodels/wiki/Tutorial-2:-BEAST)