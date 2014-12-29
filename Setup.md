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

        ```
sudo yum install python-devel openldap-devel cyrus-sasl-devel openssl-devel python-pip community-mysql
sudo yum install community-mysql-devel community-mysql-server MySQL-python gcc rubygems bind
sudo systemctl start mysqld
        ```

        On Debian:

        ```
sudo apt-get install python-dev libldap2-dev libsasl2-dev libssl-dev rubygems
sudo service mysqld start
        ```

    - Ruby gems (***FIXME: this should be in a Gemfile, not manual***):
        - `sass` (***FIXME: pin version***)

    ```
sudo gem install sass
    ```

- Install Cyder (see "Per-instance setup" below) and use that instance to copy and sanitize data from Maintain's database to *MIGRATION\_DB*.

# Per-instance setup

- Clone the repo:

    ```
git clone 'git@github.com:OSU-Net/cyder.git'
cd cyder
    ```

- (*optional but recommended*) Set up virtualenv:

    ```
virtualenv .env
    ```

    Do `source .env/bin/activate` now and every time you run your shell.

- Install submodules and other dependencies:

    ```
git submodule update --init --recursive
pip install -r requirements/dev.txt
    ```
- Configure Cyder

    ```
cp cyder/settings/local.py-dist cyder/settings/local.py
sed -i "s|SASS_BIN = '[^']*'|SASS_BIN = '`which sass`'|" cyder/settings/local.py
    ```
    
    Then set the *MIGRATION* settings appropriately. See [the Maintain migration docs](https://github.com/OSU-Net/cyder/wiki/Overview:-Migration) for details.

- Create an empty database for Cyder. (A separate user is recommended.) Enter database settings into `cyder/settings/local.py` in `DATABASES['default']`.

- Bring database schema up to date:

    ```
yes no | ./manage.py syncdb
./manage.py migrate cyder
    ```

- Copy data from Maintain's database into *MIGRATION\_DB* and sanitize it:

    ```
./manage.py maintain_migrate -q
    ```

- Migrate data from *MIGRATION\_DB* to Cyder:

    ```
./manage.py maintain_migrate -t
    ```

    You can combine this into the previous step if you want.

- (*optional*) Install a PEP8 linter as a git pre-commit hook:

    ```
pip install git+https://github.com/jbalogh/check.git#egg=check
cp requirements/.pre-commit .git/hooks/pre-commit
    ```
