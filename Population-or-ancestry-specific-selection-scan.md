For a population-specific selection scan, we use the `-cs` option of the `selscan` program.  Here is the full usage of this program:

https://github.com/jade-cheng/ohana/wiki/selscan

To form a matrix that goes into the `-cs` option, we start with the C matrix estimated by `nemeco` program, which is part of Ohana's structure and phylogeny analyses.  If you need more help on this, please refer to the basic workflow here:

https://github.com/jade-cheng/ohana/wiki/example-workflow

For example, here is an `nemeco` estimated C matrix of a 4-population analysis:

```
3 3
2.3948180355540361e-01	1.0277090482347585e-01	1.4953198335964224e-01
1.0277090482347585e-01	3.1676494560397217e-01	1.1983918950284130e-01
1.4953198335964224e-01	1.1983918950284130e-01	5.2016676552641805e-01
```

It corresponds to the following newick tree:

```
(1:0.098484,(2:0.20546,0:0.111305):0.0382269,3:0.362101);
```

Graphically it look like this:

[[https://github.com/jade-cheng/ohana/blob/master/doc/tree.png|alt=tree]]

This representation is obtained from `nemetree`, a web service at the following website:

http://jade-cheng.com/graphs/nemetree/

The estimated C matrix reflects the null hypothesis.  The one sent to the `-cs` option reflects the selection hypothesis that you wish to investigate.  Say, we have the following estimated C matrix:

```
3 3
a b c
b d e
c f g
```

By default (`-cs` omitted), the program tests the global hypothesis, i.e. not population-specific.  In this default, all values in the C matrix is scaled up by a multiplication factor.

To test a hypothesis specific to component 0, we send to `-cs` a matrix where all values in C is added by a constant, e.g:

```
3 3
a+h b+h c+h
b+h d+h e+h
c+h f+h g+h
```

To test a hypothesis specific to component 1, we send to `-cs` a matrix where the first diagonal value is scaled up, e.g:

```
3 3
a+h b c
b   d e
c   f g
```

The same goes for component 2,  

```
3 3
a b   c
b d+h e
c f   g
```

…  and 3.

```
3 3
a b c
b d e
c f g+h
```

Please note the value of `h` is an arbitrary starting constant that serves to initialize the optimization algorithm. We recommend setting it to 10, but it will be automatically optimized by Ohana.

With the `-cs` matrix constructed to reflect your selection hypothesis, we can now execute the `selscan` command and obtain the likelihood ratios:

```
$ selscan ./g.dgm ./f.matrix ./c.matrix -cs ./cs.matrix > lle-ratios.txt

$ head -n 3 lle-ratios.txt
scalar          global-lle      local-lle       lle-ratio
+1.000000e+00   +1.418028e+00   +1.418028e+00   +0.000000e+00
+1.000000e+00   +1.769128e+00   +1.769128e+00   +0.000000e+00
+1.000000e+00   +1.213023e+00   +1.213023e+00   +0.000000e+00
```