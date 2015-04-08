Blind source separation (BSS) using an Independent Component Analysis (ICA) can be used to apply a spatial filter to your data. This can be used to efficiently remove artifacts such as eye blinks and eye movements, as well as electromyographic and electrocardiographic activity (see [Jung et al. 2000](http://www.ncbi.nlm.nih.gov/pubmed/10731767)). In addition, ICA can be used to isolate independent sources of activity contributing to event-related potentials (see [Mouraux et al. 2010](http://www.ncbi.nlm.nih.gov/pubmed/19339457)).

+ Compute ICA matrix. 
+ Compute ICA matrix (merged). 
+ Apply ICA filter. 
+ Assign ICA matrix. 
+ ICA unmix signals. 
+ ICA remix signals. 

***

### Compute ICA matrix

Compute an Independent Component Analysis (ICA). The ICA decomposition can be performed using the [runica](http://sccn.ucsd.edu/eeglab/allfunctions/runica.html) algorithm (as implemented in EEGLAB), or using the [JADER](http://perso.telecom-paristech.fr/~cardoso/guidesepsou.html) algorithm. The mixing and unmixing matrices are stored in the dataset header.

![compute_ICA](compute_ICA.png)

* **ICA algorithm.** Choose between the RUNICA algorithm or the JADER algorithm. 
The following **methods** can be used to constrain ICA:
* **SQUARE (unconstrained ICA).** ICA will be performed using a square matrix. The number of ICs will equal the number of channels. This is recommended when ICA is used to remove eyeblink artifacts. Note that, in some cases where the number of independent sources is far lower than the number of channels, this can lead to overfitting and the creation of spurious ICs. In these cases, it is recommended to reduce the number of ICs (see also [Beckmann & Smith 2004](http://www.ncbi.nlm.nih.gov/pubmed/14964560)).
* **USER-DEFINED constrained ICA.** ICA will be performed using a rectangular matrix. The number of ICs is defined by the user.
* **PROBABILISTIC-ICA.** Several methods are implemented to automatically estimate the number of independent sources in the data, and to perform ICA using this estimate. This two-step method is referred to as Probabilistic ICA (PICA). Available methods are Laplacian Estimate (LAP), Bayesian Information Criterion (BIC), Rajan & Rayner (RRN), AIC and MDL ([Beckmann & Smith 2004](http://www.ncbi.nlm.nih.gov/pubmed/14964560)). Note that in our experience, good results have been obtained using the RRN approach.
* **Percentage of PICA estimate.** If you are using PROBABILISTIC ICA, it is possible to increase or decrease the number of estimated ICs, expressed as a percentage of the estimate provided by the algorithm. This is useful to check that the obtained results are not critically dependent on the number of estimated ICs.

