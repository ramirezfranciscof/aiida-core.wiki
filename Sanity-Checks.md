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