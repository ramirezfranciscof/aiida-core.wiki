## Plotting in the terminal with gnuplotlib

Source: https://github.com/dkogan/gnuplotlib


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

It might be annoying to scroll, you need to do something special: use `CTRL+a`, `Escape` to enter copy mode: now you can move using the arrows. When you're done, hit `q` or `Escape` to get back to the end of the scroll buffer ([source](https://unix.stackexchange.com/a/40243)).

## Running in background

You can send an already running foreground job to background as explained below:

* Press ‘CTRL+Z’ which will suspend the current foreground job.
* Execute bg to make that command to execute in background.

For example, if you’ve forgot to execute a job in a background, you don’t need to kill the current job and start a new background job. Instead, suspend the current job and put it in the background as shown below.

```
$ find / -ctime -1 > /tmp/changed-file-list.txt
$ [CTRL-Z]
[2]+  Stopped                 find / -ctime -1 > /tmp/changed-file-list.txt
$ bg
```

You can list out the background jobs with the command jobs. Sample output of jobs command is

```
$ jobs
[1]   Running                 bash download-file.sh &
[2]-  Running                 evolution &
[3]+  Done                    nautilus .
```

You can bring a background job to the foreground using fg command. When executed without arguments, it will take the most recent background job to the foreground.

```
# fg
```

If you have multiple background ground jobs, and would want to bring a certain job to the foreground, execute jobs command which will show the job id and command.

In the following example, fg %1 will bring the job#1 (i.e download-file.sh) to the foreground.

```
$ jobs
[1]   Running                 bash download-file.sh &
[2]-  Running                 evolution &
[3]+  Done                    nautilus .
$ fg %1
```

If you want to kill a specific background job use, kill %job-number. For example, to kill the job 2 use `$ kill %2`.