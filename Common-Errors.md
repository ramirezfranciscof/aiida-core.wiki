### Getting info about process failing

First of all try `submit` instead of `run`. Then, check the log of the daemon using `verdi process report [PK]`.

### Getting the location of the current aiida program in the virtual env

Load a verdi whell and do:

`import aiida; aiida.__file__`

Also this might be relevant: https://docs.python-guide.org/dev/virtualenvs/

### When creating a new plugin

You need to first add it to a/the setup.json, then re-install and run `reentry scan` (on the correct env) and restart the daemon.

### Configuration file contains invalid JSON
```
Critical: configuration file /home/framirez/.aiida/config.json contains invalid JSON
```
**Problem and Solution:** There was a problem with the config.json, no idea how it got there, but to look for it we opened an ipython terminal (`$ ipython`), imported the json module (`In [1]: import json`) and tried opening the file (first `In [2]: handle = open('/home/framirez/.aiida/config.json', 'r')`, then `In [3]: json.load(handle)`). It mentioned the location of the error.

### Problems with rabbitmq

```
pika.exceptions.ConnectionClosedByBroker: (541, 'INTERNAL_ERROR')
```

Check the status of rabbitmq using `verdi status`. If it has an unidentified problem, maybe try restarting the service (`sudo service rabbitmq-server restart` in ubuntu, `brew services restart rabbitmq` with brew on mac)


### Limit on number of open files

If this happens try running `ulimit` to show the limit, and this can be changed running `ulimit -n 65535` (check [source](https://medium.com/@muhammadtriwibowo/set-permanently-ulimit-n-open-files-in-ubuntu-4d61064429a)).