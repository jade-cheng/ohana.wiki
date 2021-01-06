We model the joint distribution of allele frequencies across all ancestral components as a multivariate Gaussian distribution.  The likelihood denotes the probability of observing the given allele frequencies.  The variances and covariances of the multivariate Gaussian are determined by a product term of two factors.  The first factor is site-specific, and the second factor records the ancestral components' variances and covariances relation.

    P(f_j | C, u_j) ~ N(u_j * (1 - u_j) * C)

We denote `C` as the covariance matrix to be inferred.  We denote the allele frequency at site `j` as `f_j` and average major allele frequency at site `j` as `u_j`.  

    -0.5 * sum_j {
      (K - 1) * ln(2 * pi * c_j) +
      ln(det(C')) +
      (1/c_j) * (f_j')^T * (1/C') * f_j'
    }
    c_j = u_j * (1 - u_j)
    f_j' = f_j - f_j0

We root the covariance matrix to avoid multiple likelihood optima and obtain `C'`.  We formulate the log likelihood analytically as above.

    $ nemeco --help
    USAGE
    nemeco [options] <g-matrix> <f-matrix>

    ARGUMENTS
    g-matrix                      the path to a genotype matrix
    f-matrix                      the path to the frequency matrix

    OPTIONS
    --ain,-ai                     indicates the next argument is the path to the
                                  admixture graph input file; this option cannot
                                  be specified with the --cin or --tin options
    --cin,-ci                     indicates the next argument is the path to the
                                  initial covariance matrix; this option cannot
                                  be specified with the --ain or --tin options
    --cout,-co                    indicates the next argument is the path to the
                                  [k-1 x k-1] output covariance matrix
    --epsilon,-e                  indicates the next argument is the epsilon
                                  value; i.e. the minimum difference between
                                  likelihood; this value must be greater than or
                                  equal to zero
    --f-epsilon,-fe               indicates the next argument is the epsilon used
                                  to clamp values of the allele frequency matrix
                                  between (0 + fe) and (1 - fe); if unspecified,
                                  this value defaults to 1.0e-6; the value must
                                  be greater than 0.0 and less than 0.1
    --help,-h                     shows this help message
    --max-iterations,-mi          indicates the next argument is the maximum
                                  number of iterations to execute the algorithm;
                                  this value must be greater than zero
    --max-time,-mt                indicates the next argument is the maximum time
                                  in seconds to execute the algorithm; this value
                                  must be greater than or equal to zero
    --tin, -ti                    indicates the next argument is the path to the
                                  file that defines the input tree structure; the
                                  file is in Newick format; this option cannot
                                  be specified with the --ain or --cin options
    --tout, -to                   indicates the next argument is the path to the
                                  output file containing the tree structure; the
                                  file is in Newick format; this option cannot be
                                  specified without the --tin option

    DESCRIPTION
    Models the joint distribution of the allele frequencies as a variant of a
    multivariate Gaussian and infers its covariance matrix using the Nelder-Mead
    optimization method.

    [Notation]

    K := Number of Populations
       This value must be greater than or equal to two.

    I := Number of Individuals
       This value must be greater than or equal to two.

    J := Number of Markers
       This value must be greater than or equal to two.

    G := [I x J] Discrete or Likelihood Genotype Matrix
       dgm consists of integer values ranging from 0 to 3, inclusive.
         0 := major-major allele
         1 := major-minor allele
         2 := minor-minor allele
         3 := missing allele information
       lgm with three floating-point value matrices in the following order.
         n x m matrix, values 0.0 to 1.0 for minor-minor
         n x m matrix, values 0.0 to 1.0 for major-minor
         n x m matrix, values 0.0 to 1.0 for major-major

    F := [K x J] Frequency Matrix
       This matrix consists of floating-point values ranging from 0 to 1.

    C := [K-1 x K-1] Rooted Covariance Matrix
       This matrix consists of floating-point values.  It is a symmetric and
       positive semidefinite matrix.

    EXAMPLES
    $ nemeco -mi 3 -e 0 -co ./cout.matrix g.matrix f.matrix
    iter    duration    delta-log       log-likelihood
    1       0.005124    0.000000e+00    -6.190334e+04
    2       0.000044    0.000000e+00    -6.190334e+04
    3       0.000042    0.000000e+00    -6.190334e+04

    log likelihood = -61903.3
    Writing C matrix to ./cout.matrix

    BUGS
    Report any bugs to Jade Cheng <info@jade-cheng.com>.

    Copyright (c) 2015-2020 Jade Cheng
