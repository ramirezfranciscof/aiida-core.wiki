This first section contains the basic commands to set up a new aiida virtual environment for work (which should be the most common task).
You must already have all the following parts installed:

* Basics: PSQL, RabitMQ, git, and an adequate python and pip versions.
* Extras: Virtual-Env and Virtual-Env-Wrapper.
* AiiDA: A local AiiDA git repo.

If you already have all of this set up, then you can create and configure your virtual environment like this:

```
python -m pip venv ~/.virtualenvs/aiida_env
workon aiida_env
cd ~/aiida_repo
pip install -e .[rest,docs,tests,pre-commit]
pre-commit install
deactivate
echo '' >> ~/.virtualenvs/aiida_env/bin/activate
echo 'eval "$(_VERDI_COMPLETE=source verdi)"' >> ~/.virtualenvs/aiida_env/bin/activate
```

MOVE TO TESTING:

```
workon aiida_python2
pre-commit run --all
verdi -p test_django devel test [selection:db.orm.etc]
verdi -p test_sqla devel test [selection:db.orm.etc]
```

Repeat the same for `aiida_python3` environment and if everything works then you are ready!

*NOTE 1:* documentation depends on the current profile and can only compile using a django database.

*NOTE 2:* to run stuff you need to have rabbitqm [installed and running](https://aiida.readthedocs.io/projects/aiida-core/en/latest/install/prerequisites.html#mac-os-x-macports) and also [setup the computer](https://aiida-tutorials.readthedocs.io/en/latest/pages/2019_MARVEL_Psik_MaX/sections/calculations.html).

## Setups for Git

After you have cloned your fork of the aiida-core repository, it is a good idea to set an `upstream` remote pointing to the main distribution (1).
Here we include also commands to check your remotes (2), change their names (3) or adresses (4), and delete them (5) and remove branches associated with deleted remotes (6), all of these using upstream as an example.

```
git remote add upstream https://USERNAME@github.com/aiidateam/aiida-core.git
git remote -vv
git remote rename vps7r34m upstream
git remote set-url upstream https://USERNAME@github.com/aiidateam/aiida-core.git
git remote remove upstream
git remote prune
```

All branches for developing new features should be started from the current develop branch.
The following set of commands will make sure you start from this branch (1) when you make a new `feature` branch (2).

```
git checkout develop
git checkout -b feature
```

If changes are made to develop, you should either merge this changes back in your feature branch or rebase your branch to the new develop (use the first if this is something many people are working on or the second if you are the only one working in this branch).

```
git checkout develop
git pull --ff-only upstream develop
git push origin develop
git checkout feature
git merge develop
git rebase develop
```

## Virtualenv Setups

You should create two separate environments for testing each version of python.
Then, for each one you should install aiida (with all desired packages) and then exit and setup the tab autocompletion.

```
virtualenv --python python3 ~/.virtualenvs/aiida_python3
virtualenv --python python2 ~/.virtualenvs/aiida_python2
workon aiida_python3
cd ~/aiida
pip install -e .[dev_precommit,testing,docs]
pre-commit install
deactivate
echo '' >> ~/.virtualenvs/aiida_python2/bin/activate
echo 'eval "$(_VERDI_COMPLETE=source verdi)"' >> ~/.virtualenvs/aiida_python2/bin/activate
```

If you need to delete an old environment, just delete the folder running:

`rm -rf .virtualenvs/env_name/`

## Setups for squlachemy/django

First make sure you have an psql role/user (you can use the same for all your databases). Then you need to create databases for both django and sqlalchemy. These *need* to start with `test_xxx`. We show commands for the django database, these should be repeated for the sqlachemy one (the last command tests the database).

```
username@pcbox:~$ sudo su - postgres
postgres@pcbox:~$ psql
postgres=# CREATE USER aiida_dbuser WITH PASSWORD '<password>';
postgres=# CREATE DATABASE test_dbdjango OWNER aiida_dbuser ENCODING 'UTF8' LC_COLLATE='en_US.UTF-8' LC_CTYPE='en_US.UTF-8' TEMPLATE=template0;
postgres=# GRANT ALL PRIVILEGES ON DATABASE test_dbdjango to aiida_dbuser;
postgres=# \q
postgres@pcbox:~$ psql -h localhost -d test_dbdjango -U aiida_dbuser -W
```

Then you need to setup the respective `profiles` for aiida, which will also need to start with `test_xxx`. You can do this with any of the python environments, and as long as you didn't isolate them changing the `AIIDA_PATH` in the activation script, it will work for both.

```
workon aiida_python3
verdi setup
> Info: enter "?" for help
> Info: enter "!" to ignore the default and set no value
> Profile name: test_django
> User email [yourname@email.com]: 
> First name [yourname]: 
> Last name [yourname]: 
> Institution [yourdefault]: 
> Database engine (postgresql_psycopg2) [postgresql_psycopg2]: 
> Database backend (django, sqlalchemy) [django]: django
> Database hostname [localhost]: 
> Database port [5432]: 
> Database name: test_dbdjango
> Database username: aiida_dbuser
> Database password: **********
> Repository directory [/home/username/.aiida/repository/test_django]: 
```

To quickly load a database information into a newly created profile, you can run:

```
verdi import https://object.cscs.ch/v1/AUTH_b1d80408b3d340db9f03d373bbde5c1e/marvel-vms/tutorials/aiida_tutorial_2019_05_perovskites_v0.3.aiida
```