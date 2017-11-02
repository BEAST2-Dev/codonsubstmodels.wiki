# Codon Substitution Models Tutorial

Walter Xie 
2 November, 2017

## Introduction

This tutorial introduces the BEAST 2 [CodonModels](https://github.com/BEAST2-Dev/codonmodels) package for codon substitution models through a simple tutorial. 
The tutorial involves understanding of models describing evolution at the codon level allowing 
the estimation of measures of the selective forces acting on proteins 
([Kosiol et. al. 2000](https://academic.oup.com/mbe/article-abstract/24/7/1464/986344)). 

You will need the following software at your disposal:

* BEAST, BEAUti, TreeAnnotator and other utility programs. 
This tutorial is written for BEAST v2.4.x, which is available for download from [beast2.org](http://www.beast2.org/).

* Tracer - this program is used to explore the output of BEAST (and other Bayesian MCMC programs). 
It graphically and quantitively summarizes the distributions of continuous parameters and provides diagnostic information. At the time of writing, the current version is [v1.6](http://tree.bio.ed.ac.uk/software/).

* FigTree - this is an application for displaying and printing molecular phylogenies, in particular those obtained using BEAST. At the time of writing, the current version is [v1.4.3](http://tree.bio.ed.ac.uk/software/).

You also need a basic knowledge of using BEAST and BEAUti. The tutorials are available from [beast2.org/tutorials](http://www.beast2.org/tutorials/) or [Taming the BEAST](http://taming-the-beast.github.io/tutorials) website.

## Installation

The `CodonModels` package can be installed from BEAUti's package manager (`File => Manage Packages`), using the `Install/Upgrade` button. Please remember to restart the BEAUti after you install the CodonModels package.

![Package Manager](https://github.com/BEAST2-Dev/codonmodels/blob/master/figures/PackageManager.png)

## BEAUti

The `CodonModels` template has to be used (`File => Template => CodonModels`) before you are going to setup an analysis from the BEAUti. Make sure the title of BEAUti on the top is changed to "CodonModels".

![Load Template](https://github.com/BEAST2-Dev/codonmodels/blob/master/figures/LoadTemplate.png)

Load the example NEXUS file [codon.nex](https://github.com/BEAST2-Dev/codonmodels/raw/master/examples/codon.nex) from `File => Codon Alignment` or simply drag the file into the middle of `Partitions` panel. As you can see from the panel, this example dataset has 6 taxa, and 333 triplets. The data type is `codon`.

![Partitions](https://github.com/BEAST2-Dev/codonmodels/blob/master/figures/Partitions.png)


