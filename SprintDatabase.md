# Availability of the IETF Database

Copies of the IETF database is available to developers both during
and outside of the IETF Code Sprints, in two ways.  (At some point
the master database may be made available directly, but for now
only copies are available).

***Using the remote database on grenache as described here does not currently work, due to a disk failure.  Please use local databases for now.***

## Using the database dump locally

First, install mysql, and make sure you know the mysql root password (if you've forgotten, google for "mysql reset root password").

Next, create the database and the user:

```
$ mysqladmin -u root -p create ietf_utf8 charset 'utf8'
$ mysql -u root -p ietf_utf8
GRANT ALL PRIVILEGES ON ietf_utf8.* TO django@localhost IDENTIFIED BY 'selectapassword';
```

On OS X, or MySQL 5.5(+?) in general, you may have to use this instead:

```
$ mysqladmin -u root -p create ietf_utf8 --default-character-set=utf8
$ mysql -u root -p ietf_utf8
GRANT ALL PRIVILEGES ON ietf_utf8.* TO django@localhost IDENTIFIED BY 'selectapassword';
```

Then download the database dump, and install it. The dump can be downloaded from ​http://trac.tools.ietf.org/tools/ietf_utf8.sql.gz . 
Please don't download it too often -- it's updated every hour, but if you're working against a local server, you probably 
don't need to update it more often than once every day or week. 

In the database dump, all passwords have been set to 'password', overwriting the live datatracker information.

```
$ gunzip < ietf_utf8.sql.gz | mysql --user=django -s --password=selectapassword -f ietf_utf8
```

If you are running the test cases, you may experience very slow performance because the IETF production database is in MyISAM, which does not support transactions.  Change it as you load it:
```
$ gunzip < ietf_utf8.sql.gz | sed -e 's/ENGINE=MyISAM/ENGINE=InnoDB/' | mysql --user=django --password=selectapassword -s -f ietf_utf8
```

Since somewhere around datatracker version 5.4.1, you also need to change the `SESSION_ENGINE` setting in your settings_local.py to `django.contrib.sessions.backends.cached_db`, otherwise the login functionality does not work.


## Using the database remotely

 1. **Using the remote database on grenache as described here does not currently work, due to a disk failure. Dumps for local databases are still available.** 


    Several of the tools servers run replicated copies of the database.  By
    letting the Django application connect to one of these, you
    avoid having to set up MySql on a local machine, and can still
    test your code against a running copy of the database.  Since
    this is a replicated copy of the production database, no writes
    are permitted to this database (as that would break replication).
    


    The upside to this is that the database is normally less than a
    second behind the production database.
    


    The Django settings needed to use the database on `grenache.tools.ietf.org`
    is as follows (this is also described on the [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) page):
```
DATABASES = {
    'default': {
        'NAME': 'ietf_utf8',
        'ENGINE': 'django.db.backends.mysql',
        'USER': 'django_readonly',
        'PASSWORD': '??????', # Contact henrik@levkowetz.com to get the password
        'HOST': 'grenache.tools.ietf.org'
    },
}

# Since the grenache database above is read-only, you also need to have a
# different session backend:
SESSION_ENGINE = "django.contrib.sessions.backends.cache"

# Since the grenache database above is remote, you probably also should
# use a fast local cache (this requires you to set up memcached.  Alternatively,
# you could use a disk cache.
CACHE_BACKEND = 'memcached://127.0.0.1:11211/'

```


 2. Two of the tools servers also provide a gzipped database dump
    which you can download and suck into mysql.  That still leaves
    you with the task of setting up MySql on your local machine.
    One example of how that can be done is described below.
    


    The dump can be downloaded from http://trac.tools.ietf.org/tools/ietf_utf8.sql.gz .
    Please don't download it too often -- it's updated
    every hour, but if you're working against a local server, you probably
    don't need to update it more often than once every day or week.
    


    In the database dump, all passwords have been set to 'password', overwriting the live datatracker information.


## Run script

The following script:

* starts a local mysql server
* start a local debugging SMTP server (that just prints out the emails)
* starts a local development server
* configures stunnel, so that HTTPS access to the development server can be tested

It should work on the Mac as-is with ```mysql``` and ```stunnel``` installed via [Homebrew](http://brew.sh). Other platforms may need small tweaks.

```
#! /usr/bin/env bash

trap 'mysql.server stop; kill $pid; exit' INT

mysql.server start

python -m smtpd -n -c DebuggingServer localhost:1025 &
pid=$!

echo "*** Starting secure development server at https://127.0.0.1:8443/"
(stunnel -fd 0 << EOF
	cert = /usr/local/etc/stunnel/stunnel.pem
	pid # 	output /dev/stdout
	foreground = yes
	debug = 4
	[stunnel]
	accept = 8443
	connect = 8000
	TIMEOUTbusy=3600
	TIMEOUTclose=3600
	TIMEOUTconnect=3600
	TIMEOUTidle=3600
EOF
) &

PYTHONWARNINGS="d" HTTPS=1 PYTHONPATH=. python ietf/manage.py runserver

mysql.server stop; kill $pid
```
