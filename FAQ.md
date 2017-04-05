# Q: I get error message:

    `error while loading shared libraries: libopenblas.so.0:`
    `cannot open shared object file: No such file or directory`

# A: This error message seems to indicate Ohana built successfully, but the operating system is unable to find the OpenBLAS shared libraries when programs execute.  It's likely that the operating system hasn't been configured to search for OpenBLAS libraries.

Assuming you're running Linux and that OpenBLAS is installed to `/opt/openblas`, you may try the following before running any program from Ohana.

    `$ export LD_LIBRARY_PATH=/opt/openblas/lib:$LD_LIBRARY_PATH`

With any luck, that will eliminate the error about `libopenblas.so.0`.  To make the change permanent, you can add an entry to your dynamic linker's configuration.  On most systems, that's done by adding a file, containing the path to your library, to a new file in the `/etc/ld.so.conf.d directory` and then refreshing the cache.  For example,

    `$ echo /opt/openblas/lib | sudo tee -a /etc/ld.so.conf.d/openblas.conf`
    `$ sudo ldconfig`

