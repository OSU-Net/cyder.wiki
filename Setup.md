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

- Read [[the Maintain migration docs|Overview: Migration]]. The easiest setup is to use the `maintain` database on `db.nws.oregonstate.edu` and a local `maintain_sb` database (shared among all Cyder instances on your machine). Set `OTHER_DATABASES['maintain']` and `OTHER_DATABASES['maintain_sb']` appropriately.

- Install Cyder (see "Per-instance setup" below).

- Read [[the Maintain migration docs|Overview: Migration]]. The easiest setup is to use the `maintain` database on `db.nws.oregonstate.edu` and a local `maintain_sb` database (shared among all Cyder instances on your machine). Set `OTHER_DATABASES['maintain']` and `OTHER_DATABASES['maintain_sb']` appropriately.

- Run the following command in the instance you just installed to copy and sanitize data from Maintain's database into `maintain_sb`:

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

    Then set the `OTHER_DATABASES` settings appropriately. See [the Maintain migration docs](https://github.com/OSU-Net/cyder/wiki/Overview:-Migration) for details.

- Enter Cyder database settings into `cyder/settings/local.py` in `DATABASES['default']`. (You don't need to create the database in this step.)

- Run `bin/recreate_database.sh` to create the database and load initial data.

- Run `./manage.py maintain_migrate -t` to migrate data from `maintain_sb` to Cyder.

- (*optional*) Install a PEP8 linter as a git pre-commit hook:

    ```none
pip install git+git://github.com/jbalogh/check.git
cp requirements/.pre-commit .git/hooks/pre-commit
    ```
