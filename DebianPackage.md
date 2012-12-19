A package has been created to collect the dependencies (both Debian and Python), and to run the ietfdb
project from a python virtualenv.
The package is located at support/ietfdb-base, there is a makefile there to build it.
If placed into a debian apt-get format repository, then dependencies will be loaded along with it.
Otherwise, it can be installed like:
```
$ sudo dpkg -i ietf-ietfdb-base_3.0.20121130.t1320.deb 
$ sudo apt-get -f install 
```

Note that this package has a postinst script which will create /data/pythonenv/IETFDB and download
dependencies into that area.  If /data is not a good place, then please symlink it somewhere else.
