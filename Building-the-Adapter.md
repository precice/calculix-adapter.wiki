After [installing preCICE](https://github.com/precice/precice/wiki/Get-preCICE) and [getting the CalculiX source and the required dependencies](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX), you can now build the adapter, i.e. a modified CCX executable.

## Building the adapted CalculiX

1. Download and unzip the adapter (e.g. in the `CaluliX` folder):

    ```shell 
    wget https://github.com/precice/calculix-adapter/archive/master.zip 
    unzip master.zip 
    cd calculix-adapter-master
    ``` 
2. Now in  the calculix-adapter-master folder edit the `Makefile` to set path to libraries (CCX and, if build from source, SPOOLES, ARPACK, yaml-cpp).
3. Clean any previous builds with `make clean`.
4. Build with `make` (e.g. `make -j 4` for parallel).
5. You should now have a new executable `ccx_preCICE` in the `bin/` folder of the adapter. You may move this file to a path known by your system, or [add this to your `PATH`](https://unix.stackexchange.com/a/26059/36693) (careful when doing this!).

### Makefile options

The adapter is built using GNU Make. The `Makefile` contains a few variables on top, which need to be adapted to your system:

 1. `CCX`: Location of the original CalculiX solver (CCX) source code ("src" directory)
 2. `SPOOLES`: Location of SPOOLES (top-level directory)
 3. `ARPACK`: Location of ARPACK (top-level directory)
 4. `YAML`: Location of the YAML parser (configuration file reader) (top-level directory)

If you got SPOLLES, ARPACK, and yaml-cpp from source, you can leave the variables 2-4 empty.

Other changes you _may_ need:
- adjust the name of the ARPACK library `libarpack_INTEL.a`.
- adjust the compiler `FC` from `mpifort` to `mpif90` or to whatever your system uses.

### Notes on preCICE versions

<details><summary>In case you are using some very old preCICE version, please upgrade. Our <a href="https://precice.discourse.group/" title="preCICE forum">community</a> is happy to help you. Click here and keep reading if you loved preCICE v1.x and (optionally) wish The Beatles were still around.</summary>

1. This adapter expects the preCICE C bindings in `[prefix]/include/precice/SolverInterfaceC.h` and gets this path from pkg-config. In other words, this assumes that preCICE (at least v1.4.0) has been built & installed with CMake (e.g. using a Debian package). In case you want to keep using preCICE built with SCons, see the changes invoked by [Pull Request #14](https://github.com/precice/calculix-adapter/pull/14).
2. Starting from preCICE v1.2.0, the name (and the respective paths) of the language "adapters" have changed to language "bindings". This affects the line `#include "precice/bindings/c/SolverInterfaceC.h"` in `calculix-adapter/adapter/PreciceInterface.c`. To compile with older preCICE versions, change `bindings` to `adapters`.
</details>