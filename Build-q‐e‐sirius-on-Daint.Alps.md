We mostly follow the [CSCS guideline](https://docs.cscs.ch/software/sciapps/quantumespresso/#using-spack) for building Quantum ESPRESSO.

* Create and jump into working directory:
```bash
mkdir qe-sirius-project && cd qe-sirius-project
```
* Clone source codes:
```bash
git clone git@github.com:electronic-structure/SIRIUS.git
git clone git@github.com:electronic-structure/q-e-sirius.git
```
* Clone spack-1.0.2:
```bash
git clone --branch v1.0.2 https://github.com/spack/spack.git
```
This is a recommended version because UENV for q-e-sirius (after rebase on qe7.5) is also based on this version.
It is also recommended to keep separate versions of Spack for separate development projects to avoid any dependency conflicts. Also, don't forget to remove `~/.spack/` global config folder because it might conflict with the local environment setup. 
* Pull the UENV image on Daint.Alps login nodes (this is done only once):
```bash 
uenv image pull prgenv-gnu/25.6:v2
```
* Start the UENV and point Spack to use it as an upstream:
```bash
uenv start prgenv-gnu/25.6:v2
source ~/qe-sirius-project/spack/share/spack/setup-env.sh
export SPACK_USER_CONFIG_PATH=/user-environment/config
```
* (Optionally) check that spack is enabled:
```bash
spack find
# this should list you the available packages found in the upstream

spack compiler list
# this should give available compiler:
# -- gcc sles15-aarch64 -------------------------------------------
# [e] gcc@14.2.0 [^] gcc@14.2.0
```
* Create spack environment file `spack.yaml` that describes the specifics of how to build `qe/sirius` (substitute USERNAME with your daint username):
```yaml
# This is a Spack Environment file.
#
# It describes a set of packages to be installed, along with
# configuration settings.
spack:
  # add package specs to the `specs` list
  specs:
  - sirius@develop               build_type=Release +apps+cuda+fortran+pugixml+tests %gcc  ^openblas
    threads=openmp ^cray-mpich ^libxc@7
  - q-e-sirius@develop-ristretto build_type=Release ~scalapack +libxc hdf5=serial %gcc ^openblas
    threads=openmp ^cray-mpich
  view: true
  concretizer:
    unify: true
    reuse: true
  packages:
    perl:
      externals:
      - spec: perl@5.26.1~cpanm+opcode+open+shared+threads
        prefix: /usr
    git:
      externals:
      - spec: git@2.35.3~tcltk
        prefix: /usr
    all:
      variants: cuda_arch=90
  develop:
    q-e-sirius:
      spec: q-e-sirius@develop-ristretto
      path: /users/USERNAME/qe-sirius-project/q-e-sirius
    sirius:
      spec: sirius@develop
      path: /users/USERNAME/qe-sirius-project/SIRIUS
```
* Concretize the environment. This is done whenever `spack.yaml` changes:
```bash
  spack -e . concretize -f
```
 * Build the source codes. This is done whenever sources are modified:
```bash
spack -e . install
```
The full installation tree will be located at `./.spack-env/view` and the binaries at `./.spack-env/view/bin`. Be aware that binaries linked to UENV must have it enabled before they can be run. The robust way to avoid forgetting this is to add `--uenv=prgenv-gnu/25.6:v2` to the srun command: `srun --uenv=prgenv-gnu/25.6:v2 ... `


*** Older version of qe-sirius (before rebase on qe7.5)


* Clone spack-0.23:
```bash
git clone --branch releases/v0.23 --depth 1 https://github.com/spack/spack.git
```
This is a recommended version because UENV for q-e-sirius is also based on v0.23. 
* Pull the UENV image on Daint.Alps login nodes (this is done only once):
```bash 
uenv image pull q-e-sirius/v1.0.1:v2
```
* Start the UENV and point Spack to use it as an upstream:
```bash
uenv start q-e-sirius/v1.0.1:v2
```
* Create spack environment file `spack.yaml` that describes the specifics of how to build `qe/sirius`:
```yaml
# This is a Spack Environment file.
#
# It describes a set of packages to be installed, along with
# configuration settings.
spack:
  # add package specs to the `specs` list
  specs:
  - sirius@develop               build_type=Release +apps+cuda+fortran+pugixml+tests %gcc  ^openblas
    threads=openmp ^cray-mpich ^libxc@6.2.2
  - q-e-sirius@develop-ristretto build_type=Release ~scalapack +libxc hdf5=serial %gcc ^openblas
    threads=openmp ^cray-mpich
  view: true
  concretizer:
    unify: true
    reuse: true
  packages:
    all:
      variants: cuda_arch=90
  develop:
    q-e-sirius:
      spec: q-e-sirius@develop-ristretto
      path: /users/USERNAME/qe-sirius-project/q-e-sirius
    sirius:
      spec: sirius@develop
      path: /users/USERNAME/qe-sirius-project/SIRIUS
```
* Concretize the environment. This is done whenever `spack.yaml` changes:
```bash
  spack -e . concretize -f
```
 * Build the source codes. This is done whenever sources are modified:
```bash
spack -e . install
```
The full installation tree will be located at `./.spack-env/view` and the binaries at `./.spack-env/view/bin`. Be aware that binaries linked to UENV must have it enabled before they can be run. The robust way to avoid forgetting this is to add `--uenv=q-e-sirius/v1.0.1:v2` to the srun command: `srun --uenv=q-e-sirius/v1.0.1:v2 ... `

