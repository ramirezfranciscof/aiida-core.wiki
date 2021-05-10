# PostgreSQL - Linux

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

# PostgreSQL - MacOS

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