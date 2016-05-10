A typical workflow of genetic data analysis using `Ohana` starts with structure inference with `qpas` using either genotype observations or genotype likelihoods.  For genotype observations, we first prepare the data with Plink including the `--recode12 --geno 0.0 --tab` flags.  We then convert the .ped file to a .dgm file, which is used by `qpas`.

    $ head -n 3 sample.ped | cut -f1-12
    BDV01    BDV01   0   0   0   -9   2 2   2 2   1 2   2 2   2 2   2 2
    BDV02    BDV02   0   0   0   -9   2 2   2 2   2 2   1 2   2 2   2 2
    BDV03    BDV03   0   0   0   -9   2 2   2 2   1 2   2 2   2 2   2 2

    $ convert ped2dgm ./sample.ped ./g.dgm
    $ qpas ./g.dgm -k 4 -qo q.matrix -fo f.matrix -mi 5
    seed: 2978325876

    iter   duration   log-likelihood   delta-lle
    0      0.188569   -5.871533e+06
    1      0.440765   -2.328232e+06    3.543301e+06
    2      0.474969   -2.286454e+06    4.177773e+04
    3      0.444536   -2.241289e+06    4.516513e+04
    4      0.437131   -2.210211e+06    3.107805e+04
    5      0.431438   -2.186895e+06    2.331641e+04

    Writing Q matrix to q.matrix
    Writing F matrix to f.matrix

    $ head -n 4 q.matrix
    123 4
    4.770576e-02   6.754005e-01   6.820711e-02   2.086867e-01
    4.644102e-02   8.087694e-01   2.872330e-02   1.160663e-01
    3.517502e-04   6.992593e-01   4.722621e-02   2.531627e-01

    $ head -n 4 f.matrix | cut -c1-50
    4 34429
    6.788623e-02   1.000000e-06   3.573932e-01   1.000000e-0
    1.000000e-06   1.154267e-01   4.001837e-01   3.153751e-0
    9.096221e-02   5.293618e-03   9.962799e-02   1.000000e-0

For genotype likelihoods, first prepare the data in beagle format; then convert the it to an .lgm file.

    $ head -n 4 sample.bgl | cut -c1-78
    marker allelel1 allelel2 Ind0     Ind0     Ind0     Ind1     Ind1     Ind1    
    0      0        0        0.000133 0.333287 0.666580 0.333333 0.333333 0.333333
    1      0        0        0.000001 0.998406 0.001593 0.333333 0.333333 0.333333
    2      0        0        0.000053 0.999946 0.000001 0.333333 0.333333 0.333333

    $ convert bgl2lgm ./sample.bgl ./g.lgm
    $ qpas ./g.lgm -k 4 -qo ./q.matrix -fo ./f.matrix -mi 5
    seed: 2236408223

    iter   duration    log-likelihood   delta-lle
    0      0.381237    -6.925665e+06
    1      1.647531    -5.092075e+06    1.833590e+06
    2      1.572898    -5.018263e+06    7.381209e+04
    3      1.547442    -4.983535e+06    3.472794e+04
    4      1.533596    -4.952988e+06    3.054679e+04
    5      1.529023    -4.939365e+06    1.362250e+04

    Writing Q matrix to ./q.matrix
    Writing F matrix to ./f.matrix

    $ head -n 4 q.matrix
    265 4
    1.000000e-06   1.679230e-01   7.901021e-01   4.197486e-02
    1.000000e-06   1.677569e-01   8.063353e-01   2.590779e-02
    9.999980e-07   8.379532e-05   9.049327e-01   9.498254e-02

    $ head -n 4 f.matrix | cut -c1-50
    4 22654
    6.919561e-01   8.982128e-01   9.297087e-01   9.245684e-0
    7.056771e-01   9.999990e-01   7.365498e-01   2.245157e-0
    9.999990e-01   3.936945e-01   6.771335e-01   6.756550e-0

The standard output from `qpas` contains four columns: iteration number, time elapsed, log likelihood value, and the difference in log likelihood values between iterations. The `-qo` output file records the admixture inference, which can be used for interpretation directly.

    python ./tools/plot_q.py ./q.matrix ./q-bar-chart.pdf

The `-fo` output file records the allele frequency inference, which can be used to estimate population covariances with `nemeco`.

    $ nemeco ./g.lgm ./f.matrix -co c.matrix -mi 5
    iter   duration   delta-lle      log-likelihood
    1      0.002092   0.000000e+00   -1.693898e+04
    2      0.000860   2.341308e+04   6.474094e+03
    3      0.000859   8.106349e+03   1.458044e+04
    4      0.000857   0.000000e+00   1.458044e+04
    5      0.000857   0.000000e+00   1.458044e+04

    log likelihood = 14580.4
    Writing C matrix to c.matrix

    $ nemeco ./g.dgm ./f.matrix -co ./c.matrix -mi 5
    iter   duration   delta-lle      log-likelihood
    1      0.001374   0.000000e+00   -8.439035e+03
    2      0.000561   1.353884e+04   5.099802e+03
    3      0.000582   5.148315e+03   1.024812e+04
    4      0.000549   0.000000e+00   1.024812e+04
    5      0.000557   0.000000e+00   1.024812e+04

    log likelihood = 10248.1
    Writing C matrix to ./c.matrix

    $ cat c.matrix
    3 3
    1.844469e-01   7.182917e-02   9.315245e-02
    7.182917e-02   1.599473e-01   7.554783e-02
    9.315245e-02   7.554783e-02   2.084383e-01

We approximate the estimated covariance matrix into a population tree using `cov2nwk`, and produce a visualization of the tree using `nwk2svg`.  For a better visualization of the inferred Newick tree, copy the nwk file contents and visit `nemetree` at http://www.jade-cheng.com/trees/

    $ convert cov2nwk ./c.matrix ./tree.nwk

    $ cat ./tree.nwk
    (1:0.0931538,(2:0.0862588,0:0.0736885):0.0194639,3:0.113427);

    $ convert nwk2svg ./tree.nwk ./tree.svg

If the intermediate Newick file is unneeded, it is possible to pipe output through the conversion.

    $ cat ./c.matrix | convert cov2nwk | convert nwk2svg > ./tree.svg

With the inferred population covariances and allele frequencies, we scan for covariance outliers.  The standard output from `selscan` contains four columns, the scalar value when local best likelihood is reached, the local log likelihood obeying global covariances, the local optimal log likelihood, and the likelihood ratio of this locus.  The total number and order of loci match with the input genotype data.

    $ selscan ./g.dgm ./f.matrix c.matrix > lle-ratios.txt
    $ selscan ./g.lgm ./f.matrix c.matrix > lle-ratios.txt

    $ head -n 3 lle-ratios.txt
    scalar          global-lle      local-lle       lle-ratio
    +1.000000e+00   +1.418028e+00   +1.418028e+00   +0.000000e+00
    +1.000000e+00   +1.769128e+00   +1.769128e+00   +0.000000e+00
    +1.000000e+00   +1.213023e+00   +1.213023e+00   +0.000000e+00

The workflow described above is for demonstration purposes only.  For real data analysis, the structure inference using `qpas` would include many fewer loci than a selection scan using `selscan`, which would require multiple millions of loci.  What's shown above, a scan of allele frequencies produced directly from the structure analysis, would be inadequate.  If selection study is the goal, the first step should be to obtain a full genome dataset of high quality.  Then a subset of this data, ~100 Kbp unlinked markers, should be used for the structure analysis with `qpas`.  After that, the `-fq` and `-qi` options should be used for `qpas` to produce admixture-corrected allele frequencies for the full genome dataset.  Finally, it should be possible to proceed to the selection study with full genome allele frequencies.

    $ qpas ./g_subset.lgm -k 4 -qo ./q_subset.matrix -fo ./f_subset.matrix -mi 5
    :
    $ nemeco ./g_subset.lgm ./f_subset.matrix -mi 5 -co ./cout.matrix
    :
    $ qpas ./g_full.dgm -k 4 -qi ./q_subset.matrix -fo ./f_full.matrix -mi 5 -fq
    :
    $ selscan ./g_full.dgm ./f_full.matrix cout.matrix
    :
