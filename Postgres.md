This section contains the commands and tools that are relevant for the handling of databases using postgres and psql.

### Create new postgres user
````
$ sudo su - postgres
$ psql
# CREATE USER aiida_user WITH PASSWORD '<password>';
# CREATE DATABASE aiida_database OWNER aiida_user ENCODING 'UTF8' LC_COLLATE='en_US.UTF-8' LC_CTYPE='en_US.UTF-8' TEMPLATE=template0;
# GRANT ALL PRIVILEGES ON DATABASE aiida_database to aiida_user;
````