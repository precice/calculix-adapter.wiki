# CalculiX

Before installing the adapter, CalculiX itself must be downloaded from http://www.dhondt.de. CalculiX consists of the solver, called "CCX" and a pre- and postprocessing software with graphical user interface "CGX". The installation procedure of CalculiX is described in the *README* files of the respective packages. Moreover, SPOOLES and ARPACK need to be installed for CalculiX. The procedure is also explained in the *README* files of CalculiX. You can also find detailed instructions for installing SPOOLES and ARPACK and coupled CalculiX on the [wiki page](https://github.com/precice/calculix-adapter/wiki/Installation-instructions-for-CalculiX)

# preCICE
It is assumed that preCICE has been installed successfully beforehand. Concerning installation instructions for preCICE, have a look at the preCICE-wiki pages on GitHub: https://github.com/precice/precice/wiki/Get-preCICE.

## Notes on preCICE versions

1. This adapter expects the preCICE C bindings in `[prefix]/include/precice/SolverInterfaceC.h` and gets this path from pkg-config. In other words, this assumes that preCICE (at least v1.4.0) has been built & installed with CMake (e.g. using a Debian package). In case you want to keep using preCICE built with SCons, see the changes invoked by [Pull Request #14](https://github.com/precice/calculix-adapter/pull/14).
2. Starting from preCICE v1.2.0, the name (and the respective paths) of the language "adapters" have changed to language "bindings". This affects the line `#include "precice/bindings/c/SolverInterfaceC.h"` in `calculix-adapter/adapter/PreciceInterface.c`. To compile with older preCICE versions, change `bindings` to `adapters`.
### Adapter
The adapter makes use of an additional input configuration file in YAML format. Therefore, the YAML parser "yaml-cpp" needs to be installed. It can either be [built from the source code](https://github.com/jbeder/yaml-cpp) (see the included README file), or installed from the OS repositories. **Note:** If you use Boost 1.67 or newer, then you also need to install yaml-cpp 0.6 or newer.

The adapter source code can be downloaded from https://github.com/precice/calculix-adapter. The adapter is installed via a *Makefile*. It contains five variables that need to be adapted to your system:

 1. `CCX`: Location of the original CalculiX solver (CCX) source code ("src" directory)
 2. `SPOOLES`: Location of SPOOLES (top-level directory)
 3. `ARPACK`: Location of ARPACK (top-level directory)
 4. `PRECICE_ROOT`: Location of preCICE (top-level directory)
 5. `YAML`: Location of the YAML parser (configuration file reader) (top-level directory)

Furthermore, you might need to adapt the name of the ARPACK library `libarpack_INTEL.a` to your setting. 
Type "make" for building and "make clean" before a rebuild from the top-level directory of the adapter code, in which the *Makefile* is located. After building successfully, the executable "ccx_preCICE" is located in the "bin" folder.
You may want to add this to your `$PATH`, or move it to a searchable `bin` directory.

By default, the Makefile uses the `mpifort` compiler wrapper. You may need to change this to `mpif90` or to whatever your system uses.

# Building on SuperMUC

In order to install CalculiX and the adapter on superMUC, a number of depencies are first required. Initially, preCICE must be installed. The instructions for installing preCICE on superMUC can be found [here](https://github.com/precice/precice/wiki/SuperMUC).

Additionally, [SPOOLES](http://www.netlib.org/linalg/spooles/spooles.2.2.html), [ARPACK](https://www.caam.rice.edu/software/ARPACK/) and yaml are required. 

To install SPOOLES, some changes are necessary.
1. makefile ~/SPOOLES.2.2/Tree/src/makeGlobalLib contains an error: file "drawTree.c" does not exist and should be replaced by "tree.c".
2. Changes to the Make.inc file must be done according to the CalculiX install [Manual](http://www.dhondt.de/INST_CCX_2_8_MAC_02_10_2015.pdf), page 16 and 17.

In installing ARPACK, the HOME directory needs to be specified in the "ARmake.inc" file. No changes are necessary for the Makefile. To install ARPACK, run "make lib" in the ARPACk directory.

Any problems with the installation of SPOOLES and ARPACK can be searched in the installation [instructions](http://www.dhondt.de/INST_CCX_2_8_MAC_02_10_2015.pdf).

To install yaml-cpp, run in the source directory:

```
mkdir build
cd build
cmake ..

make
make install
```
yaml-cpp 0.5.3 is known to work. Newer version may also work. yaml-cpp can be downloaded from 
```
wget https://github.com/jbeder/yaml-cpp/archive/release-0.5.3.tar.gz -O - | tar xz 
```

## Module List
The following modules available in superMUC are known to work for the CalculiX adapter installation. 
1. python/3.5_anaconda_nompi
2. scons/3.0.1  
3. valgrind/3.10
4. petsc/3.8
5. boost/1.65_gcc
6. gcc/6
7. mpi.intel/2017

## Makefile Changes
The paths to the CalculiX CCX, SPOOLES, ARPACK and YAML must be specified.
Line 61: "FC = mpifort" can be commented out and replaced with "FC = gfortran". 

The path to the pkgconfig file needs to be stated. The command "export PKG_CONFIG_PATH=/path/to/lib/pkgconfig" must be provided. It is easier to install preCICE with the "CMAKE_INSTALL_PREFIX" set to the path where preCICE is installed.

## Adapter Installation

To install the adapter, the command with the following configurations is known to work: 
```
cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=/path -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
```
