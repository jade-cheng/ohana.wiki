## Building Ohana on macOS High Sierra

The general idea is to ensure Apple's command-line development tools and GNU Fortran are installed. Then we'll build OpenBLAS and Ohana from GitHub.

### Command-Line Development Tools

Check if the command-line development tools are installed:

```shell
$ which g++
/usr/bin/g++

$ g++ --version
Apple LLVM version 9.1.0 (clang-902.0.39.2)
⋮
```

If they aren't, install Xcode and the latest Command Line tools from Apple:

https://developer.apple.com/

### GNU Fortran

Check if [GNU Fortran](http://www.gnu.org/software/gcc/fortran/) is installed. If it isn't installed, we recommend installing it through [Homebrew](https://brew.sh/) Cask:

```shell
$ brew cask install gfortran
⋮
gfortran was successfully installed!

$ which gfortran
/usr/local/bin/gfortran

$ gfortran --version
GNU Fortran (GCC) 6.3.0
⋮
```

### OpenBLAS

Install the latest [OpenBLAS](https://www.openblas.net/) implementation. We recommend installing it from its GitHub repository to a subdirectory of your home folder. In this example, we'll install it to `$HOME/Applications/OpenBLAS`.

```shell
$ git clone https://github.com/xianyi/OpenBLAS.git
⋮
Resolving deltas: 100% (27255/27255), done.

$ cd ./OpenBLAS

$ make
⋮
To install the library, you can run "make PREFIX=/path/to/your/installation install".

$ make PREFIX=$HOME/Applications/OpenBLAS install
⋮
Install OK!
```

### Ohana

Install the latest [Ohana](https://github.com/jade-cheng/ohana) implementation. We recommend installing it from its GitHub repository to a subdirectory of your home folder.

```shell
$ git clone https://github.com/jade-cheng/ohana.git
⋮
Resolving deltas: 100% (368/368), done.

$ cd ./ohana
```

Using your preferred text editor, modify `configure.mk` to specify where OpenBLAS is installed and to where Ohana will be installed. In this example, we'll install it to `$HOME/Applications/Ohana`.

```
$ cat ./configure.mk
CXX            = g++
OPENBLAS       = $(HOME)/Applications/OpenBLAS
INSTALL_PREFIX = $(HOME)/Applications/Ohana
```

Then `make` and `make install` Ohana:

```
$ make
⋮
+ src/selscan/jade.main.cpp
+ bin/selscan

$ make install
⋮
bin/selscan -> /Users/jade/Applications/Ohana/bin/selscan
```

At this point, Ohana should be installed and linked to use the OpenBLAS built previously. To verify the correct OpenBLAS is linked to Ohana, use the macOS `olink` tool:

```shell
$ cd $HOME/Applications/Ohana/bin

$ olink -L ./qpas
./bin/qpas:
  /Users/jade/Applications/OpenBLAS/lib/libopenblas_sandybridgep-r0.3.2.dev.dylib (compatibility version 0.0.0, current version 0.0.0)
  /usr/lib/libc++.1.dylib (compatibility version 1.0.0, current version 400.9.0)
  /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1252.50.4)
```
