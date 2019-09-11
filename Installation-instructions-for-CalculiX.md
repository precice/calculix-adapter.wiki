Before installing the adapter, CalculiX itself must be downloaded from http://www.dhondt.de. CalculiX consists of the solver, called "CCX" and a pre- and postprocessing software with graphical user interface "CGX". The installation procedure of CalculiX is described in the *README* files of the respective packages, but we also give you the necessary information here.


Since CalculiX also depends on ARPACK and SPOOLES we first need to install them. 


## Spooles installation 

Download SPOOLES, e.g: 

```bash 
wget http://www.netlib.org/linalg/spooles/spooles.2.2.tgz 
```

Extract it in a separate directory 

```bash 
mkdir SPOOLES.2.2
tar zxvf spooles.2.2.tgz -C SPOOLES.2.2
cd SPOOLES.2.2
```

Edit by hand configuration file `Make.inc` to change the compiler version in line 14-15 
```make
CC = gcc
#CC = /usr/lang-4.0/bin/cc 
``` 

Now build the library: 

```bash
make lib 
``` 


## ARPACK 

Download Arpack and patch: 

```bash 
wget https://www.caam.rice.edu/software/ARPACK/SRC/arpack96.tar.gz 
wget https://www.caam.rice.edu/software/ARPACK/SRC/patch.tar.gz 
``` 

Unpack them (they will be unpacked in the newly created directory `ARPACK`) 

```bash 
tar xzfv arpack96.tar.gz 
tar xzfv patch.tar.gz 
cd ARPACK
``` 

Edit by hand `ARmake.inc` to specify build instructions. The following changes will depend on the directory structure of your system:

* **Line 28**:  Change `home = $(HOME)/ARPACK` to directory where ARPACK in extracted 
* **Line 115**: Change `MAKE    = /bin/make` to e.g. `MAKE  =  make ` (if needed)
* **Line 120**: Change `SHELL   = /bin/sh` to e.g. `SHELL =  sh `  (if needed) 
* **Lines 104 - 105**: Specify your fortran compiler and compiler flags, e.g. for the gnu systems: 
```make
FC = gfortran
#FFLAGS = -O -cg89 
``` 
* **Line 35**: Modify the platform suffix for the library and remember it, since Calculix adapter makefile will depend on it ( by default it will use suffix INTEL for Linux and MAC for mac systems). For example change 
`PLAT = SUN4` to `PLAT = INTEL`                                                                   
* You will probably get linking errors related to ETIME, which you can bypass: In the  file `UTIL/second.f` append `*` to the beginning of line 24 ( that comments it out )
    ```fortran
    *        EXTERNAL           ETIME
    ```
Now we are ready to build the library with `make lib`

## yaml-cpp

The adapter has furthermore yaml-cpp as a dependency. Either install it through your OS or e.g. (adapt the version)

```bash
wget https://github.com/jbeder/yaml-cpp/archive/yaml-cpp-0.6.2.zip
unzip yaml-cpp-0.6.2.zip
cd yaml-cpp-yaml-cpp-0.6.2
mkdir build
cd build
cmake -DBUILD_SHARED_LIBS=ON ..
make
```
After building, make sure that you make yaml-cpp discoverable by setting e.g. your `LD_LIBRARY_PATH`. You don't need this for the CalculiX adapter, but you would need it e.g. for the OpenFOAM adapter.

**Note**: If you use Boost 1.67 or newer, then you also need to install yaml-cpp 0.6 or newer. Similarly, for an older Boost version, you also need an older yaml-cpp. Unfortunately, this is not related to the adapter's code.

## Calculix and the adapter 

Once the libraries are installed, you can finally install Calculix with preCICE adapter (adapt the `VERSION` in the link, see the beginning of the [adapter's README.md](https://github.com/precice/calculix-adapter/blob/master/README.md) to find out which one you need).

```bash
mkdir CalculiX
cd CalculiX 
wget http://www.dhondt.de/ccx_VERSION.src.tar.bz2
tar xvjf ccx_VERSION.src.tar.bz2 
``` 

The source code is now in `CalculiX/ccx_VERSION/src` directory 

Download and unzip the adapter (e.g. in the `CaluliX` folder)

```shell 
wget https://github.com/precice/calculix-adapter/archive/master.zip 
unzip master.zip 
cd calculix-adapter-master
``` 

Now in  the calculix-adapter-master folder edit the `Makefile` to set path to libraries (SPOOLES, CCX, ARPACK, YAML) and build with `make`. Coupled CalculiX is now in the `bin` folder under the name `ccx_preCICE`. You may move this file to a path known by your system, or add this to your `PATH` (careful when doing this!). See the [adapter's README.md](https://github.com/precice/calculix-adapter/blob/master/README.md) for details.

**Note**: The adapter overwrites parts of CalculiX and builds it. You do not need to build CalculiX separately. 
 