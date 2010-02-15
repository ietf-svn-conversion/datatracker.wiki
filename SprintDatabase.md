# Availability of the IETF Database

Copies of the IETF database is available to developers both during
and outside of the IETF Code Sprints, in two ways.  (At some point
the master database may be made available directly, but for now
only copies are available):

 1. Several of the tools servers run copies of the database.  By
    letting the Django application connect to one of these, you
    avoid having to set up MySql on a local machine, and can still
    test your code against a running copy of the database.  Since
    it's a copy, there is no concern about deleting or corrupting
    information, either -- a new fresh copy will be available every
    hour.


    The downside to this method is **high latency** and **hourly resets**.
    


    The Django settings needed to use the database on `merlot.tools.ietf.org`
    is as follows (this is also described on the [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) page):
```
DATABASE_ENGINE   = 'mysql'
DATABASE_NAME     = 'ietf'
DATABASE_USER     = 'django'
DATABASE_PASSWORD = '??????'  # Contact henrik@levkowetz.com to get the password
DATABASE_HOST     = 'merlot.tools.ietf.org'
DATABASE_PORT     = ''
```


 2. Two of the tools servers also provide a gzipped database dump
    which you can download and suck into mysql.  That still leaves
    you with the task of setting up MySql on your local machine.
    One example of how that can be done is described below.
    


    The dump can be downloaded from http://merlot.tools.ietf.org/tools/ietfdb/ietfdb.sql.gz or http://zinfandel.tools.ietf.org/tools/ietfdb/ietfdb.sql.gz .
    Please don't download it too often -- it's updated
    every hour, but if you're working against a local server, you probably
    don't need to update it more often than once every day or week.

## Using the database dump locally

First, install mysql, and make sure you know the mysql root password (if you've forgotten, google for "mysql reset root password").

Next, create the database and the user:

```
$ mysqladmin -u root create ietf
$ mysql -u root ietf
GRANT ALL PRIVILEGES ON ietf.* TO django@localhost IDENTIFIED BY 'selectapassword';
```

Then download the dump, and install it:

```
$ gunzip < ietfdb.sql.gz | mysql --user=django --password=selectapassword -f ietf
```
