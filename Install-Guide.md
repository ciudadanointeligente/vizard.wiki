# Install Guide
How to install the project.

## Fedora / CentOS / Red Hat Linux / OpenSUSE

### Install PostgreSQL

1. First, the following system requirements.

    `$ sudo yum install postgresql-server postgresql-contrib postgresql-devel`

2. Initialize the database.

    `$ sudo postgresql-setup initdb`

3. Run. Two options.

a) As a service in the boot time.

    $ sudo systemctl enable postgresql

b) Manual.

    $ sudo systemctl start postgresql //start
    $ sudo systemctl stop postgresql //stop

4. Create the username

    `# su - postgres
    $ psql`

In the postgresql console type...

    \password postgres //it's recommended set a password
    CREATE USER vizard WITH PASSWORD 'machi';
    ALTER ROLE vizard WITH CREATEDB;

_NOTE: the username, password and database are examples._

5. Update permissions and access

a) In the postgresql.conf file search the following lines and uncomment:

    # vim /var/lib/pgsql/data/postgresql.conf

    listen_addresses = 'localhost'
    port = 5432

b) In the pg_hba.conf file search the following lines and leave them as:

    # vim /var/lib/pgsql/data/pg_hba.conf

    local   all             all                              md5
    host    all             all             127.0.0.1/32     md5
    host    all             all             ::1/128          md5

6 Restart the postgresql service.

    `sudo systemctl restart postgresql`

### Run the project

1 On the first run, create database.

    `rake db:setup`

2 Run the server

    `rails server`

or alternatively for development with automatic test running

    `guard`

3 Browse the site! By typing in the following url on your browser `localhost:3000`

Done.

More information:

[PostgreSQL - FedoraProject](https://fedoraproject.org/wiki/PostgreSQL)

[Install PostgreSQL 9.3 on Fedora 20/19, CentOS/RHEL/SL 7/6.5/5.11](http://www.if-not-true-then-false.com/2012/install-postgresql-on-fedora-centos-red-hat-rhel/)

## Debian / Ubuntu Linux

### PostgreSQL

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib`

[More info](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04)

### Run the project

1.- On the first run, create database.

    `rake db:setup`

2.- Run the server

    `rails server`

or alternatively for development with automatic test running

    `guard`

3.- Browse the site! By typing in the following url on your browser `localhost:3000`

Done.

## OS X
TODO