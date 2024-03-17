# 1. Software Installation

## Option 1 (highly recommended): use `apptainer`/`singularity`
We provide a pre-built `Docker` image on [DockerHub](https://hub.docker.com/r/xuehl/kamrat) for immediate usage.

**Using KaMRaT within `apptainer`/`singularity` is highly recommended for users of any level, not only for the easy installation, but also the reproducibility of results.**

Most of HPC clusters should have `apptainer`/`singularity` pre-installed. Or alternatively, to install `apptainer`, please refer to [their website](https://github.com/apptainer/apptainer/blob/release-1.3/INSTALL.md) for instructions.

To build `apptainer`/`singularity` image, please run:
```bash
apptainer build KaMRaT.sif docker://xuehl/kamrat:latest
    # alternatively to build singularity image: simply replace "apptainer" to "singularity"
```

## Option 2 (advanced user only): build from source
### Dependencies
+ CMake
+ [MLPack >=4.0.0](https://github.com/mlpack/mlpack/releases/tag/4.2.1)
+ Armadillo
+ [Boost-iostreams](https://www.boost.org/doc/libs/1_74_0/libs/iostreams/doc/index.html)
 
If you are installing MLPack with conda, please add the following line into your `.bashrc` file in the `home/` directory before compiling KaMRaT:

``` bash
export LD_LIBRARY_PATH=/path_to_conda_env/mlpack/lib:$LD_LIBRARY_PATH
```

### Compile source code from github
``` bash
git clone --recursive https://github.com/Transipedia/KaMRaT.git
cd KaMRaT
cmake . && make -j
```

Finally, an executable binary file is available as `apps/kamrat`.
