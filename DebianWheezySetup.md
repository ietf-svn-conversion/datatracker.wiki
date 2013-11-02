
## Setting up Debian 7 Wheezy Laptop

At least following packages are needed:

  * apt-get install subversion
  * apt-get install mysql-client mysql-server
  * apt-get install python-mysqldb
  * apt-get install python-tz
  * apt-get install python-pyquery  (needed if you want to run tests)

Some more might be needed, as I might have had those installed before.

Note: At IETF88 (but not at IETF87), 'decorator' library dependency was added, it seems;

* easy_install decorator

took care of it for me. -Markus
