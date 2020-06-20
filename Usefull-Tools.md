## Pip config & tools

(1) For getting information on which versions of software are being used (local, from PyPI, etc.)

````
$ pip list
Package                      Version      Location                 
---------------------------- ------------ -------------------------
aiida-core                   1.0.0        /home/framirez/aiida-fork
aiida-export-migration-tests 0.7.0        
alabaster                    0.7.12       
aldjemy                      0.9.1        
alembic                      1.0.7        
aniso8601                    7.0.0        
````

## Screen

You want to be using GNU Screen. It is super awesome!

```
ssh me@myserver.com
screen               #start a screen session
(run-a-long-process)
```

CTRL+a , d to detatch from your screen session

```
exit                 #disconnect from the server, while run-a-long-process continues
```

When you come back to your laptop:

```
ssh me@myserver.com
screen -r            #resume the screen session
```

Then check out the progress of your long-running process!

screen is a very comprehensive tool, and can do a lot more than what I've described. While in a screen session, try ctrl+a,? to learn a few common commands. Probably the most common are:

* CTRL+a , c to create a new window
* CTRL+a , n to switch to the next window in your screen session
* CTRL+a , p to switch to the previous window in your screen session
* if you log in from a bunch of different systems, you may have accidentally left yourself attached to an active screen session on a different computer. for that reason, I always resume with screen -d -r to ensure that if another shell is attached to my screen session, it will be detached before I resume it on my current system.

