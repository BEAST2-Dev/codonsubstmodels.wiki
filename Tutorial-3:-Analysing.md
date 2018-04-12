## Analysing the results

Run the program called `Tracer` to analyze the output of BEAST. 
When the main window has opened, choose `Import Trace File...` from the `File` menu and select the file that BEAST has created previously.
You can also download a existing [log](https://github.com/BEAST2-Dev/codonsubstmodels/raw/master/examples/m0.log) file if you have a problem to run the analysis.

![Tracer](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/Tracer.png)

Model 0 (M0) assumes one omega for all sites [(Goldman & Yang 1994)](https://academic.oup.com/mbe/article-abstract/11/5/725/1008711).
The ratio of nonsynonymous substitution rate (_d<sub>N</sub>_) and synonymous substitution rate (_d<sub>S</sub>_) is a measure of selective pressure (ω = _d<sub>N</sub>_/_d<sub>S</sub>_). 
For example, if nonsynonymous mutations are deleterious, purifying selection will reduce their fixation rate and _d<sub>N</sub>_/_d<sub>S</sub>_ will be less than 1, whereas if nonsynonymous mutations are advantageous they will be fixed at a higher rate than synonymous mutations, and _d<sub>N</sub>_/_d<sub>S</sub>_ will be greater than 1. A _d<sub>N</sub>_/_d<sub>S</sub>_ ratio equal to one is consistent with neutral evolution. [(Bielawski & Yang 2005)](http://link.springer.com/content/pdf/10.1007/0-387-27733-1.pdf#page=111)

Load trees log to DensiTree:
 
![Trees](https://github.com/BEAST2-Dev/codonsubstmodels/blob/master/figures/Trees.png)

## More

More details are available from [BEAST2-Dev/codonsubstmodels](https://github.com/BEAST2-Dev/codonsubstmodels).

***


[BEAST](https://github.com/BEAST2-Dev/codonsubstmodels/wiki/Tutorial-2:-BEAST) <- Previous & Next -> [Questions](https://github.com/BEAST2-Dev/codonsubstmodels/wiki/Tutorial-4:-Questions)