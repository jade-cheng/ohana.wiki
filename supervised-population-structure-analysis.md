There is an option to do supervised clustering in Ohana.  It is done through the "force grouping" option, which is an optional command-line input for "qpas" (and "cpax"). 

~~~~
--force,-fg     indicates the next argument is the path to a
                file identifying an assignment of components
                for each individual and a range of Q values for
                each component
~~~~

It allows a priori assignments of mixture compositions for each individual:

~~~~
[Forced-Grouping File Format]

A forced-grouping file is an ASCII file in the following format.  All values
are separated by whitespace, and lines beginning with '#' are treated as
comments and ignored.  The first value indicates the number of individuals
(N), the second value indicates the number of components (K), the next N
values represent the population index for each individual, and the remaining
values represent matrices of ranges for the Q matrix.  Each matrix is
[2K x 1] in which the first K values indicate the minimum Q values, and the
last K values indicate the maximum Q values.
~~~~

For example, let's say I have a test dataset.  When running in the unsupervised model (without the `-fg` option),

~~~~
qpas g.dgm -k 3 -e 0.001 -qo q-unsupervised.matrix -fo f-unsupervised.matrix
~~~~

... it produces the following admixture plot:
[[https://github.com/jade-cheng/ohana/blob/master/doc/fg-1.png|alt=unsupervised]]


But if I wanted to force all individuals to 100% except the last 10, i.e. reference populations plus 10 experimental samples, I'd supply the following file as my `-fg` option:

~~~~
$ cat fg.txt 
# 'I' Individuals and 'K' Components
80 3

# Population Assignments per Individual
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
2 2 2 2 2 2 2 2 2 2
2 2 2 2 2 2 2 2 2 2
1 1 1 1 1 1 1 1 1 1
0 0 0 0 0 0 0 0 0 0
3 3 3 3 3 3 3 3 3 3

# Population 0
6 1
1.0  0.0  0.0
1.0  0.0  0.0

# Population 1
6 1
0.0  1.0  0.0
0.0  1.0  0.0

# Population 2
6 1
0.0  0.0  1.0
0.0  0.0  1.0

# Population 3
6 1
0.0  0.0  0.0
1.0  1.0  1.0
~~~~

This makes 4 populations.  The first 3 have 100% of each of the 3 components because they have the same lower and upper bounds, e.g. (1, 0, 0).  Samples in the last population are free to have any mixture because the lower bound is (0, 0, 0) and the upper bound is (1, 1, 1).

~~~~
qpas g.dgm -k 3 -e 0.001 -fg fg.txt -qo q-supervised.matrix -fo f-supervised.matrix
~~~~

This produces the following admixture plot:
[[https://github.com/jade-cheng/ohana/blob/master/doc/fg-2.png|alt=supervised]]
