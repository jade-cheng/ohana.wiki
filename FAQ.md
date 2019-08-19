## Question:
I get the following error message when I try to run Ohana's programs.

    error while loading shared libraries: libopenblas.so.0:
    cannot open shared object file: No such file or directory

## Answer:
This error message seems to indicate Ohana built successfully, but the operating system is unable to find the OpenBLAS shared libraries when programs execute.  It's likely that the operating system hasn't been configured to search for OpenBLAS libraries.

Assuming you're running Linux and that OpenBLAS is installed to `/opt/OpenBLAS`, try the following before running Ohana's programs.

    $ export LD_LIBRARY_PATH=/opt/OpenBLAS/lib:$LD_LIBRARY_PATH

With any luck, that will eliminate the error about `libopenblas.so.0`.  To make the change permanent, you can add an entry to your dynamic linker's configuration.  On most systems, that's done by adding a file, containing the path to your library, to a new file in the `/etc/ld.so.conf.d` directory and then refreshing the cache.  For example,

    $ echo /opt/OpenBLAS/lib | sudo tee -a /etc/ld.so.conf.d/openblas.conf
    $ sudo ldconfig

## Question:
How do I install OpenBLAS and Ohana in a user's home directory on a Linux workstation?

## Answer:
First, if necessary, I would create a few directories (`bin`, `lib`, `opt`, and `src`) in the user's home directory and export some environment variables (`PATH`, `LD_LIBRARY_PATH`, and `LIBRARY_PATH`) from the user's bash profile:

    $ ls $HOME
    bin lib opt src ...

    $ cat $HOME/.bash_profile
    export PATH=$HOME/bin:$PATH
    export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH
    export LIBRARY_PATH=$HOME/lib:$LIBRARY_PATH

Next, I would make sure `gfortran` is installed and then build OpenBLAS:

    $ which gfortran
    /usr/bin/gfortran

    $ cd $HOME/src
    $ git clone https://github.com/xianyi/OpenBLAS.git
    :

    $ cd $HOME/src/OpenBLAS
    $ make PREFIX=$HOME/opt/OpenBLAS
    :

    $ make PREFIX=$HOME/opt/OpenBLAS install
    :

I would then make links to the OpenBLAS libraries in the `$HOME/lib` directory.

    $ cd $HOME/lib
    $ find $HOME/opt/OpenBLAS/lib/lib* -exec ln -s {} \;
    $ ls
    libopenblas.a
    libopenblas_bobcatp-r0.2.20.dev.a
    libopenblas_bobcatp-r0.2.20.dev.so
    libopenblas.so
    libopenblas.so.0

Next, I would build and install Ohana with the configuration file pointing to the `$HOME/opt` directory.

    $ cd $HOME/src
    $ git clone https://github.com/jade-cheng/ohana.git
    :

    $ cd $HOME/src/ohana
    $ cat configure.mk
    CXX            = g++
    OPENBLAS       = /home/jade/opt/OpenBLAS
    INSTALL_PREFIX = /home/jade/opt/ohana

    $ make
    + src/convert/jade.main.cpp
    + bin/convert
    + src/cpax/jade.main.cpp
    + bin/cpax
    + src/filter/jade.main.cpp
    + bin/filter
    + src/nemeco/jade.main.cpp
    + bin/nemeco
    + src/neoscan/jade.main.cpp
    + bin/neoscan
    + src/qpas/jade.main.cpp
    + bin/qpas
    + src/selscan/jade.main.cpp
    + bin/selscan


    $ make install
    bin/convert -> /home/jade/opt/ohana/bin/convert
    bin/cpax -> /home/jade/opt/ohana/bin/cpax
    bin/filter -> /home/jade/opt/ohana/bin/filter
    bin/nemeco -> /home/jade/opt/ohana/bin/nemeco
    bin/neoscan -> /home/jade/opt/ohana/bin/neoscan
    bin/qpas -> /home/jade/opt/ohana/bin/qpas
    bin/selscan -> /home/jade/opt/ohana/bin/selscan

I would then link the build output into `$HOME/bin`.

    $ cd $HOME/bin
    $ find $HOME/opt/ohana/bin/* -exec ln -s {} \;
    $ ls
    convert  cpax  filter  nemeco  neoscan  qpas  selscan

At this point, the Ohana should be able to run.

    $ cat foo.lgm
    2 4
    0.1  0.2  0.3  0.4
    0.5  0.6  0.7  0.8
    2 4
    0.9  0.8  0.7  0.6
    0.5  0.4  0.3  0.2
    2 4
    0.1  0.9  0.2  0.8
    0.3  0.7  0.4  0.6

    $ qpas foo.lgm -k 2 -mi 3
    seed: 2152638255

    iter    duration    log_likelihood    delta-lle
    0    0.000801    -5.3714719921005694e+00
    1    0.000755    -4.8504808441096561e+00 5.2099114799091328e-01
    2    0.000070    -4.8952343528003022e+00 -4.4753508690646093e-02
    3    0.000079    -4.8959000829260360e+00 -6.6573012573378776e-04

    [Q Matrix]
    2 2
    9.9999899999999997e-01    9.9999999999999995e-07
    9.9999999999999995e-07    9.9999899999999997e-01

    [F Matrix]
    2 4
    5.0000050000044471e-01    9.9999899999999997e-01 4.4444408885928216e-01    9.9999899999999997e-01
    9.9999999999999995e-07    3.9999928444325128e-01 8.0002925103174383e-01    5.9999957661128522e-01

## Question:
I tried compiling Ohana and I got the following error.

    :
    + src/convert/jade.main.cpp
    In file included from src/lib/jade.matrix.hpp:11:0,
                     from src/lib/jade.neighbor_joining.hpp:10,
                     from src/convert/jade.cov2nwk.hpp:10,
                     from src/convert/jade.main.cpp:9:
    src/lib/jade.openblas.hpp:31:17: error: ‘OPENBLAS_CONST’ has not been declared
                     OPENBLAS_CONST blasint      n, ///< The number of elements.
                     ^
    :

## Answer:
It could be that you're using an older version of OpenBLAS. I'm running 0.2.14.  You can find out this information here:

    $ cat /opt/OpenBLAS/include/openblas_config.h | grep OPENBLAS_VERSION
    #define OPENBLAS_VERSION " OpenBLAS 0.2.14 "

It looks like they added the OPENBLAS_CONST definition (which is missing on your system) back in August of 2013, see:

    https://github.com/xianyi/OpenBLAS/commit/212463dce961827421a9c54f109a430c1599732c


## Question:
I get the following error when I tried to make.

    /opt/ohana$ make
    + src/convert/jade.main.cpp
    + bin/convert
    tmp/release/src/convert/jade.main.o: In function
    jade::basic_verification<double>::validate_c(jade::basic_matrix<double>
    const&)':
    jade.main.cpp:(.text._ZN4jade18basic_verificationIdE10validate_cERKNS_12basic_matrixIdEE[_ZN4jade18basic_verificationIdE10validate_cERKNS_12basic_matrixIdEE]+0x11f):
    undefined reference to `LAPACKE_dpotrf'
    jade.main.cpp:(.text._ZN4jade18basic_verificationIdE10validate_cERKNS_12basic_matrixIdEE[_ZN4jade18basic_verificationIdE10validate_cERKNS_12basic_matrixIdEE]+0x171):
    undefined reference to `LAPACKE_dpotri'
    collect2: error: ld returned 1 exit status
    manifest.mk:180: recipe for target 'bin/convert' failed
    make: *** [bin/convert] Error 1

## Answer:
Those linker errors seem to indicate that your OpenBLAS library doesn't provide the LAPACKE_* functions.  You can check for these functions in libopenblas.so:

    $ nm -g /opt/OpenBLAS/lib/libopenblas.so | grep LAPACKE_dpotrf
    0000000000a2c420 T LAPACKE_dpotrf
    0000000000a2c4a0 T LAPACKE_dpotrf_work

That makes me wonder if your OpenBLAS was compiled without a fortran compiler installed.  The OpenBLAS build system will compile and link the LAPACK functions only if fortran is installed, but even if it isn't, it still generates its libraries after printing a warning.  You can check if fortran is installed:

    $ gfortran --version
    GNU Fortran (Ubuntu 4.8.4-2ubuntu1~14.04.3) 4.8.4
    Copyright (C) 2013 Free Software Foundation, Inc.
    :

## Question:
OpenBLAS installed through Ubuntu's repository fails with:

    :
    undefined reference to `LAPACKE_dpotrf'
    :
    undefined reference to `LAPACKE_dpotri'

## Answer:
As of Nov 2016, OpenBLAS, as installed through the Ubuntu repository, isn't compiled with the LAPACK features.  I don't know why they chose to build it that way, but they did.  Try building OpenBLAS yourself with the LAPACK features included.


## Question:
My OpenBLAS directory structure is different.

## Answer:
By default, OpenBLAS installs to a directory (in my case `/opt/OpenBLAS`) that contains three subdirectories: `bin`, `lib`, and `include`.  For example, I see this on my systems:

    $ find /opt/OpenBLAS
    /opt/OpenBLAS
    /opt/OpenBLAS/bin
    /opt/OpenBLAS/lib
    /opt/OpenBLAS/lib/cmake
    /opt/OpenBLAS/lib/cmake/openblas
    /opt/OpenBLAS/lib/cmake/openblas/OpenBLASConfig.cmake
    /opt/OpenBLAS/lib/cmake/openblas/OpenBLASConfigVersion.cmake
    /opt/OpenBLAS/lib/libopenblas_haswellp-r0.2.15.a
    /opt/OpenBLAS/lib/libopenblas_haswellp-r0.2.15.so
    /opt/OpenBLAS/lib/libopenblas.so.0
    /opt/OpenBLAS/lib/libopenblas.so
    /opt/OpenBLAS/lib/libopenblas.a
    /opt/OpenBLAS/include
    /opt/OpenBLAS/include/lapacke_config.h
    /opt/OpenBLAS/include/f77blas.h
    /opt/OpenBLAS/include/openblas_config.h
    /opt/OpenBLAS/include/cblas.h
    /opt/OpenBLAS/include/lapacke_utils.h
    /opt/OpenBLAS/include/lapacke_mangling.h
    /opt/OpenBLAS/include/lapacke.h

Ohana's Makefile expects this directory structure and will fail if the `lib` or `include` subdirectories are not there.

## Question:
I failed to build OpenBLAS because the build system failed to detect xxx system's CPU correctly.

## Answer:
I looked at what CPU we have on xxx and found this:

    $ cat /proc/cpuinfo
    processor   : 59
    vendor_id   : AuthenticAMD
    cpu family  : 6
    model       : 13
    model name  : QEMU Virtual CPU version 1.5.3
    stepping    : 3
    :
    flags       : ... hypervisor lahf_lm abm sse4a 3dnowprefetch vmmcall
    :

I then chose a similar-looking CPU, `AMD/BOBCAT`, from their list of supported targets (see TargetList.txt). There might be a better option, but regardless, I then ran make and make install with my `$HOME/opt` directory as the install prefix.

    $ cd $HOME/src
    $ git clone https://github.com/xianyi/OpenBLAS.git
    :
    $ cd $HOME/src/OpenBLAS
    $ make PREFIX=$HOME/opt/OpenBLAS TARGET=BOBCAT
    :
    $ make PREFIX=$HOME/opt/OpenBLAS install
    :

If you continue to run into trouble building OpenBLAS, try searching their forums for additional help.

## Question:
When I try to run a program from `Ohana`, I receive an error from the system that indicates it cannot find `OpenBLAS`.  What might be wrong?

## Answer:
On Macs, the path to a shared library like OpenBLAS is stored within an executable itself, but in a standard UNIX environment, that path has to be configured through environment variables and configuration files. If it isn't configured correctly, a program will either report a missing library or accidentally link to the wrong library and then crash with a segmentation fault.

In your case, I'd first check if the correct version of OpenBLAS is dynamically linking with Ohana. I'd do this with the ldd program:

```
$ cd $HOME/Applications/Ohana/bin
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /home/jade/Applications/OpenBLAS/lib/libopenblas.so.0 (0x00007f1e1f07f000)
$ ./qpas --version
ohana/qpas 0.0.6421.38825
⋮
```

I'm guessing that when you run this command, libopenblas will appear as "not found" or (more likely) a path to a different OpenBLAS installation, e.g.

```
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /usr/lib/x86_64-linux-gnu/libopenblas.so.0 (0x00007fa233c47000)
```

If that's the case, I'd first try setting the LD_LIBRARY_PATH environment variable to make the dynamic linker find the correct OpenBLAS directory:

```
$ export LD_LIBRARY_PATH=$HOME/Applications/OpenBLAS/lib
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /home/jade/Applications/OpenBLAS/lib/libopenblas.so.0 (0x00007f1e1f07f000)
```

If that works, you can make the setting stick by adding that command to your $HOME/.bashrc file.

```
$ tail ~/.bashrc
⋮
export LD_LIBRARY_PATH=$HOME/Applications/OpenBLAS/lib
```

There are other ways to configure the dynamic linker, but the steps above don't require super-user privileges and should work with installations in your home directory.

## Question:
How do I run `neoscan`?

## Answer:
For running neoscan, we use the following command:

    neoscan ./full.dgm ./q.matrix ./f.matrix ./time.txt > ./neoscan.scan

The "time.txt" file contains a vector of scalar values.  It captures the durations of selection.  It follows the sample order in the input data ("cleaned_data.ped" and "full.dgm").  For example, a current-day sample would have 0 years of selection, an ancient sample would have its age that many years of selection.  It looks something like this:

    $ head -n 5 ./time.txt
    100 1
    115
    93
    117
    61

The selection scan's output follows the marker order in the input data ("cleaned_data.ped" and "full.dgm").  The last column "lle_ratio" is what we'd evaluate to identify selection outliers.

## Question:
The programs segfault when I try to run them.  Do Ohana programs on a Linux system?

## Answer:
Yes, Ohana runs on Linux. From the beginning, Linux/Ubuntu has been our primary development machine and installation target. We want to pay attention to misconfigured path for the dynamic linker.

On Macs, the path to a shared library like OpenBLAS is stored within an executable itself, but in a standard UNIX environment, that path has to be configured through environment variables and configuration files. If it isn't configured correctly, a program will either report a missing library or accidentally link to the wrong library and then crash with a segmentation fault.

I'd first check if the correct version of OpenBLAS is dynamically linking with Ohana. I'd do this with the `ldd` program:

```
$ cd $HOME/Applications/Ohana/bin
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /home/jade/Applications/OpenBLAS/lib/libopenblas.so.0 (0x00007f1e1f07f000)
$ ./qpas --version
ohana/qpas 0.0.6421.38825
⋮
```

I'm guessing that when you run this command, `libopenblas` will appear as "not found" or (more likely) a path to a different OpenBLAS installation, e.g.

```
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /usr/lib/x86_64-linux-gnu/libopenblas.so.0 (0x00007fa233c47000)
```

If that's the case, I'd first try setting the `LD_LIBRARY_PATH` environment variable to make the dynamic linker find the correct OpenBLAS directory:

```
$ export LD_LIBRARY_PATH=$HOME/Applications/OpenBLAS/lib
$ ldd ./qpas | grep libopenblas
    libopenblas.so.0 => /home/jade/Applications/OpenBLAS/lib/libopenblas.so.0 (0x00007f1e1f07f000)
```

If that works, you can make the setting stick by adding that command to your `$HOME/.bashrc` file.

```
$ tail ~/.bashrc
⋮
export LD_LIBRARY_PATH=$HOME/Applications/OpenBLAS/lib
```

There are other ways to configure the dynamic linker, but the steps above don't require super-user privileges and should work with installations in your home directory.
