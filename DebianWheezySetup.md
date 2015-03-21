
## Setting up Debian 7 Wheezy Laptop

At least following packages are needed:

  * sudo apt-get install subversion
  * sudo apt-get install mysql-client mysql-server
  * sudo apt-get install python-mysqldb
  * sudo apt-get install python-tz
  * sudo apt-get install python-pyquery  (needed if you want to run tests)
  * sudo apt-get install libmysqlclient-dev
  * sudo apt-get install python-pip
  * sudo apt-get install python-dev

Some more might be needed, as I might have had those installed before.

Note: At IETF88 (but not at IETF87), 'decorator' library dependency was added, it seems;

* easy_install decorator

took care of it for me. -Markus
