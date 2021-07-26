## Deactivate base autoload

It is possible that conda will set things up so that the default "base" environment is loaded upon logging into the computer. If you wish to disable that option, you can run [1]:

```
conda config --set auto_activate_base false
```

The first time you run it, it'll create a ./condarc in your home directory with that setting to override the default.


## List environments

``` bash
$ conda env list

# conda environments:
#
myenv                 /home/username/miniconda/envs/myenv
snowflakes            /home/username/miniconda/envs/snowflakes
bunnies               /home/username/miniconda/envs/bunnies
```

## List packages in environment

``` bash
$ conda list -n myenv

# packages in environment at /home/framirez/miniconda3/envs/aiida-tutorial:
#
# Name                    Version                   Build  Channel
_libgcc_mutex             0.1                        main  
_openmp_mutex             4.5                       1_gnu  
alabaster                 0.7.12                   pypi_0    pypi
anyio                     3.2.0                    pypi_0    pypi
appdirs                   1.4.4                    pypi_0    pypi
argon2-cffi               20.1.0                   pypi_0    pypi
async-generator           1.10                     pypi_0    pypi
attrs                     21.2.0                   pypi_0    pypi

```

You can just run `conda list` to show the ones in the currently loaded environment.

## Sources

[1] https://stackoverflow.com/questions/54429210/how-do-i-prevent-conda-from-activating-the-base-environment-by-default