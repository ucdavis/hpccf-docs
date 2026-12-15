# :material-microscope: :material-dna: Cryo-EM Software Stack

## Relion

Our central software stack has multiple CPU and GPU optimized builds of the
[Relion](https://relion.readthedocs.io/en/release-5.0/index.html) cryo-EM structural determination package. Relion jobs
are submitted for batch processing on the cluster nodes via Slurm. Each Relion module exports the necessary
configurations to pre-fill job submission and dependency information in the GUI, and we have defined additional GUI
fields to further configure Slurm parameters.

Your first step is deciding which Relion module you should use. We recommend version **5.1.1**, as it is the
currently-supported stable release. There are two builds of this version that you can load right after logging in:
`relion/5.1.1+cuda`, the GPU build, and `relion/5.1.1`, the CPU optimized build. The GPU build is the default, so it is
the one you get from a plain `module load relion`. We also keep `relion/4.0.1`, a CPU optimized build of the previous
major version, for projects that were started with Relion 4. More information about these modules, and about the
additional builds for newer processors, is available in the [Module Variants](cryoem.md#module-variants) section. In
general, you should use the `+cuda` module if you have access to a GPU node, and the CPU module for multi-node CPU only
jobs.

If you are completely unfamiliar with Relion, you should start with the
[tutorial](https://relion.readthedocs.io/en/release-5.0/SPA_tutorial/index.html).

!!! note

    Because Relion is GUI driven, you need a graphical session on the cluster: either an Open OnDemand desktop, or
    `ssh` with X11 forwarding enabled. Both are described below.

### Launching Relion

#### OnDemand Desktop

Relion has a graphical user interface (GUI), and so must be launched in a graphical environment.
Our recommended approach is to use an [Open OnDemand](ondemand.md) desktop session.
You should select the Desktop session for your cluster and request a relatively minimal instance (say, a single core and 8GB of RAM) with a long runtime to serve as the host.
Then, open the terminal application, load a Relion module, move to your project directory, and launch.

#### X11 Forwarding

Instructions for enabling X11 forwarding can be found in the [Access](../general/access.md#x11-forwarding) section.
Once connected, make sure you have loaded one of the Relion modules:

```console
$ module load relion
Loading relion/5.1.1+cuda

$ module list relion
Currently Loaded Matching Modulefiles:
 1) relion/5.1.1+cuda(default)

Key:
(symbolic-version)
```

Change your working directory to your Relion project directory and type `relion`. The Relion GUI should then pop up
locally. There will be a bit of latency when using it, especially if you are off campus. You may be able to reduce
latency by [enabling SSH compression](../general/access.md#x11-forwarding).

<figure markdown>
  ![The Relion start screen.](../img/relion_start_gui.png)
  <figcaption>The relion start screen.</figcaption>
</figure>

### Dependency Configuration

The paths to software that different Relion jobs use will be _automatically filled in_. Editing these paths, unless you
really, _really_ know what you are doing, is **not** recommended and will likely result in problems, as some of these
dependencies are compiled to match their Relion build.

<figure markdown>
  ![dependent program.](../img/relion_dep_gui.png)
  <figcaption>Pre-filled dependent program path.</figcaption>
</figure>

The Python-based tools that come with Relion 5, such as Blush, ModelAngelo, DynaMight, and its Topaz and class ranking
wrappers, run from a conda environment that we built for this Relion version. Relion finds it on its own; you do not
need to load a conda module for them.

!!! danger

    **Do not load the `motioncor2` or `gctf` modules alongside Relion.** Relion already knows where these programs are.
    Their modules need older versions of CUDA than the one Relion is built with, so loading one of them **unloads
    Relion and its MPI**.

!!! danger

    If you plan to switch between Relion modules within the same project, **you must [use the procedure described in the section on switching](cryoem.md#switching-between-relion-modules)**. Failure to do so **will** result in execution errors.

### Slurm Configuration

Our Relion deployment has additional fields in the **Running** tabs. These new fields are:

-   **Email**: The email to which Slurm will send job status updates. Fills the `--mail-user` `sbatch`/`srun` parameter.
    It is pre-filled with the address on your cluster account.
-   **Memory per CPU (MB)**: Fills the Slurm `--mem-per-cpu` parameter. Total RAM use of a job will be _(Number of MPI
    procs)_ \* _(Number of Threads)_ \* _(Memory per CPU)_, when the **Number of Threads** field is available; otherwise
    it will be _(Number of MPI procs)_ \* _(Memory per CPU)_.
-   **Job time**: Fills Slurm's `--time` parameter.
-   **Account**: The Slurm account the job runs under, filling the `--account` parameter. This field starts out empty,
    and you need to fill it in. The [**Accounts**](../scheduler/resources.md#accounts) section shows how to list the
    accounts and partitions you have access to.
-   **GPU resources**: Only available in the `+cuda` modules. Number (and optionally type) of GPUs to request for this
    job. If only an integer is supplied, will request any GPU. If `TYPE:NUM` is supplied (example: `a4000:4`), specific
    models of GPU will be requested. See the [**Resources**](../scheduler/resources.md) section for more information
    on available GPU types.

The default GUI fields serve their original purposes:

-   **Number of MPI procs**: This will fill the Slurm `--ntasks` parameter. These tasks may be distributed across
    multiple nodes, depending on the number of **Threads** requested. For GPU runs, this should be the number of GPUs
    **+ 1**.
-   **Number of Threads**: The will fill the Slurm `--cpus-per-task` parameter, which means it is the _number of threads
    per MPI proc_. Some job types do not expose this field, as they can only be run with a single-thread per MPI proc.
-   **Queue name**: The Slurm partition to submit to, filling the `--partition` parameter. It is pre-filled with `low`.
    More information on partitions can be found in the [**Resources**](../scheduler/resources.md) section.
-   **Queue submit command**: The command used to submit the job. This is `sbatch`, and for the
    [AVX-512 builds](cryoem.md#avx-512-builds) it also carries the Slurm `--constraint` that keeps the job on nodes
    that can run them. It should not be changed.
-   **Standard submission script**: The location of the Slurm job script template that will be used. This field will be
    filled with the appropriate template for the loaded Relion module by default, and should not be changed. _For
    advanced users only:_ if you are familiar with Relion and want to further fine-tune your Slurm scripts, you can
    write your own based on the provided templates found in
    `/cvmfs/hpc.ucdavis.edu/sw/spack-prod/spack-ucdavis/templates/relion`.
-   **Minimum dedicated cores per node**: Unused on our system.

There are two templates: one for the CPU modules, and one for the `+cuda` modules, which adds the GPU request. Inside
the job, both load the Relion module that was loaded in the session you submitted from, along with its compiler and MPI,
so **always submit from a session where the Relion module you intend to run is loaded**.

### Switching Between Relion Modules

Sometimes, you may wish to use different Relion modules for different tasks while working within the same project --
perhaps you'd prefer to use the CPU-optimized version for CTF estimation and the GPU-optimized version for 3D
refinement. **This does not work out of the box**. Relion fills the filesystem paths of its dependencies and templates
from environment variables, and those environment variables are set in the
[modulefiles](modules.md#intro) of the differing Relion builds. However, when a Relion job is run, those
values are cached in hidden `.star` files in the project directory, and the _next time_ Relion is run, it fills those
fields from the cache files instead of the environment variables. This means that, after switching modules, the cached
values of the _previous_ module will be used, instead of the exported environment variables from the _new_ module.
**This causes major breakage**: the CPU and `+cuda` modules use different Slurm templates with different fields, the
[AVX-512 builds](cryoem.md#avx-512-builds) need a different submit command, and dependencies like CTFFIND are compiled
to match the Relion build they are attached to.

The fix is to clear the cache after switching modules, so that Relion fills the fields from the new module. The cache
files are in the top level of the project directory, one for each job type, and are named `.gui_[JOBNAME]job.star`.

In this example, assume we have a Relion project directory at `/path/to/my/project`. We ran some steps with the module
`relion/5.1.1+cuda`, and now want to switch to `relion/5.1.1`. First, let's swap modules:

```console
$ module switch relion relion/5.1.1
Unloading relion/5.1.1+cuda
Loading relion/5.1.1
Switching from relion/5.1.1+cuda to relion/5.1.1
```

Now, with Relion closed, change to the project directory:

```console
$ cd /path/to/my/project
```

Then, move the cache files out of the way. They are hidden, so you will need `ls -a` to see them. Here we keep them in
a backup directory instead of deleting them, in case you want to look up a value you had entered:

```console
$ mkdir gui-cache-backup
$ mv .gui_*job.star gui-cache-backup/
```

You can now launch Relion and continue with your work. The fields of each job type will start from the values of the
newly loaded module.

**Each time you want to switch Relion modules for a project**, you will need to do this after loading the new module.

!!! note

    The cache files also remember the other values you last entered for each job type, so those fields return to their
    defaults as well. Jobs that have already run are not affected: each one keeps its own record of its settings in its
    job directory.

!!! warning

    We **do not recommend** changing between major Relion versions within the same project: ie, from 4.0.1 to 5.1.1.

### Module Variants

There are currently five builds of Relion available. Three of them can be loaded with the modules you have when you log
in:

-   A GPU build of version 5.1.1: `relion/5.1.1+cuda`
-   A CPU-optimized build of version 5.1.1: `relion/5.1.1`
-   A CPU-optimized build of version 4.0.1: `relion/4.0.1`

These were compiled with GCC for a generic architecture, [`x86-64-v3`](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels),
and will run on any node. They are linked against the [`amdfftw`](https://github.com/amd/amd-fftw) implementation of
[`FFTW`](https://www.fftw.org/). The CPU-optimized builds were configured with `-DALTCPU=True` and without CUDA support.
For Relion CPU jobs, they will be much faster than the GPU build. The GPU build uses CUDA 13 and is targeted to CUDA
compute versions 7.5 and 8.6. Relion 4 is available as a CPU build only.

The full Cryo-EM software stack is defined in the HPC@UCD
[spack configuration repository](https://github.com/ucdavis/spack-ucdavis), and we maintain our own Relion spack
package definition there. More information on the configurations described here can be found in
[the Relion docs](https://relion.readthedocs.io/en/release-5.0/Installation.html#configuration-options).

#### AVX-512 Builds

The other two builds are of version 5.1.1, compiled with the Intel oneAPI compilers for processors that support
[AVX-512](https://en.wikipedia.org/wiki/AVX-512) instructions. They were configured with the `-DMKLFFT=True` flag, so
they use the
[Intel OneAPI MKL](https://www.intel.com/content/www/us/en/develop/documentation/oneapi-programming-guide/top/api-based-programming/intel-oneapi-math-kernel-library-onemkl.html)
implementation of `FFTW`. They have the same names as the GCC builds, `relion/5.1.1` and `relion/5.1.1+cuda`, but
live under the Intel compilers in the [module hierarchy](modules.md#the-module-hierarchy). To reach them, load the
compiler and switch to its `openmpi` first:

```console
$ module load intel-oneapi-compilers
Loading intel-oneapi-compilers/2025.2.1

$ module switch openmpi
Unloading openmpi/5.0.10
Loading openmpi/5.0.10
Switching from openmpi/5.0.10 to openmpi/5.0.10

$ module load relion
WARNING: relion/5.1.1 is built with AVX-512 instructions (x86_64_v4).
         Run it only on nodes with zen4, zen5, icelake or skylake CPUs.
         On other nodes it stops with 'Illegal instruction'.
Loading relion/5.1.1+cuda
```

As the warning says, **these builds only run on newer processors**: AMD Zen 4 and Zen 5, and Intel Skylake and Icelake.
On any other node, Relion will stop with an `Illegal instruction` error. You can check what CPU types a cluster's nodes
have with [`sinfo`](../scheduler/commands.md), where they are listed as node features.

The requirements of each module are as follows:

| Module Name         | Modules to Load First                        | Processors                         | Slurm Directives                                                 |
| ------------------- | -------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------- |
| `relion/5.1.1+cuda` | None                                         | Any                                | `--gres=gpu:[$N_GPUs]`                                           |
| `relion/5.1.1`      | None                                         | Any                                | N/A                                                              |
| `relion/4.0.1`      | None                                         | Any                                | N/A                                                              |
| `relion/5.1.1+cuda` | `intel-oneapi-compilers`, then its `openmpi` | Zen 4, Zen 5, Skylake, and Icelake | `--constraint='zen4|zen5|icelake|skylake' --gres=gpu:[$N_GPUs]` |
| `relion/5.1.1`      | `intel-oneapi-compilers`, then its `openmpi` | Zen 4, Zen 5, Skylake, and Icelake | `--constraint='zen4|zen5|icelake|skylake'`                       |

!!! note

    If you are submitting jobs via the GUI, these Slurm directives will already be taken care of for you. If you
    wish to submit jobs manually, you can get the path to Slurm submission template for the currently-loaded module from
    the `$RELION_QSUB_TEMPLATE` environment variable, and the submit command with any needed `--constraint` from
    `$RELION_QSUB_COMMAND`; copying this template is a good starting place for building your batch scripts.

## ctffind

Our installation of [CTFFIND4](https://grigoriefflab.umassmed.edu/ctffind4) has GCC and Intel oneAPI builds which, like
Relion, are linked against `amdfftw` and Intel OneAPI MKL, respectively. Each Relion module is pointed at its companion
CTFFIND4 build, so the proper environment variables are set for the Relion GUI to use it and there is no need to load
it yourself. To use CTFFIND4 on its own, load `ctffind/4.1.14`.

## MotionCor2

We have deployed [MotionCor2](https://emcore.ucsf.edu/ucsf-software) binaries which have been patched to link against
the appropriate version of CUDA. These are targeted at a generic architecture, as the source code is not available.
Like CTFFIND4, the proper environment variables are set by the Relion modules for Relion to use it, and its module
[should not be loaded alongside Relion](cryoem.md#dependency-configuration). Relion uses version 1.6.4; to use
MotionCor2 on its own, the modules are `motioncor2/1.6.4` and `motioncor2/1.5.0`.

## Gctf

[Gctf](https://pubmed.ncbi.nlm.nih.gov/26592709/) binaries have been patched and deployed in the same manner as
MotionCor2. The module is `gctf/1.06`.
