## PostgreSQL - General

On Ubuntu\Debian, try the `pg_lsclusters` command to get info on the active postgres clusters and connections.

If you can connect to the database with superuser access, then

```
SHOW data_directory;
```

You can also query for it

```
select setting from pg_settings where name = 'data_directory';
```


## PostgreSQL - Linux

Update and install PostgreSQL 10.4

```
sudo apt-get update
sudo apt-get install postgresql-10.4
```

By default, the postgres user has no password and can hence only connect if ran by the postgres system user. The following command will assign it:

```
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"
sudo -u postgres psql -c "CREATE DATABASE testdb;"
```

Start and stop the PostgreSQL server
```
sudo service postgresql start
sudo service postgresql stop
```

## PostgreSQL - MacOS

If you installed PostgreSQL via Homebrew:

To start manually:
```
pg_ctl -D /usr/local/var/postgres start
```

To stop manually:
```
pg_ctl -D /usr/local/var/postgres stop
```

To start PostgreSQL server now and relaunch at login:
```
brew services start postgresql
```

And stop PostgreSQL:
```
brew services stop postgresql
```



## Other Sources to process

* https://www.postgresqltutorial.com/postgresql-list-users/
* https://stackoverflow.com/questions/60306594/failed-to-start-postgresql-cluster-10-main-when-booting
* https://stackoverflow.com/questions/41867841/unable-to-start-postgresql-service
* https://stackoverflow.com/questions/31645550/postgresql-why-psql-cant-connect-to-server
* https://dba.stackexchange.com/questions/1285/how-do-i-list-all-databases-and-tables-using-psql
* https://stackoverflow.com/questions/17633422/psql-fatal-database-user-does-not-exist
* https://chartio.com/learn/postgresql/create-a-user-with-psql/
* https://askubuntu.com/questions/385416/pg-ctl-command-not-found-what-package-has-this-command
* https://www.linuxtopia.org/online_books/database_guides/Practical_PostgreSQL_database/c16573_001.htm
* https://dba.stackexchange.com/questions/102380/multiple-database-directories-with-postgresql