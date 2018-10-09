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

Pre-build necessary modules once:
```console
eb spglib-1.10.3-CrayIntel-17.08.eb -r
eb  libxc-4.2.3-CrayIntel-17.08.eb -r
eb magma-2.4.0-CrayIntel-17.08-cuda-8.0.eb -r
```
Load modules:
```console
module load GSL/2.4-CrayIntel-17.08
```