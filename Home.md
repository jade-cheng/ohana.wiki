`ʻOhana` is a suite of software for analyzing population structure and admixture history using unsupervised learning methods.  We construct statistical models to infer individual clustering from which we identify outliers for selection analyses.

This project is directed by [Dr. Rasmus Nielsen](http://www.nielsenlab.org/) at University of California Berkeley.  [Jade Cheng](http://www.jade-cheng.com/) is funded by the Bioinformatics, Computer Science Department at Aarhus University and the Natural History Museum of Denmark at Copenhagen University.

The current release of `ʻOhana` contains five programs: `qpas`, `cpax`, `nemeco`, `selscan`, and `convert`.

* `qpas` and `cpax` perform structure inference using genotype observations or genotype likelihoods.  We recommend using `qpas` as it achieves better likelihood in our benchmark tests.

* `nemeco` infers population variances and covariances assuming components are rooted at one of the populations.

* `selscan` selects covariance outliers as candidates for selection study.

* `convert` facilitates different stages of the analysis by providing file conversions and fast approximations.  It contains five small programs `ped2dgm`, `bgl2lgm`, `cov2nwk`, `nwk2svg`, and `nwk2cov`.