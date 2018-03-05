# Code Repository

The code repository (which you can browse using the 'Browse Source' menu entry
above) is available through SVN.  Anybody can check out the code, but only
the designated committers (currently *Bill Fenner*, *Henrik Levkowetz*,
and *Robert Sparks*) can check in code on trunk/.

The currently deployed code on http://datatracker.ietf.org/ is available as the
latest numbered tag under [tags/](https://github.com/ietf-svn-conversion/datatracker/tags); new work is done either
on a designated branch, (under [branch/](https://github.com/ietf-svn-conversion/datatracker/branches/all) for contractors or [personal/](https://github.com/ietf-svn-conversion/datatracker/branches/all?query=personal)
for individuals).  Maintenance work on the current release is done on the release
branch, which currently is [trunk/](https://github.com/ietf-svn-conversion/datatracker/tree/main).

## Checking out code

In order to check out the django code to work on, make sure you have a SVN
client installed, cd to the directory where you want to have the code
subdirectory created, and do this on the command line, or the equivalent in
whatever GUI client you're using.

Each sprint participant will get their own branch to work in.  The workflow is roughly as follows:

 * Check your email for a notification about the personal branch that has been created for you to
   work in.  The personal branches are created based on your signup on the the sprint signup page.
   If you signed up ahead of time, you probably received an email notification during the week
   leading up to the code sprint; if you just popped in without prior signup, please let the
   people running the sprint know so that they can push the button on the script that reads the
   signup page and creates your personal branch.

 * Check out your personal branch.  You'll do something like this:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/personal/<<yourname>>/<<version>>
 ```

 If you for some reason want to check out a different branch than your personal branch,
 you can get the latest code on the maintenance branch, which is trunk/:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/trunk/
 ```

 To get a development copy of the currently deployed release, get the latest tag
 (5.4.4 here as example) under tags/dev/:

 ```
   svn co http://svn.tools.ietf.org/svn/tools/ietfdb/tags/dev/5.4.4-dev0/
 ```


## Checking in code

When committing code, you can refer to issues in the issue tracker by their
number prefixed by a hash mark ('#').  If you use an issue number with one of
a set of recognised key phrases, the issue will be updated with the text of
your commit comment, and also closed if appropriate.  The phrases supported
by the SVN post-commit-hook are described in [SvnTracHooks](https://github.com/ietf-svn-conversion/datatracker/wiki/SvnTracHooks).  (But see below,
too, for additional phrases used to request a merge).  Some examples:


```
  
   svn commit ietf/foo/bar.py -m "Changed to use the right fozboz function instead of frooboz.  Fixes issue #42."
   svn commit ietf/baz.py -m "Partially addresses issue #43, removing redundant code. Also related to #44."
```


## Requesting a merge to trunk

When you have code which is tested and ready for a merge to trunk, then commit it to
your branch with a commit message which is understandable also if you don't see the
committed code, and which indicates the issue it fixes and an indication that the
code is ready for merge, either `Branch ready for merge` or `Commit ready for merge`.

Example:
```
   svn commit -m 'Fixed bad URL to IESG state diagram in state help. Fixes #1119. Commit ready for merge.'
```

The 'ready for merge' phrases are used as follows:

 * Use the phrase '`Branch ready for merge`' if all the commits on the branch up to (and
   including) this commit should be merged.
 * Use the phrase '`Commit ready for merge`' if only the current commit is to be merged.
 * Use the phrase '`Range <range-start>:<range-stop> ready for merge`' if several commits
   (but not all of the commits of the branch up to this one) should be included in the merge.
   `<range-start>` is the repository revision before the first commit to be included;
   `<range-stop>` is the revision of the current commit.

This will reach the current committers, and the code will be merged to trunk and
released as soon as feasible.


## Long-term use of a development branch

If you are working on a larger project that spans multiple Code Sprints or multiple datatracker
releases, you need to make sure that your development branch doesn't diverge too much from trunk.
'Too much' in this case means more or less that there are changes to the same piece(s) of code
in your branch, in trunk, and/or in another development branch that might be merged to trunk
before or after yours.

If this happens, there's a fair change that the maintainer who merges you changes to trunk will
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

