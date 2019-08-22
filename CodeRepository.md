# Code Repository

The code repository, which you can browse using the 'Browse Source' menu entry
above, is available through SVN.  Anybody can check out the code, but only
the designated committers (currently *Bill Fenner*, *Henrik Levkowetz*,
and *Robert Sparks*) can check in code on trunk/.

The currently deployed code on http://datatracker.ietf.org/ is available as the
latest numbered tag under [tags/](https://github.com/ietf-svn-conversion/datatracker/tags); new work is done either
on a designated branch, (under [branch/](https://github.com/ietf-svn-conversion/datatracker/branches/all) for contractors or [personal/](https://github.com/ietf-svn-conversion/datatracker/branches/all?query=personal)
for individuals).  Maintenance work on the current release is done on the release
branch, which currently is [trunk/](https://github.com/ietf-svn-conversion/datatracker/tree/main).

## Environment Setup

Code Sprint participants and most other people interested in working on Datatracker 
code should follow the steps provided on the [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) page. 

If you need to set up a development environment directly on your hardware, follow 
the information on the [NativeSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/NativeSetup) page. 


## Checking out code

cd to the directory where you want to have the code
subdirectory created, and do one of the following on the command line:

 * To check out your personal branch, you'll do something like this:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/personal/<<yourname>>/<<version>>
 ```

 * To get the latest code on the maintenance branch, which is trunk/, type the following:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/trunk/
 ```

 * To get a development copy of the currently deployed release, get the latest tag
 (5.4.4 here as example) under tags/dev/:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/tags/dev/5.4.4-dev0/
 ```


## Checking in code

When committing code, you can refer to issues in the issue tracker by their
number prefixed by a hash mark ('#').  If you use an issue number with one of 
a set of recognised key phrases, the issue will be updated with the text of your 
commit comment, and also closed if appropriate.  The phrases supported by the 
SVN post-commit-hook are described in [SvnTracHooks](https://github.com/ietf-svn-conversion/datatracker/wiki/SvnTracHooks).  See below for additional 
phrases that can be used used to request a merge.  

Some examples:
```
   svn commit ietf/foo/bar.py -m "Changed to use the right fozboz function instead of frooboz.  Fixes issue #42."
   svn commit ietf/baz.py -m "Partially addresses issue #43, removing redundant code. Also related to #44."
```


## Requesting a merge to trunk

When your code has been tested and is ready for a merge to trunk, commit it to
your branch with a commit message indicating the issue that it fixes and that the
code is ready for merge, using one of the following 'ready for merge' phrases:

 * '`Branch ready for merge`' if all the commits on the branch up to (and
   including) this commit should be merged.

 * '`Commit ready for merge`' if only the current commit is to be merged.

 * '`Range <range-start>:<range-stop> ready for merge`' if several commits
   (but not all of the commits of the branch up to this one) should be included in the merge.
   `<range-start>` is the repository revision before the first commit to be included;
   `<range-stop>` is the revision of the current commit.

Example:
```
   svn commit -m 'Fixed bad URL to IESG state diagram in state help. Fixes #1119. Commit ready for merge.'
```

This will reach the current committers, and the code will be merged to trunk and
released as soon as feasible.


## Long-term use of a development branch

If you are working on a larger project that spans multiple Code Sprints or multiple Datatracker
releases, you need to make sure that your development branch doesn't diverge too much from trunk.
'Too much' in this case means more or less that there are changes to the same piece(s) of code
in your branch, in trunk, and/or in another development branch that might be merged to trunk
before or after yours.

If this happens, there's a fair chance that the maintainer who merges you changes to trunk will
make a mistake when trying to reconcile the overlapping changes, as he doesn't know your new code
as well as you do.

The way to prevent this is to 're-base' your changes when there's a new release:

 * Make a copy of the new release to a new development branch in your tree
 * Merge the changes from your old development branch to the new one based on the new release
 * Continue your development on the new branch
 * Repeat as needed
 * When you're ready for a merge to trunk, you've already taken care of most of the potential
   merge conflicts during your earlier merges, minimizing the changes of merge conflicts.

## Repository backups

The repository is backed up to two other locations every hour.

