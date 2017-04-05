## Question:
I get the following error message when I tried to run Ohana's programs.

    error while loading shared libraries: libopenblas.so.0:
    cannot open shared object file: No such file or directory

## Answer:
This error message seems to indicate Ohana built successfully, but the operating system is unable to find the OpenBLAS shared libraries when programs execute.  It's likely that the operating system hasn't been configured to search for OpenBLAS libraries.

Assuming you're running Linux and that OpenBLAS is installed to `/opt/openblas`, could may try the following before running Ohana's programs.

    $ export LD_LIBRARY_PATH=/opt/openblas/lib:$LD_LIBRARY_PATH

With any luck, that will eliminate the error about `libopenblas.so.0`.  To make the change permanent, you can add an entry to your dynamic linker's configuration.  On most systems, that's done by adding a file, containing the path to your library, to a new file in the `/etc/ld.so.conf.d` directory and then refreshing the cache.  For example,

    $ echo /opt/openblas/lib | sudo tee -a /etc/ld.so.conf.d/openblas.conf
    $ sudo ldconfig

## Question:
How do I install OpenBLAS and Ohana in a user home directory on a Linux server?

## Answer:
First, because I'm not going to install this globally, I have a few environment variables I set up in my bash profile:

    $ ls
    bin  lib  opt  src

    $ cat .bash_profile
    export PATH=$HOME/bin:$PATH
    export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH
    export LIBRARY_PATH=$HOME/lib:$LIBRARY_PATH

Next, I built OpenBLAS:

    ~/src$ git clone https://github.com/xianyi/OpenBLAS.git
    :
    ~/src/OpenBLAS$ make PREFIX=$HOME/opt/OpenBLAS
    :
    ~/src/OpenBLAS$ make PREFIX=$HOME/opt/OpenBLAS install
    :

I then make links to the OpenBLAS libraries in my `$HOME/lib` directory.

    ~/lib$ find $HOME/opt/OpenBLAS/lib/lib* -exec ln -s {} \;

    ~/lib$ ls
    libopenblas.a
    libopenblas_bobcatp-r0.2.20.dev.a
    libopenblas_bobcatp-r0.2.20.dev.so
    libopenblas.so
    libopenblas.so.0

Next, I built Ohana with the configuration file pointing to my `$HOME/opt` directory.

    ~/src$ git clone https://github.com/jade-cheng/ohana.git
    :

    ~/src/ohana$ cat configure.mk
    CXX            = g++
    OPENBLAS       = /home/jade/opt/OpenBLAS
    INSTALL_PREFIX = /home/jade/opt/ohana

    ~/src/ohana$ make
    + src/convert/jade.main.cpp
    + bin/convert
    + src/cpax/jade.main.cpp
    + bin/cpax
    + src/filter/jade.main.cpp
    + bin/filter
    + src/nemeco/jade.main.cpp
    + bin/nemeco
    + src/qpas/jade.main.cpp
    + bin/qpas
    + src/selscan/jade.main.cpp
    + bin/selscan

I then copied the build output to my `$HOME/opt` directory and linked the binaries in my `$HOME/bin`.

    $ ~/src/ohana$ mkdir -p $HOME/opt/ohana/bin
    $ ~/src/ohana$ cp bin/* $HOME/opt/ohana/bin

    $ ~/bin$ find $HOME/opt/ohana/bin/* -exec ln -s {} \;

    $ ~/bin$ ls
    convert  cpax  filter  nemeco  qpas  selscan

And Ohana is running.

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
I tried compiling OHANA and I got the following error.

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
It could be that you're using an older version of OpenBLAS. The current release is 0.2.19. I'm running 0.2.14.  You can find out this information:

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

That makes me wonder if your OpenBLAS was compiled without a fortran compiler installed.  If I recall correctly, the OpenBLAS build system will compile and link the LAPACK functions only if fortran is installed, but even if it isn't, it still generates its libraries after printing a warning.  You can check if fortran is installed:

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
As of Nov 2016, OpenBLAS installed through the repository wasn't compiled with the LAPACK features.  I don't know why they chose to build it that way, but they did.


## Question:
My OpenBLAS directory structure is different.

By default, OpenBLAS installs to a directory (in my case `/opt/OpenBLAS`) that contains three subdirectories: bin, lib, and include. For example, I see this on my systems:

    $ find /opt/OpenBLAS/
    /opt/OpenBLAS/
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


Ohana's Makefile expects this directory structure and will fail if the lib or include subdirectories are not there.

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

    $ ~/src$ git clone https://github.com/xianyi/OpenBLAS.git
    :
    $ ~/src/OpenBLAS$ make PREFIX=$HOME/opt/OpenBLAS TARGET=BOBCAT
    :
    $ ~/src/OpenBLAS$ make PREFIX=$HOME/opt/OpenBLAS install
    :
