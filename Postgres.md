This section contains the commands and tools that are relevant for the handling of databases using postgres and psql.

### Create new postgres user

The following set of commands will log as postgres user and run psql, then create a user, create a database, and assign all privileges of the database to the user.
If you already have a user, you don't need to create a new one.
The last lines is just a test.

````
$ sudo su - postgres
$ psql
# CREATE USER aiida_user WITH PASSWORD '<password>';
# CREATE DATABASE aiida_database OWNER aiida_user ENCODING 'UTF8' LC_COLLATE='en_US.UTF-8' LC_CTYPE='en_US.UTF-8' TEMPLATE=template0;
# GRANT ALL PRIVILEGES ON DATABASE aiida_database to aiida_user;
# \q
$ psql -h localhost -d aiidadb -U aiida -W
````