# Sprint Coder Setup

### Reference information

Each sprint participant will get their own branch to work in. You'll do something like this to check it out:

```
svn co http://svn.tools.ietf.org/svn/tools/ietfdb/sprint/76/yourname
```

We have the mailing list "codesprints@ietf.org" to help with coordination and for use during the event. Please make sure you're subscribed before the event starts. More info on the list is available at [https://www.ietf.org/mailman/listinfo/codesprints](https://www.ietf.org/mailman/listinfo/codesprints).

There also is a jabber room at codesprint@conference.resiprocate.org.

### MySQL Configuration

```
DATABASE_ENGINE   = 'mysql'
DATABASE_NAME     = 'ietf'
DATABASE_USER     = 'ietf'
DATABASE_PASSWORD = 'ietf'
DATABASE_HOST     = 'merlot.tools.ietf.org'
DATABASE_PORT     = ''
```

Create a file named settings_local.py in the ietf directory of your SVN checkout and put the above lines in it.
(There will already be a settings.py file in that directory that will import
settings_local for you).


### Initial Setup
You can test that everything is ready go do by changing into the IETF directory and issuing a simple admin command:
```
python manage.py sql ipr
```

You should see a series of database table definitions:
```
BEGIN;
CREATE TABLE `ipr_updates` (
    `id` integer NOT NULL PRIMARY KEY,
    `ipr_id` integer NOT NULL,
etc.
```

If you get an error like this:
```
Traceback (most recent call last):
  File "manage.py", line 11, in <module>
    from django.core.management import execute_manager
ImportError: No module named django.core.management
```

Then you don't have Django in your PYTHONPATH; something like "export PYTHONPATH=~/Django-0.96.5/" should help.

If you get an error like this:
```
Error: Cannot find 'settings.py' or 'settings_local.py'.
Usually these are in the directory containing 'manage.py'.
```

It's probably because you don't have a local settings file. Create one as described above.

### Old Perl Scripts

The old perl scripts that we'll be can be read at:
```
http://trac.tools.ietf.org/tools/ietfdb/browser/branch/legacy
```
Or, if you'd prefer to check them out into a local tree, you can use subversion:
```
http://svn.tools.ietf.org/svn/tools/ietfdb/branch/legacy/
```
You won't be working in that branch -- it's only to get the old scripts so you can read them.

### Setting up your environment to run django scripts from the command line

When you run Django scripts from command line, your PYTHONPATH needs to point
to your branch (the "ietf" directory should be under what you put in PYTHONPATH).
For example:

```
$ export PYTHONPATH=~/Django-0.96.5/:~/tracker/pasi/ 
$ python -m ietf.idindex.generate_all_id_txt > all_id.txt
```

### Setting up your environment to run the datatracker with Django 1.1

For the IETF 76 work, converting the datatracker to run with Django 1.1, you
need to follow the instructions on the [DjangoOne](https://github.com/ietf-svn-conversion/datatracker/wiki/DjangoOne) page.


