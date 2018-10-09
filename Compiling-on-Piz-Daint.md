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
eb libxc-4.2.3-CrayIntel-17.08.eb -r
eb magma-2.4.0-CrayIntel-17.08-cuda-8.0.eb -r
```
Load and unload modules:
```console
module load GSL/2.4-CrayIntel-17.08
module load libxc/4.2.3-CrayIntel-17.08
module load magma/2.4.0-CrayIntel-17.08-cuda-8.0
module load spglib/1.10.3-CrayIntel-17.08
module unload cray-libsci/17.06.1
module unload perftools-base/6.5.1
```