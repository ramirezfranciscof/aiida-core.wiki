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



## Sources

[1] https://stackoverflow.com/questions/54429210/how-do-i-prevent-conda-from-activating-the-base-environment-by-default