---
title: Module System
summary: An overview of the software module system and how to use it.
---

# Module System

## Intro

High performance compute clusters usually have a variety of software with sometimes conflicting dependencies. Software
packages may need to make modifications to the user environment, or the same software may
be compiled multiple times to run efficiently on differing hardware within the cluster. To support these use cases,
software is managed with a module system that prepares the user environment to access specific software on load and
returns the environment to its former state when unloaded. A _module_ is the bit of code that enacts and tracks these
changes to the user environment, and the module _system_ is software that runs these modules and the collection of
modules it is aware of. Most often, a module is associated with a specific software package at a specific version, but
they can also be used to make more general changes to a user environment; for example, a module could load a set of
configurations for the [BASH](https://www.gnu.org/software/bash/) shell that set color themes.

The two most commonly deployed module systems are [environment modules](https://modules.readthedocs.io/en/latest/) (or
`envmod`) and [lmod](https://lmod.readthedocs.io/en/latest/index.html). All HPC@UCD clusters currently use `envmod`.

## The Module Hierarchy

Compiled software is tied to the compiler and the MPI library it was built with. An `hdf5` built with the Intel
compilers cannot be swapped for one built with GCC, and a program linked against one MPI will not run correctly with
another. To keep these from being mixed by accident, our modules are arranged in a **hierarchy** with three levels:

| Level        | Available                       | What it holds                                                                                        |
| ------------ | ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Core**     | Always                          | Software built with the default compiler, GCC 13.5.0, along with the compiler and MPI modules themselves |
| **Compiler** | After loading a compiler module | Libraries built with that compiler, such as `openblas`, `boost`, and `gsl`                           |
| **MPI**      | After loading an MPI module     | Software built with the loaded compiler _and_ that MPI, such as `hdf5`, `fftw`, and `relion`         |

Each compiler and MPI module adds a directory of modules to the search path when it is loaded, and takes it away again
when it is unloaded. This means the list of modules you can load **changes with the compiler and MPI you have loaded**.

When you log in, the `slurm` and `openmpi` modules are loaded for you. This puts you in Core, plus the MPI level for GCC
and the default `openmpi`, which covers most of the software we provide. The other compilers with their own levels are
the Intel oneAPI compilers (`intel-oneapi-compilers`) and the NVIDIA HPC compilers (`nvhpc`), and `mpich` is available
as an alternative MPI.

There are two practical consequences:

-   [`module avail`](modules.md#module-avail) only shows what can be loaded _right now_. To search every level of the
    hierarchy, use [`module spider`](modules.md#module-spider).
-   To use software built with a different compiler or MPI, you first swap to that compiler or MPI. This is covered in
    [Switching Compilers and MPIs](modules.md#switching-compilers-and-mpis).

Modules for [conda](conda.md) environments and for licensed software like `matlab` sit outside the hierarchy, and are
always available.

## Usage

The `module` command is the entry point for users to manage modules in their environment. All module operations will be
of the form `module [SUBCOMMAND]`. Usage information is available on the cluster by running `module --help`.

The basic commands are: `module load [MODULENAME]` to load a module into your environment; `module unload [MODULENAME]`
to remove that module; `module avail` to see modules available for loading; `module spider` to search all the modules
in the hierarchy; and `module list` to see which modules are currently loaded. We will go over these commands, and some
additional commands, in the following sections.

### Listing

#### `module avail`

Lists the modules **currently available** to load on the system. The following is some example output, shortened
considerably:

```console
$ module avail
- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/openmpi/5.0.10-6yujp7e/Core -
amber/26                 maker/3.01.04
amber/26+cuda(default)   netcdf-c/4.9.2(default)
amdfftw/4.2              netcdf-cxx4/4.3.1(default)
amdfftw/5.3(default)     netcdf-fortran/4.6.0(default)
aspect/2.5.0(default)    octopus/16.2(default)
...

---------- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core ----------
angsd/0.935(default)                      mpfr/4.2.0(default)
aocc/4.2.0                                mpich/4.3.2(default)
aocc/5.0.0                                mummer/3.23(default)
aragorn/1.2.41(default)                   mummer4/4.0.0rc1(default)
aria2/1.37.0(default)                     muscle/3.8.1551(default)
...
cuda/13.0.2(default) <aL>                 perl-file-which/1.27
...
gcc/13.5.0(default)                       phydrus-fortran/0.2.0(default)
...

----------------- /cvmfs/hpc.ucdavis.edu/sw/conda/modulefiles ------------------
conda/admixture/1.3.0      conda/pandoc/3.9
conda/afni/25.0.00         conda/pathoscope/2.0.7
...

-------------------- /cvmfs/hpc.ucdavis.edu/sw/modulefiles ---------------------
cadence/2025.2  fsl/6.0.7  matlab/r2024a  phenix/2.0-5936

Key:
(symbolic-version)  <module-tag>  <L>=loaded  <aL>=auto-loaded
```

Each entry corresponds to software available for [load](modules.md#loading-and-unloading). The entries are grouped by
the directory they come from, and those directories are the levels of the [hierarchy](modules.md#the-module-hierarchy):
here, the first block is the MPI level for the default `openmpi`, and the second is Core. A version marked `(default)`
is the one you get if you do not ask for a version. Modules that are currently loaded are tagged with `<L>`, or with
`<aL>` if they were loaded automatically because another module requires them.

You can narrow the list by giving a name:

```console
$ module avail openmpi
---------- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core ----------
openmpi/4.1.8  openmpi/5.0.10(default) <L>

Key:
(symbolic-version)  <module-tag>  <L>=loaded
```

#### `module list`

Lists the modules **currently loaded** in the user environment. By default, the output should be similar to:

```console
$ module list
Currently Loaded Modulefiles:
 1) slurm/26-11-0-1(default)    3) openmpi/5.0.10(default)
 2) cuda/13.0.2(default) <aL>

Key:
(symbolic-version)  <module-tag>  <aL>=auto-loaded
```

Here, `cuda` was loaded automatically, because our `openmpi` is built with GPU support and requires it. Additional
modules will be added or removed as you load and unload them.

### Loading and Unloading

#### `module load`

This **loads** the requested module into the active environment. Loading a module can edit environment variables, such
as prepending directories to `$PATH` so that the executables within can be run, set and unset new or existing
environment variables, define shell functions, and generally, modify your user environment arbitrarily. The
modifications it makes are tracked, so that when the module is eventually unloaded, any changes can be returned to their
former state.

Let's load a module.

```console
$ module load bwa/0.7.17
Loading bwa/0.7.17
```

Now, you have access to the `bwa` executable. If you try to run `bwa mem`, you'll get its help output. This also sets
the appropriate variables so that you can now run `man bwa` to view its manpage.

Some modules require others. These requirements are loaded for you, and reported:

```console
$ module load samtools
Loading perl/5.42.2 <aL>

Loading samtools/1.19.2
  Loading requirement: perl/5.42.2
```

Note that some modules have multiple versions. Running `module load [MODULENAME]` without specifying a version will load
the version marked `(default)`, or the latest version if no default has been specified.

Some software also has more than one build of the same version. Builds with GPU support carry a `+cuda` suffix: for
example, `relion/5.1.1` is the CPU build of [Relion](cryoem.md#relion), and `relion/5.1.1+cuda` is the GPU build. The
suffix is part of the name, so `module load relion/5.1.1` and `module load relion/5.1.1+cuda` load different software.

If the module you ask for is not in the levels of the hierarchy that are currently active, the load will fail:

```console
$ module load gromacs
ERROR: Unable to locate a modulefile for 'gromacs'
```

This does not necessarily mean the software is missing; it may have been built with a compiler or MPI other than the
ones you have loaded. Use [`module spider`](modules.md#module-spider) to find out.

The modules are all configured to set a `$NAME_ROOT` variable that points to the installation prefix. This will
correspond to the name of the module, minus the version. For example:

```console
$ echo $BWA_ROOT
/cvmfs/hpc.ucdavis.edu/sw/spack-blue/root/linux-x86_64_v3/bwa-0.7.17-6jpso722ciygk2z37onjhjzf3gu2cu7i
```

Usually, this will be a very long pathname, as most software on the cluster is managed via the
[spack](https://spack.readthedocs.io/en/latest/) build system. This would be most useful if you're
[developing software](developing.md) on the cluster.

#### `module unload`

As one might expect, `module unload` removes a loaded module from your environment. Any changes made by the module are
undone and your environment is restored to its state prior to loading the module. Requirements that were loaded
automatically, and that nothing else needs, are removed along with it:

```console
$ module unload samtools
Unloading perl/5.42.2 <aL>

Unloading samtools/1.19.2
  Unloading useless requirement: perl/5.42.2
```

### Searching and Metadata

#### `module spider`

`module spider` searches **every level of the hierarchy**, whether or not you can load from it at the moment. This is
the command to reach for when `module avail` does not show what you are looking for. With no arguments, it lists every
module there is; more often, you will give it a name:

```console
$ module spider gromacs
- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/mpich/4.3.2-4l3djz5/Core (via mpich/4.3.2) -
gromacs/2023.4  gromacs/2026.3(default)

Key:
(symbolic-version)
```

The `(via ...)` note at the end of each heading tells you **which modules must be loaded first** for that group to
become available. Here, `gromacs` was built with `mpich`, so `mpich/4.3.2` needs to be loaded in place of the default
`openmpi`. A heading with no `(via ...)` note is in Core, or is one of the directories outside the hierarchy.

When a module has been built with several compilers, you will see one group for each:

```console
$ module spider relion
- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/openmpi/5.0.10-6yujp7e/Core (via openmpi/5.0.10) -
relion/4.0.1  relion/5.1.1  relion/5.1.1+cuda(default)

- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/openmpi/5.0.10-rdti7bp/intel-oneapi-compilers/2025.2.1 (via intel-oneapi-compilers/2025.2.1 > openmpi/5.0.10) -
relion/5.1.1  relion/5.1.1+cuda(default)

Key:
(symbolic-version)
```

A `>` in the note separates modules that must be loaded **in order**. The second group above needs
`intel-oneapi-compilers/2025.2.1` loaded first, and then the `openmpi/5.0.10` that was built with that compiler. The
first group needs only the default `openmpi/5.0.10`, which you already have loaded when you log in. How to move between
these is described in [Switching Compilers and MPIs](modules.md#switching-compilers-and-mpis).

By default, the search matches names that start with what you typed. Add `-C` to match anywhere in the name:

```console
$ module spider -C mkl
---------- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core ----------
intel-oneapi-mkl/2022.2.1  intel-oneapi-mkl/2024.0.0
intel-oneapi-mkl/2023.2.0  intel-oneapi-mkl/2026.1.0(default)

- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/nvhpc/25.9 (via nvhpc/25.9) -
intel-oneapi-mkl/2022.2.1  intel-oneapi-mkl/2024.0.0
intel-oneapi-mkl/2023.2.0  intel-oneapi-mkl/2026.1.0(default)

- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/intel-oneapi-compilers/2025.2.1 (via intel-oneapi-compilers/2025.2.1) -
intel-oneapi-mkl/2022.2.1  intel-oneapi-mkl/2024.0.0
intel-oneapi-mkl/2023.2.0  intel-oneapi-mkl/2026.1.0(default)

Key:
(symbolic-version)
```

!!! note

    When you search by name with `module spider` or `module avail`, you may see versions that end in a short string of
    letters and numbers, like `fftw/3.3.11-fgolpmy`. These are builds that exist only as requirements of other modules.
    They are left out of the full listings, and you should prefer the versions without the suffix.

#### `module whatis`

This command prints a description of the module, if such a description is available. For example:

```console
$ module whatis gsl/2.7.1
---------- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core ----------
           gsl/2.7.1: The GNU Scientific Library (GSL) is a numerical library for C and C++ programmers. It is free software under the GNU General Public License. The library provides a wide range of mathematical routines such as random number generators, special functions and least-squares fitting. There are over 1000 functions in total with an extensive test suite.
```

#### `module show`

`module show` will list all the changes a module would make to the environment.

```console
$ module show gcc/13.5.0
-------------------------------------------------------------------
/cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core/gcc/13.5.0:

module-whatis	{The GNU Compiler Collection includes front ends for C, C++, Objective-C, Fortran, Ada, and Go, as well as libraries for these languages. }
family		compiler
prepend-path	MODULEPATH /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core
conflict	gcc
prepend-path	-d : LD_LIBRARY_PATH /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/lib64
...
prepend-path	-d : PATH /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/bin
...
setenv		CC /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/bin/gcc
setenv		CXX /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/bin/g++
setenv		FC /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/bin/gfortran
setenv		F77 /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0/bin/gfortran
setenv		GCC_ROOT /cvmfs/hpc.ucdavis.edu/sw/spack-prod/env/compilers/view/gcc-13.5.0
...
```

This is particularly useful for developing with libraries where you might be interested in variables relevant to your
build system. It also shows the hierarchy at work: the `prepend-path MODULEPATH` line is the compiler module adding its
level to the module search path.

#### `module search`

The `module search` command allows you to search the names and whatis information for every module that is currently
available. The result will be a list of matching modules and their descriptions:

```console
$ module search aligner
---------- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/Core ----------
         bbmap/39.01: Short read aligner for DNA and RNA-seq data.
        bowtie/1.3.1: Bowtie is an ultrafast, memory-efficient short read aligner for short DNA sequences (reads) from next-gen sequencers.
          bwa/0.7.17: Burrow-Wheeler Aligner for pairwise alignment between DNA sequences.
       diamond/2.1.7: DIAMOND is a sequence aligner for protein and translated DNA searches, designed for high performance analysis of big sequence data.
        star/2.7.11a: STAR is an ultrafast universal RNA-seq aligner.
```

### Switching Compilers and MPIs

Because of the [hierarchy](modules.md#the-module-hierarchy), using software built with a different compiler or MPI
takes two steps: first swap to that compiler or MPI, and then load the software. The command that does the swapping is
`module switch`.

#### `module switch`

`module switch [OLD] [NEW]` unloads one module and loads another in its place, in a single step. For example, to
replace the default `openmpi` with `mpich`:

```console
$ module switch openmpi mpich
Unloading openmpi/5.0.10
Loading mpich/4.3.2
Unloading cuda/13.0.2 <aL>

Switching from openmpi/5.0.10 to mpich/4.3.2
  Unloading useless requirement: cuda/13.0.2
```

If only one name is given, the loaded module of that name is unloaded, and the name is then loaded again from scratch.
As the level for the current compiler is searched first, this picks up **the build that belongs to that compiler**. We
will make use of this below.

#### Changing the compiler

Let's say we want to use the build of `hdf5` made with the Intel oneAPI compilers. First, we load the compiler:

```console
$ module load intel-oneapi-compilers
Loading intel-oneapi-compilers/2025.2.1
```

This makes the Intel compiler level available. **It does not change the MPI.** The `openmpi` that was loaded when you
logged in is still the one built with GCC, which we can confirm by asking its compiler wrapper what it runs:

```console
$ module list
Currently Loaded Modulefiles:
 1) slurm/26-11-0-1(default)    3) openmpi/5.0.10(default)
 2) cuda/13.0.2(default) <aL>   4) intel-oneapi-compilers/2025.2.1

Key:
(symbolic-version)  <module-tag>  <aL>=auto-loaded

$ mpicc --version
gcc (Spack GCC) 13.5.0
```

To get the `openmpi` that belongs to the new compiler, switch it:

```console
$ module switch openmpi
Unloading openmpi/5.0.10
Loading openmpi/5.0.10
Switching from openmpi/5.0.10 to openmpi/5.0.10
```

The version number is the same, but this is a different build:

```console
$ mpicc --version
Intel(R) oneAPI DPC++/C++ Compiler 2025.2.1 (2025.2.0.20250806)
```

The MPI level for the Intel compilers is now active, and it is the first place `module load` will look:

```console
$ module avail hdf5
- /cvmfs/hpc.ucdavis.edu/sw/spack-prod/modulefiles/main/openmpi/5.0.10-rdti7bp/intel-oneapi-compilers/2025.2.1 -
hdf5/1.14.3  hdf5/1.14.6-dy3gaff  hdf5/1.14.6-tc4s3h6
hdf5/1.14.5  hdf5/1.14.6-q3ba2ky  hdf5/2.2.0
...

$ module load hdf5
Loading hdf5/2.2.0
```

!!! danger

    **Always run `module switch openmpi` after changing compilers.** If you skip it, the GCC build of `openmpi` stays
    loaded along with its level of the hierarchy, and `module load hdf5` will quietly give you the GCC build of `hdf5`
    instead of the one for your compiler. No error is reported, and the result is a mix of compilers that will fail
    in ways that are hard to diagnose. Running the switch when the correct `openmpi` is already loaded does no harm.

Once the `openmpi` for your compiler is loaded, moving to another compiler with `module switch` takes care of the MPI
for you. Here, we go from the Intel compilers to the NVIDIA compilers, and `openmpi` is reloaded from the new
compiler's level:

```console
$ module switch intel-oneapi-compilers nvhpc
Unloading openmpi/5.0.10
Unloading intel-oneapi-compilers/2025.2.1
Loading nvhpc/25.9
Loading openmpi/5.0.10

Switching from intel-oneapi-compilers/2025.2.1 to nvhpc/25.9
  Unloading dependent: openmpi/5.0.10
  Reloading dependent: openmpi/5.0.10
```

The same works for getting back to where you started. Switching to `gcc` returns you to the default compiler and its
`openmpi`:

```console
$ module switch nvhpc gcc
Unloading openmpi/5.0.10
Unloading nvhpc/25.9
Loading gcc/13.5.0
Loading openmpi/5.0.10

Switching from nvhpc/25.9 to gcc/13.5.0
  Unloading dependent: openmpi/5.0.10
  Reloading dependent: openmpi/5.0.10
```

Only one compiler module can be loaded at a time. If you `module load` a second compiler, the first is unloaded.

!!! note

    If you `module unload` a compiler instead of switching it, the `openmpi` built with that compiler is unloaded with
    it, and you are left with no MPI at all. Run `module load openmpi` to get the default back.

#### Changing the MPI

Swapping the MPI works the same way, with `module switch`. We saw the swap to `mpich` above; after it, the software
built with `mpich` is available:

```console
$ module switch openmpi mpich
...
$ module load gromacs
Loading gromacs/2026.3
```

You can also swap between versions of the same MPI, with `module switch openmpi openmpi/4.1.8`. To get back to the
default, run `module switch mpich openmpi`.

When both a compiler and an MPI need to change, **change the compiler first, and then the MPI**, as that is the order
of the levels in the hierarchy. This is also the order given by the `(via ...)` notes of
[`module spider`](modules.md#module-spider).

!!! note

    These commands work the same way in a [job script](../scheduler/jobscripts.md). Put the same sequence of
    `module load` and `module switch` commands you would use at the terminal ahead of the commands that run your
    software.
