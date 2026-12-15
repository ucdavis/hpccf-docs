---
title: December 2026 Maintenance Window
---

The fall 2026 maintenance window coincides with the campus data center generator test and is scheduled for the week of December 7th. HPC@UCD bring servers down on Monday, December 7th, and they will be made available for use after planned maintenance tasks are completed. During this time, Farm, Franklin, and Hive will be unavailable for use, all jobs will be stopped, and no storage will be available.

Jobs that have a runtime longer than the current time until the start of the maintenance window will not start. This exact amount of time is printed every time you log in to each of the clusters. If your job is held because of the maintenance reservation, you will see this in your `squeue` output:

`(ReqNodeNotAvail, Reserved for maintenance)`

Software to be updated:

* CernVM-FS (distributed file system for scientific modules)
* Slurm
* ZFS file system
* Linux Kernel
* NVMe drive firmware
* NFS updates
* Quobyte file system storage
* Nvidia GPU drivers
* Internal DHCPd
* FS7 storage server

Stay tuned for updated information as the date approaches.

## Software Changelog

This is a major release, deployed during the December 2026 maintenance window. The whole central
software stack has been rebuilt from scratch on Spack v1, and the module tree is now hierarchical:
a module that depends on a compiler or an MPI only appears once that compiler or MPI is loaded. The
[Module System](../software/modules.md)
documentation describes the hierarchy and has been rewritten for this release. Major changes are:

- The stack is now built with `gcc/13.5.0` (was `gcc/13.2.0`), and the MPI loaded at login is `openmpi/5.0.10` (was `openmpi/5.0.5`).
- Compiler and MPI suffixes are gone from module names. `hdf5/1.14.5%oneapi@2025.0.0` and `aspect/2.5.0+mpich-4.3.2` are now plain `hdf5/1.14.5` and `aspect/2.5.0`, and the build you get depends on the compiler and MPI you have loaded. Job scripts that load a suffixed name need to be updated.
- `module spider` searches every level of the tree, and reports what to load to reach a module that `module avail` does not list.
- A full `nvhpc` library stack has been added next to the `gcc` and oneAPI stacks.
- Several modules have new names, and a few now need a different compiler or MPI loaded first; both are listed below.

Only modules listed by `module avail` are covered here. Libraries that are installed purely as
dependencies of other software are not.

### Renamed and Relocated Modules

The following modules have new names:

| Old name  | New name                 |
| --------- | ------------------------ |
| `clang`   | `llvm`                   |
| `oneapi`  | `intel-oneapi-compilers` |
| `htseq`   | `py-htseq`               |
| `multiqc` | `py-multiqc`             |
| `quast`   | `py-quast`               |

The following modules are no longer visible at login, because they need a compiler or MPI other
than the defaults. Run the command in the second column first:

| Module                             | Run first                                    |
| ---------------------------------- | -------------------------------------------- |
| `abyss/2.3.10`                     | `module switch openmpi openmpi/4.1.8`        |
| `aspect/2.5.0` (the `mpich` build) | `module switch openmpi mpich`                |
| `bwa-mem2/2.3`                     | `module load intel-oneapi-compilers-classic` |
| `gromacs/2023.4`, `gromacs/2026.3` | `module switch openmpi mpich`                |
| `megahit/1.2.9`                    | `module load gcc/7.5.0`                      |

### Removed Software

The following software has been removed entirely:

- `alphafold/2.3.2`: removed in favor of the AlphaFold 3 Apptainer distribution.
- `apptainer/latest`: only the module is gone. The `apptainer` command is provided by the operating system and does not need a module.

The following no longer have modules of their own. A build of each is still installed as a
dependency of other software and can be loaded by name, for example `module load ffmpeg`, but its
version is not fixed and can change without notice:

- `bzip2/1.0.8`
- `ffmpeg/7.0.2`
- `gmap-gsnap/2018-07-04`, `gmap-gsnap/2023-07-20`
- `libsvm/323`
- `openssl/1.0.2u`, `openssl/1.1.1w`, `openssl/3.0.15`, `openssl/3.1.7`, `openssl/3.2.3`, `openssl/3.4.0`

The following versions have been removed in favor of newer ones:

| Removed                                                       | Available now                                                                                           |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `aocc/3.2.0`                                                  | `aocc/4.2.0`, `aocc/5.0.0`                                                                              |
| `awscli/1.29.41`                                              | `awscli/1.45.40`                                                                                        |
| `awscli-v2/2.15.53`                                           | `awscli-v2/2.35.16`                                                                                     |
| `bwa-mem2/2.2.1`                                              | `bwa-mem2/2.3`                                                                                          |
| `clang/19.1.3`                                                | `llvm/14.0.6`, `llvm/16.0.6`, `llvm/19.1.7`, `llvm/23.1.2`                                              |
| `cmake/3.3.1`, `cmake/3.10.3`, `cmake/3.16.9`, `cmake/3.28.1` | `cmake/3.31.12`, `cmake/4.4.4`                                                                          |
| `code-server/4.12.0`                                          | `code-server/4.96.4`                                                                                    |
| `coverm/0.6.1`                                                | `coverm/0.8.0`                                                                                          |
| `dotnet-core-sdk/8.0.4`                                       | `dotnet-core-sdk/8.0.17`                                                                                |
| `gcc/13.2.0`                                                  | `gcc/7.5.0`, `gcc/9.5.0`, `gcc/11.4.0`, `gcc/13.5.0`, `gcc/15.3.0`                                      |
| `ghostscript/10.03.1`                                         | `ghostscript/10.06.0`                                                                                   |
| `gromacs/2022.3`                                              | `gromacs/2023.4`, `gromacs/2026.3`                                                                      |
| `hypre/2.31.0`                                                | `hypre/3.2.0`                                                                                           |
| `interproscan/5.63-95.0`                                      | `interproscan/5.78-109.0`                                                                               |
| `lammps/20240829.1`                                           | `lammps/20260704`                                                                                       |
| `m4/1.4.19`                                                   | `m4/1.4.21`                                                                                             |
| `nlopt/2.7.0`                                                 | `nlopt/2.9.1`                                                                                           |
| `nvhpc/22.9`, `nvhpc/24.1`, `nvhpc/24.9`                      | `nvhpc/23.11`, `nvhpc/25.9`                                                                             |
| `oneapi/2025.0.0`                                             | `intel-oneapi-compilers/2023.2.4`, `intel-oneapi-compilers/2024.0.2`, `intel-oneapi-compilers/2025.2.1` |
| `openmpi/4.1.5`, `openmpi/4.1.7`, `openmpi/5.0.5`             | `openmpi/4.1.8`, `openmpi/5.0.10`                                                                       |
| `paraview/5.11.2`                                             | `paraview/6.2.0`                                                                                        |
| `perl/5.40.0`                                                 | `perl/5.42.2`                                                                                           |
| `plink/1.9-beta7.1`                                           | `plink/1.07`, `plink/1.9.2`                                                                             |
| `pmix/5.0.3`                                                  | `pmix/4.2.9`, `pmix/5.0.10`                                                                             |
| `python/3.11.9`                                               | `python/3.14.5`                                                                                         |
| `quantum-espresso/7.4`                                        | `quantum-espresso/7.6`                                                                                  |
| `racon/1.4.3`                                                 | `racon/1.5.0`                                                                                           |
| `relion/5.0.0`                                                | `relion/4.0.1`, `relion/5.1.1`, `relion/5.1.1+cuda`                                                     |
| `root/6.24.08`                                                | `root/6.40.04`                                                                                          |
| `slurm/25-11-1-1`, `slurm/26-05-1-1`, `slurm/26-05-4-1`       | `slurm/26-11-0-1`                                                                                       |
| `tcl/8.6.12`                                                  | `tcl/8.6.17`                                                                                            |
| `trilinos/15.0.0`                                             | `trilinos/17.2.1`                                                                                       |
| `ucx/1.17.0`                                                  | `ucx/1.22.0`                                                                                            |
| `xerces-c/3.2.4`                                              | `xerces-c/3.3.0`                                                                                        |
| `yq/4.44.3`                                                   | `yq/4.53.3`                                                                                             |

The oneAPI build of `imagemagick/7.1.1-39` has also been removed. The `gcc` build remains, and is
visible whichever compiler is loaded.

### Software Available with New Compilers

The following compiler modules are new:

- `gcc/13.5.0`, `gcc/15.3.0`
- `intel-oneapi-compilers/2025.2.1`
- `intel-oneapi-compilers-classic/2021.10.0`, the classic `icc`, `icpc` and `ifort` compilers
- `llvm/19.1.7`, `llvm/23.1.2`
- `nvhpc/23.11`, `nvhpc/25.9`

Library stacks are built for three of them: `gcc/13.5.0`, `intel-oneapi-compilers/2025.2.1`, and
`nvhpc/25.9`. The `nvhpc` stack is new; the old tree had only `openmpi` for NVHPC. The oneAPI stack
replaces the one that was built with `oneapi/2025.0.0`. To use a stack, load its compiler and then
run `module switch openmpi` to get the matching MPI, as described under
[Switching Compilers and MPIs](../software/modules.md#switching-compilers-and-mpis).

The following libraries are available with all three compilers:

- `boost/1.84.0`
- `cgal/5.4.1`
- `eigen/3.4.0`
- `gmp/6.2.1`
- `gsl/2.7.1`
- `hwloc/2.11.1`
- `intel-oneapi-mkl/2022.2.1`, `intel-oneapi-mkl/2023.2.0`, `intel-oneapi-mkl/2024.0.0`, `intel-oneapi-mkl/2026.1.0`
- `intel-oneapi-tbb/2021.11.0`
- `libevent/2.1.12`
- `libszip/2.1.1`
- `libxc/6.1.0`
- `mpfr/4.2.0`
- `mpich/4.3.2`
- `netlib-lapack/3.11.0`
- `netlib-xblas/1.0.248`
- `nlohmann-json/3.11.2`
- `nlopt/2.9.1`
- `ntirpc/3.2`
- `openblas/0.3.23`, `openblas/0.3.34`
- `openmpi/4.1.8`, `openmpi/5.0.10`
- `pmix/4.2.9`, `pmix/5.0.10`
- `spglib/2.0.2`
- `ucx/1.22.0`
- `voropp/0.4.6`
- `xerces-c/3.3.0`
- `yaml-cpp/0.8.0`, `yaml-cpp/0.9.0`
- `zlib/1.2.13`

The following are also available with all three, and need the compiler's `openmpi/5.0.10` loaded as well:

- `amdfftw/4.2`, `amdfftw/5.3`
- `fftw/3.3.10`
- `h5cpp/1.10.4-6`
- `h5z-zfp/1.1.1`
- `hdf5/1.14.3`, `hdf5/1.14.5`, `hdf5/2.2.0`
- `netcdf-c/4.9.2`
- `netcdf-cxx4/4.3.1`
- `netcdf-fortran/4.6.0`
- `plumed/2.8.2`

The following are new to the oneAPI stack:

- `ctffind/4.1.14`
- `h5z-zfp/1.1.1`
- `mpich/4.3.2`
- `relion/5.1.1`, `relion/5.1.1+cuda`: AVX-512 builds that only run on newer CPUs. See the
  [Cryo-EM](../software/cryoem.md#module-variants)
  documentation before using them.
- `unblur/1.0.2`

### New Versions of Existing Software

New compiler versions are listed in the previous section. The following versions have been added
for software that was already installed:

- `amdfftw/5.3`
- `awscli/1.45.40`
- `awscli-v2/2.35.16`
- `bwa-mem2/2.3`
- `cmake/3.31.12`, `cmake/4.4.4`
- `code-server/4.96.4`
- `coverm/0.8.0`
- `cuda/13.0.2`
- `dashing/1.0.3`
- `dotnet-core-sdk/8.0.17`
- `freebayes/1.3.9`
- `ghostscript/10.06.0`
- `go/1.27.1`
- `gromacs/2026.3`
- `hdf5/2.2.0`
- `hypre/3.2.0`
- `intel-oneapi-mkl/2026.1.0`
- `julia/1.13.4`
- `lammps/20260704`
- `m4/1.4.21`
- `nlopt/2.9.1`
- `openblas/0.3.34`
- `openjdk/25.0.2_10`
- `openmpi/4.1.8`, `openmpi/5.0.10`
- `parallel/20260922`
- `paraview/6.2.0`
- `perl/5.42.2`
- `plink/1.9.2`
- `pmix/5.0.10`
- `pythia8/8.317`
- `python/3.14.5`
- `quantum-espresso/7.6`
- `racon/1.5.0`
- `relion/5.1.1`, `relion/5.1.1+cuda`
- `root/6.40.04`
- `rust/1.100.1`
- `slurm/26-11-0-1`
- `tcl/8.6.17`
- `trilinos/17.2.1`
- `ucx/1.22.0`
- `xerces-c/3.3.0`
- `yaml-cpp/0.9.0`
- `yq/4.53.3`

### New Software

The following software is entirely new:

- `cplex/12.8.0`
- `deml/1.1.4`
- `doxygen/1.9.8`
- `gdl/1.1.1`
- `genie/3.6.2`
- `homer/4.11.1`
- `kaiju/1.6.2`
- `krakenuniq/1.0.4`
- `maker/3.01.04`
- `mash/2.3`
- `masurca/4.1.0`
- `metabat/2.15`
- `mothur/1.48.0`
- `motioncor2/1.5.0`, `motioncor2/1.6.4`
- `mummer4/4.0.0rc1`
- `ncbi-toolkit/26_0_1`
- `octopus/16.2`
- `py-metaphlan/4.2.4`
- `satsuma2/2021-03-04`
- `shoremap/3.6`
- `slim/4.0.1`
- `tophat/2.1.2`
- `trinity/2.15.1.FULL`
- `unblur/1.0.2`
- `usearch/11.0.667`

The following were previously installed only as dependencies, and now have modules of their own:

- `cp2k/2024.1`, `cp2k/2026.2`
- `dealii/9.7.1`
- `patchelf/0.17.2`

The following Perl modules are also new:

- `perl-archive-zip/1.68`
- `perl-bio-db-hts/3.01`
- `perl-bio-eutilities/1.77`
- `perl-bio-searchio-hmmer/1.7.3`
- `perl-clone/0.46`
- `perl-config-general/2.65`
- `perl-datetime/1.65`
- `perl-dbd-sqlite/1.74`
- `perl-dbi/1.645`
- `perl-file-copy-recursive/0.45`
- `perl-file-slurp/9999.32`
- `perl-file-which/1.27`
- `perl-gd/2.81`
- `perl-gdgraph/1.4308`
- `perl-graph/0.9704`
- `perl-io-socket-ssl/2.089`
- `perl-ipc-run/20231003.0`
- `perl-json/4.10`
- `perl-json-xs/4.03`
- `perl-list-moreutils/0.430`
- `perl-lwp-protocol-https/6.14`
- `perl-math-cdf/0.1`
- `perl-mce/1.889`
- `perl-module-build/0.4234`
- `perl-path-tiny/0.146`
- `perl-set-intervaltree/0.10`
- `perl-set-intspan/1.19`
- `perl-sort-naturally/1.03`
- `perl-statistics-descriptive/3.0800`
- `perl-svg/2.87`
- `perl-template-toolkit/3.101`
- `perl-term-readline-gnu/1.46`
- `perl-text-csv/2.04`
- `perl-try-tiny/0.31`
- `perl-uri/5.08`
- `perl-xml-libxml/2.0210`
- `perl-xml-simple/2.25`
- `perl-xml-twig/3.52`
- `perl-yaml/1.30`
- `perl-yaml-libyaml/0.89`
