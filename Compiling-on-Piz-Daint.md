## Compile with Intel
Configure the program environment
```bash
module swap PrgEnv-cray PrgEnv-intel
module unload cray-libsci
module load cray-hdf5
module load cudatoolkit
module load intel
module load gcc
```

Load the EasyBuild infrastructure
```bash
module load daint-gpu
module load EasyBuild-custom/cscs
```

Pre-build necessary modules once:
```bash
eb spglib-1.10.3-CrayIntel-17.08.eb -r
eb libxc-4.2.3-CrayIntel-17.08.eb -r
eb magma-2.4.0-CrayIntel-17.08-cuda-8.0.eb -r
```
Load and unload modules:
```bash
module load GSL/2.4-CrayIntel-17.08
module load libxc/4.2.3-CrayIntel-17.08
module load magma/2.4.0-CrayIntel-17.08-cuda-8.0
module load spglib/1.10.3-CrayIntel-17.08
module unload cray-libsci/17.06.1
module unload perftools-base/6.5.1
module load CMake/3.11.4
```
Clone, configure, make and install:
```bash
git clone https://github.com/electronic-structure/SIRIUS.git
cd SIRIUS
mkdir _build
cd _build
cmake ../ -DUSE_CUDA=1 -DGPU_MODEL='P100' -DUSE_MAGMA=1 -DBUILD_TESTS=1 -DCMAKE_INSTALL_PREFIX=$HOME/local/sirius -DUSE_SCALAPACK=1 -DUSE_MKL=1
make -j 12
make install 
```
This will install SIRIUS to `$HOME/local/sirius`

Now the QE part:
```bash
git clone https://github.com/electronic-structure/q-e-sirius.git
cd q-e-sirius
git checkout qe-6.3-backports-sirius
CC=cc FC=ftn LIBS="-L$HOME/local/sirius/lib -lsirius_f -lsirius_cu -lxc -lsymspg -lgsl -lmagma_sparse -lmagma -lcufft -lcublas -L$MKLROOT/lib/intel64 -lmkl_scalapack_lp64 -lmkl_intel_lp64 -lmkl_intel_thread -lmkl_core -lmkl_blacs_intelmpi_lp64 -lpthread -lstdc++ -ldl -qopenmp" LDFLAGS=$LIBS LD_LIBS=$LIBS FFLAGS="-I$HOME/local/sirius/fortran -O3 -g" ./configure ARCH=crayxt --enable-openmp --enable-parallel --with-scalapack --disable-xml
make pw
```