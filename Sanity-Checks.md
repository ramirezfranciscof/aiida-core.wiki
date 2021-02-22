### Check that you have the right pip environment

Re install your packages to make sure the environment is indeed correct (you can check versions with `pip freeze`).

### Run the re-entry scan

```
(aiida-env)$ reentry scan
```

### Restart the daemon

The method `prepare_for_submission` is only called once the daemon picks it up, so anything that is printed there will only show up in the daemon log. Therefore make sure to restart the daemon each time you apply a change to the code. If not, you will see the old code in the daemon log, because that is the code the daemon will be running.

```
(aiida-env)$ verdi daemon restart --reset
(aiida-env)$ verdi daemon stop
(aiida-env)$ verdi daemon 
```

### Check the AiiDA FAQ

https://aiida-core.readthedocs.io/en/latest/howto/faq.html

### User permission

Problem that comes out when trying to run some of the tests...

```
# in PSQL
ALTER USER username CREATEDB;
```

[Source](https://dba.stackexchange.com/a/33291)

### Check Daemon interferences

```bash
$ ps aux | grep run_daemon
$ ps aux | grep circus
```

### Problem with bad entries

**USER**
I just did `pip install -e . && reentry scan` in my aiida-common-workflows folder and beside installing the changes, it also updated the `aiida-quantumespresso` , `aiida-fleur`, and `aiida-pseudo`. However, it broke my installation and `reentry scan` raises exception:

```
(...)
  File "/home/pzp22/.local/software/anaconda3/envs/dev7/lib/python3.7/site-packages/pkg_resources/_vendor/packaging/requirements.py", line 102, in __init__
    requirement_string[e.loc : e.loc + 8], e.msg
pkg_resources.extern.packaging.requirements.InvalidRequirement: Parse error at "'-iida-ps'": Expected W:(abcd...)
```

**DEV**
Reentry keeps a cache in `~/.config/reentry` (some may be `~/.local/reentry`?), maybe that contains the corrupt mapping.
Simply delete them and then run reentry scan to recreate it. Maybe that works

**USER**
I found out the source of issue. The following directory has been sitting in the distribution folder below. I deleted it and I could run reentry scan and fix it. But how it has been created? I have no clue...

```
/home/pzp22/.local/software/anaconda3/envs/dev7/lib/python3.7/site-packages/~iida_pseudo-0.3.0.dist-info
```
