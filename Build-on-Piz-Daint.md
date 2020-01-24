We use EasyBuild to compile libraries and software at CSCS. See also the [CSCS EasyBuild Documentation](https://user.cscs.ch/computing/compilation/easybuild/).

## Build with GNU programming environment
Fist, you need to build the necessary modules if you don't have them already:
```bash
module load daint-gpu
module load EasyBuild-custom/cscs

eb GSL-2.5-CrayGNU-19.10.eb -r
eb libxc-4.3.4-CrayGNU-19.10.eb -r
eb magma-2.5.2-CrayGNU-19.10-cuda-10.1-mkl.eb -r
eb spglib-1.14.1-CrayGNU-19.10.eb -r
eb SpFFT-0.9.10-CrayGNU-19.10-cuda-10.1-mkl.eb -r
```
and then configure the environment like this:
```bash
module swap PrgEnv-cray PrgEnv-gnu
module load cray-hdf5
module load cudatoolkit
module load intel

module load daint-gpu
module load EasyBuild-custom/cscs

module load GSL/2.5-CrayGNU-19.10
module load libxc/4.3.4-CrayGNU-19.10
module load magma/2.5.2-CrayGNU-19.10-cuda-10.1-mkl
module load spglib/1.14.1-CrayGNU-19.10
module load SpFFT/0.9.10-CrayGNU-19.10-cuda-10.1-mkl

module load CMake/3.14.5
module load cray-python/3.6.5.7
module unload cray-libsci
module unload cray-libsci_acc
module unload perftools-base
```
Then you can configure and build SIRIUS with the following command:
Then configure and build SIRIUS with the following command:
```bash
git clone --recursive https://github.com/electronic-structure/SIRIUS.git
mkdir SIRIUS/build
cd SIRIUS/build
cmake ../ -DUSE_CUDA=1 -DGPU_MODEL='P100' -DCMAKE_INSTALL_PREFIX=$HOME/local -DUSE_MKL=1 -DBUILD_TESTS=1 -DUSE_MAGMA=1 -DCMAKE_BUILD_TYPE=Release -DCREATE_PYTHON_MODULE=1 -DUSE_SCALAPACK=1 -DCREATE_FORTRAN_BINDINGS=1 -DSpFFT_DIR=$EBROOTSPFFT/lib/cmake/SpFFT
make -j install
```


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
eb spglib-1.10.4-CrayIntel-18.08.eb -r
eb libxc-4.2.3-CrayIntel-18.08.eb -r
eb magma-2.4.0-CrayIntel-18.08-cuda-9.1.eb -r
```
Load and unload modules:
```bash
module load GSL/2.5-CrayIntel-18.08
module load libxc/4.2.3-CrayIntel-18.08
module load magma/2.4.0-CrayIntel-18.08-cuda-9.1
module load spglib/1.10.4-CrayIntel-18.08
module unload cray-libsci
module unload perftools-base
module load CMake/3.12.0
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