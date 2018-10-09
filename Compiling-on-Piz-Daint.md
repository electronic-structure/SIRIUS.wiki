## Compile with Intel
Configure the program environment
```console
module swap PrgEnv-cray PrgEnv-intel
module unload cray-libsci
module load cray-hdf5
module load cudatoolkit
module load intel
module load gcc
```
Load the EasyBuild infrastructure
```console
module load daint-gpu
module load EasyBuild-custom/cscs
```

Build necessary modules
```console
eb GSL/2.4-CrayIntel-17.08 -r
```
or load them
```console
module load GSL/2.4-CrayIntel-17.08
```