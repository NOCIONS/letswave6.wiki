Blind source separation (BSS) using an Independent Component Analysis (ICA) can be used to apply a spatial filter to your data. This can be used to efficiently remove artifacts such as eye blinks and eye movements, as well as electromyographic and electrocardiographic activity (see [Jung et al. 2000](http://www.ncbi.nlm.nih.gov/pubmed/10731767)). In addition, ICA can be used to isolate independent sources of activity contributing to event-related potentials (see [Mouraux et al. 2010](http://www.ncbi.nlm.nih.gov/pubmed/19339457)).

+ Compute ICA matrix. Compute an Independent Component Analysis (ICA). 
+ Compute ICA matrix (merged). Compute an Independent Component Analysis (ICA) after merging multiple datasets.
+ Apply ICA filter. An interactive GUI to remove independent components.
+ Assign ICA matrix. Assign an existing ICA matrix of a given dataset to another dataset. 
+ ICA unmix signals. Unmix original (mixed) signals into a set of independent components. 
+ ICA remix signals. Remix independent components into mixed signals. 