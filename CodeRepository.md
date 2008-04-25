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

When committing code, you can refer to issues in the issue tracker by their
number prefixed by a hash mark ('#').  If you use an issue number with one of
a set of recognised key phrases, the issue will be updated with the text of
your commit comment, and also closed if appropriate.  The phrases supported
by the SVN post-commit-hook are:

 **Updating issue and closing it:**

 * Fix
 * Fix For
 * Fixes
 * Closes

Example:
```
   svn commit -m "Fixes #42, using the right fozboz function instead of frooboz"
```

 **Updating an issue:**

 * Addresses
 * References
 * Refs
 * Re
 * Relates To
 * Related To
 * See

Example:
```
   svn commit -m "Addresses issue #43, removing redundant code. Related to #44."
```


## Repository backups

The repository is backed up to two other locations every hour.

