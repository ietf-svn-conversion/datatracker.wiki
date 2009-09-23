# Sprint Coder Setup

### Reference information

Each sprint participant will get their own branch to work in. You'll do something like this to check it out:

```
svn co http://svn.tools.ietf.org/svn/tools/ietfdb/sprint/75/yourname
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
Error: Can't find the file 'settings.py' in the directory containing './manage.py'. It appears you've customized things.
You'll have to run django-admin.py, passing it your settings module.
(If the file settings.py does indeed exist, it's causing an ImportError somehow.)
```
It's probably because you don't have a local settings file. You can get started by creating a basically empty one:
```
echo '#' > settings_local.py
```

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

You'll need a couple of environment variables:
```
export PYTHONPATH=(path to your branch - the ietf directory should be in what you put here)
export DJANGO_SETTINGS_MODULE=ietf.settings
```
