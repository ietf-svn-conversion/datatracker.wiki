As of Summer 2012, with a newly installed copy of Lion, the following steps were sufficient to create a working development environment using a local database

* Install XCode, and the command line tools optional package
* Install MacPorts
* port install subversion
* port install mysql5 and mysql5-server
* create /etc/my.cnf and put this in it
```
[mysqld]
max_allowed_packet=16M
```
* Edit /Library/LaunchDaemons/org.macports.mysql5.plist and set Disabled to false so that mysqld runs at boot time. Then use launchctl to start mysql now.
```
launchctl load /Library/LaunchDaemons/org.macports.mysql5.plist
```
* Follow the instructions printed during the install of mysql5-server to create the initial mysql database
* port install python27 and py27-mysql
* port install py27-pip
* pip-2.7 install pytz
* pip-2.7 install pyquery (NOTE: This actually resulted in errors much later in the week - running the full test suite resulted in some failed lxml parses. Installing pyquery from ports avoided the error.)
* Follow the instructions at [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) and [SprintDatabase](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintDatabase) to install a local copy of the database and checkout your working copy of the datatracker code. Wherever those instructions say to invoke python, use python2.7
