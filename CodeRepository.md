# Code Repository

The code repository (which you can browse using the 'Browse Source' menu entry
above) is available through SVN.  Anybody can check out the code, but only
the designated committers (currently *Bill Fenner* and *Henrik Levkowetz*)
can check in code.

The currently deployed code on http://datatracker.ietf.org/ is available as the
latest numbered tag under '/tags'; new work is done either on a designated branch,
(under '/branch') or on the trunk.  Maintenance work on the current release is
done on the release branch, which currently is '/branch/2.00'.

## Checking out code

In order to check out the django code to work on, make sure you have a SVN
client installed, cd to the directory where you want to have the code
subdirectory created, and do this on the command line, or the equivalent in
whatever GUI client you're using.

To get trunk:
```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/trunk/
```

To get the latest code on the maintenance branch:
```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/branch/2.00/
```

To get the currently deployed release, get the latest tag (2.06 here as example):
```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/tags/2.06/
```


## Checking in code

Contact Bill or Henrik about this.

## Repository backups

The repository is backed up to two other locations every hour.

