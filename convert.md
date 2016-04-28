To facilitate different stages of the analysis, we provide several conversion subroutines.

* `ped2dgm` converts genotype observations from the plink format to feed into `qpas`.
* `bgl2lgm` converts genotype likelihoods from the beagle format to feed into `qpas`.
* `cov2nwk` first converts a covariance matrix to a distance matrix, then it implements the Neighbor Joining algorithm to approximate the distance matrix into a Newick tree.
* `nwk2svg` produces a scalar vector graphics representation of the Newcik tree.  The output can be viewed with web browsers and modified with graphics editors like Inkscape.  
* `nwk2cov` converts a Newick tree to a covariance matrix. This can be useful when a tree-compatible covariance matrix is desired for `selscan`.

        $ convert --help
        USAGE
          convert <command> [<input> <output>]

        ARGUMENTS
          command  one of the following conversion types:
                   bgl2lgm
                   cov2nwk
                   nwk2cov
                   nwk2svg
                   ped2dgm

        COMMANDS
          bgl2lgm  Converts a beagle file to an lgm matrix.  Each line of the beagle
                   file is split into a number of fields.  The first three fields are
                   ignored.  The remaining fields are split into individuals, each of
                   which must contain three genotype likelihoods.

          cov2nwk  Converts a covariance matrix to a Newick-formatted tree.  First the
                   covariance matrix is converted into a distance matrix, which is then
                   approximated into a Newick-formatted tree using the Neighbor Joining
                   algorithm.

          nwk2cov  Converts a Newick-formatted tree to a covariance matrix.  Each tree
                   structure is mapped to a covariance matrix unambiguously.

          nwk2svg  Converts a Newick-formatted tree to an SVG representation.  To find
                   an appealing arrangement of a tree, this converter takes inspiration
                   from an electrostatic field and models tree components as like-signed
                   charged particles with nodes constrained by the branches that connect
                   them. It then utilizes the Nelder-Mead algorithm to minimize the
                   total potential energy of this system and achieve an optimal tree
                   layout.

          ped2dgm  Converts a plink ped file to a dgm matrix. Each line of the ped file
                   is split into a number of fields, separated by tabs. The first six
                   fields are ignored, but the remaining fields must consist of two
                   symbols separated by a space. Each pair of symbols is considered a
                   pair of a column.

          For all commands, if no arguments are given, the source file is read from
          standard input and the output file is written to standard output. Otherwise,
          the path to the input file and output file must be specified after the
          conversion type argument.

        OPTIONS
          --help,-h    shows this help message and exits

        DESCRIPTION
          Converts files.

        EXAMPLE
          $ convert nwk2svg foo.nwk foo.svg
          $ cat bar.bgl | convert bgl2lgm > bar.lgm

        BUGS
          Report any bugs to Jade Cheng <info@jade-cheng.com>.

        Copyright (c) 2015-2016 Jade Cheng

sdfsdf