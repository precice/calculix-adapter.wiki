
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
tar xzfv https://www.caam.rice.edu/software/ARPACK/SRC/arpack96.tar.gz 
tar xzfv https://www.caam.rice.edu/software/ARPACK/SRC/patch.tar.gz 
``` 

Edit by hand `ARmake.inc` to specify build instructions 

* **Line 28**:  Change home where arpack in extracted 
* **Line 115**: Change /bin/make to make 
* **Line 120**: Change /bin/sh to sh 
* **Lines 104 - 105**: Specify your fortran compiler and compiler flags, e.g. for the gnu systems: 
```make
FC = gfortran
#FFLAGS = -O -cg89 
``` 
* *Line 35*: Modify the platform suffix for the library and remember it, since Calculix adapter makefile will depend on it ( by default it will use suffix INTEL for Linux and MAC for mac systems).

In case if you get compilation errors related to ETIME, you might to do the following: 
- In the  file UTIL/second.f append * to the beginning of line 24. ( EXTERNAL ETIME becomes comments out ) 


## Calculix and the adapter 

Once the libraries are installed can finally install Calculix with preCICE adapter.

```bash 
wget http://www.dhondt.de/ccx_2.13.src.tar.bz2
tar xvjf ccx_2.13.src.tar.bz2 
``` 

The source code now is in CalculiX/ccx_2.13/src directory 

Download and unzip the adapter 

```bash 
wget https://github.com/precice/calculix-adapter/archive/master.zip 
unzip master.zip 
``` 

Now in  the calculix-adapter-master folder edit the makefile to set path to libraries (SPOOLES, CCX, ARPACK, PRECICE_ROOT) and build with `make`
YAML) 