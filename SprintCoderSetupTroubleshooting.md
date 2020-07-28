Please add to this list as you diagnose issues with your initial setup to save the next person retracing your path.



== django.core.exceptions.ImproperlyConfigured: Error loading either pysqlite2 or sqlite3 modules (tried in that order): No module named '_sqlite3'==

Solution: Install python development and sqlite development packages (via yum or apt-get) and recompile Python 2.7.

Reason: The sqlite module got moved into the Python 2.7 standard library at some point, but not all Python 2.7 builds seem to include it by default.

The script at 
https://gist.github.com/cbowers/bdc67fe1d2417b138846
may help resolve this issue.  In addition to installing virtualenv, it does a fresh compile of Python 2.7 with the appropriate libraries to avoid this issue.



## Lots of tests fail with 403 != 200 or 302 != 200 assertions - it appears that login is failing

You might have copied a settings_local.py file forward from an older version that was built for Django 1.2.
These lines were typical in these older settings files:

```
SESSION_ENGINE = "django.contrib.sessions.backends.cache"
CACHE_BACKEND     = 'locmem://'
```

The current version of Django does not look for those names, and needs configuration in a different form.
Delete those lines in your settings_local if they appear there and replace them with
```
CACHES = {
   'default': {
       'BACKEND': 'django.core.cache.backends.dummy.DummyCache',
   }
}
```

Or, if you have memcached running on your development machine, use this:

```
CACHES = {
   'default': {
       'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
       'LOCATION': '127.0.0.1:11211',
   }
}
```


## Error in ietf.meeting.tests_views.SessionDetailsTests

If you run tests and get following error:

```
FAIL: test_add_session_drafts (ietf.meeting.tests_views.SessionDetailsTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/kivinen/ietf/tools/codesprint/sprint-2016-ba/6.18.2.dev0/ietf/meeting/tests_views.py", line 376, in test_add_session_drafts
    self.assertTrue(q('form .alert-danger:contains("Already linked:")'))
AssertionError: [] is not true

----------------------------------------------------------------------
```

This is caused by too old PyQuery.py module. Upgrade the PyQuery module, by giving --upgrade to the pip:

```
sudo apt-get install libxml2-dev libxslt-dev
sudo pip install --upgrade 'pyquery>=1.2.5'
```

## Table 'ietf_utf8.name_iprdisclosurestatename' doesn't exist
If you run into the below exception during './ietf/manage.py migrate' or start the server:

```
django.db.utils.ProgrammingError: (1146, "Table 'ietf_utf8.name_iprdisclosurestatename' doesn't exist")

```

Make sure the two exports have been done before checking out the code.
Firstly,

```
$ export LC_ALL=C
```

Secondly, add the below to the end of /home/YourUser/.bashrc file:

```
# User specific aliases and functions
LANG=en_US.UTF-8
export LANG
```

then check out the code and start the process over again.

Note: 
Should You use another UTF-8 locale, as indicated in the below message. 
```
Make sure you export LANG=en_GB.UTF-8 (or another UTF-8 locale) in your .bashrc
```
You should be able to see the message, after the command './docker/run' is executed. 



## Failed to start database server with other permission denied
If you see lots of permission denied messages and the database server can't be started as well, most likely SELinux makes the access to files failed, in my case, on CentOS 7. 


```
Checking if MySQL base data exists ...
Setting up the 'mysql' user for database file access ...
groupadd: group 'mysqldata' already exists
Checking if MySQL is running ...
[info] MariaDB is stopped..
Starting mysql ...
[FAIL] Starting MariaDB database server: mysqld . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . failed!
Checking if syslog is running ...
[FAIL] rsyslogd is not running ... failed!
Starting syslog ...
[....] Starting enhanced syslogd: rsyslogdrsyslogd: pidfile '/run/rsyslogd.pid' and pid 514 already exist.
If you want to run multiple instances of rsyslog, you need to specify
different pid files for them (-i option).
rsyslogd: run failed with error -3000 (see rsyslog.h or try https://www.rsyslog.com/e/3000 to learn what that number means)
[ ok ady started.
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
Checking if the IETF database exists at /var/lib/mysql/ ...
Creating group entry for GID '1000' ...
groupadd: GID '1000' already exists
Checking that there's a virtual environment for 7.10.1.dev0 ...
Using virtual environment at /opt/home/vagrant/7.10.1.dev0
Activating the virtual python environment ...
Setting up a default settings_local.py ...
cp: cannot stat '/home/vagrant/ietf/src/7.10.1.dev0/docker/settings_local.py': Permission denied
Creating dir /home/vagrant/ietf/src/7.10.1.dev0/test/id/
mkdir: cannot create directory '/home/vagrant/ietf/src/7.10.1.dev0/test/id/': Permission denied

```

Solution:
Add permission to your user home directory:
```
$ chcon -Rt svirt_sandbox_file_t /home/YourUser/
```

## Detailed steps on CentOS 7
Hopefully this link is helpful.
https://flycoolman.com/coding/python/ietf-datatracker-environment-setup/




