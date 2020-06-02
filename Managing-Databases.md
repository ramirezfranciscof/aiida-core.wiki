To enter this you need to run:
```
$ sudo su - postgres
$ psql
```

You can eventually exit by running:
```
# \q
$ exit
```

1. To list databases use `postgres=# \l` (before that you can set wrapping of columns to see more clearly: `postgres=# \pset format wrapped`).

2. To delete a database use `DROP DATABASE <name> ;`.

3. To create a new database use 