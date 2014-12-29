# Per-machine setup

- Install dependencies:
    - Linux packages:
        - the CPython C headers and development libraries
        - the MySQL C headers and development libraries
        - `gcc`
        - `bind` v9 (the Berkeley Internet Name Daemon)
        - `pip` (the Python package manager)
        - a few other packages (***FIXME***)

        On Fedora:

        ```none
sudo yum install python-devel openldap-devel cyrus-sasl-devel openssl-devel python-pip community-mysql
sudo yum install community-mysql-devel community-mysql-server MySQL-python gcc rubygems bind
sudo systemctl start mysqld
        ```

        On Debian:

        ```
sudo apt-get install python-dev libldap2-dev libsasl2-dev libssl-dev rubygems
sudo service mysqld start
        ```

    - Ruby gems (***FIXME: this should go in a Gemfile***):
        - `sass` (***FIXME: pin version***)

        With the `gem` program installed:

        ```none
sudo gem install sass
        ```

- Read [the Maintain migration docs](https://github.com/OSU-Net/cyder/wiki/Overview:-Migration) and decide on a *MIGRATION_USER* and *MIGRATION_DB*. Create a database and a user with those names and grant the user full permissions on the database. They'll be shared among all the Cyder instances.

- (*optional but highly recommended*) Create a database named `maintain` and grant *MIGRATION_USER* full permissions on the database. Then copy the Maintain database into it:

```none
mysqldump -h db.nws.oregonstate.edu -u maintain_sb -p maintain --single-transaction --ignore-table=maintain.bandwidth_usage --ignore-table=maintain.session --ignore-table=maintain.host_history >maintain-dump.sql
mysql maintain -u $MIGRATION_USER <maintain-dump.sql
```

- Install Cyder (see "Per-instance setup" below). Then run the following command in that instance to copy and sanitize data from Maintain's database into *MIGRATION\_DB*:

    ```none
./manage.py maintain_migrate -q
    ```

# Per-instance setup

- Clone the repo:

    ```none
git clone 'git@github.com:OSU-Net/cyder.git'
cd cyder
    ```

- (*optional but recommended*) Set up virtualenv:

    ```
virtualenv .env
    ```

    Do `source .env/bin/activate` now and every time you run your shell.

- Install submodules and other dependencies:

    ```none
git submodule update --init --recursive
pip install -r requirements/dev.txt
    ```
- Configure Cyder:

    ```none
cp cyder/settings/local.py-dist cyder/settings/local.py
sed -i "s|SASS_BIN = '[^']*'|SASS_BIN = '`which sass`'|" cyder/settings/local.py
    ```

    Then set the *MIGRATION* settings appropriately. See [the Maintain migration docs](https://github.com/OSU-Net/cyder/wiki/Overview:-Migration) for details.

- Create an empty database for Cyder. (A separate user is recommended.) Enter database settings into `cyder/settings/local.py` in `DATABASES['default']`.

- Bring database schema up to date:

    ```none
yes no | ./manage.py syncdb
./manage.py migrate cyder
    ```

- Migrate data from *MIGRATION\_DB* to Cyder:

    ```none
./manage.py maintain_migrate -t
    ```

    You can combine this into the previous step if you want.

- (*optional*) Install a PEP8 linter as a git pre-commit hook:

    ```none
pip install git+https://github.com/jbalogh/check.git#egg=check
cp requirements/.pre-commit .git/hooks/pre-commit
    ```
