# Sprint Coder Setup

## Workflow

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

 * Pick something to work on.  This could be any of the following:
    - something you miss in the datatracker, and would like to add
    - fixing a bug that irks you in particular
    - fixing a bug or implementing an idea from the curated list of [EnhancementIdeas](https://github.com/ietf-svn-conversion/datatracker/wiki/EnhancementIdeas)
   Once you have picked something, please add it to the table on the sprint wiki page (e.g., IETF87Sprint)
   so that other people will know not to pick the same thing to work on, or will know to contact you
   in order to cooperate on it.

 * Do the coding.  Try to write directly to the current models (in */models.py) -- do **not** use the old
   models (in */proxy.py), as these are going away.  If you copy code that does something similar to what
   you want to accomplish, please check that it's not old code written against the old (proxy) models.
   Ask the people running the sprint for advice as needed.

 * **Run the test suite** to make sure that it still passes.
   ```
   v42.42/ $ PYTHONPATH=$PWD ietf/manage.py test
   ```


 * Commit your code to your branch.  Provide a commit message which can be used in the changelog and
   announcement of what's gone into a release.  Indicate which bug your code fixes, using the syntax
   described in [SvnTracHooks](https://github.com/ietf-svn-conversion/datatracker/wiki/SvnTracHooks) -- typically *Fixes issue !#1234*.

 * Fill in the table of completed code on the sprint wiki page (e.g., IETF87Sprint) so that the merge
   master for the sprint knows that your code is ready for merging :-).  Alternatively, you can
   request a merge directly in your commit message, by using a merge request phrase, as described
   in [[CodeRepository](https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository#requestingamergetotrunk)(https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository)].

## Jabber and Email   
   
We have the mailing list "codesprints@ietf.org" to help with coordination and for use during the event. Please make sure you're subscribed before the event starts. More info on the list is available at [https://www.ietf.org/mailman/listinfo/codesprints](https://www.ietf.org/mailman/listinfo/codesprints).

There also is a jabber room at codesprint@conference.resiprocate.org.

## MySQL Configuration

Create a file named settings_local.py in the ietf directory of your SVN checkout and put these lines in it:

```
DATABASES = {
    'default': {
        'NAME': 'ietf_utf8',
        'ENGINE': 'django.db.backends.mysql',
        'USER': 'django_readonly',
        'PASSWORD': '??????', # Contact henrik@levkowetz.com to get the password
        'HOST': 'grenache.tools.ietf.org'
    },
}

# Since the grenache database above is read-only, you also need to have a
# different session backend in order to avoid exceptions due to attempts
# to save session data to the readonly database:
SESSION_ENGINE = "django.contrib.sessions.backends.cache"

CACHE_BACKEND     = 'locmem://'
SERVER_MODE	  = 'development'
DEBUG             = True

# If you need to debug email, you can start a debugging server that just
# outputs whatever it receives with:
#   python -m smtpd -n -c DebuggingServer localhost:1025
EMAIL_HOST = 'localhost'
EMAIL_PORT = 1025
EMAIL_HOST_USER = None
EMAIL_HOST_PASSWORD = None

# Depending upon what cases you work on, the
# server may need to store files locally.  Configuration is
# required to specif the location.  /
# Users/joelhalpern/Documents/ietf_tools/tmpietf is merely an exemplar
# in the following.  You should also make sure the subdirectories exist.
ARCHIVE_PATH = '/Users/joelhalpern/Documents/ietf_tools/tmpietf'
INTERNET_DRAFT_PATH = '%s/draft' % ARCHIVE_PATH
INTERNET_DRAFT_ARCHIVE_DIR = INTERNET_DRAFT_PATH
IDSUBMIT_REPOSITORY_PATH = INTERNET_DRAFT_PATH
RFC_PATH = '%s/rfc/' % ARCHIVE_PATH
IESG_WG_EVALUATION_DIR = '%s/devsync/www6/iesg/evaluation' % ARCHIVE_PATH
IETFWG_DESCRIPTIONS_PATH = '%s/devsync/www6s/wg-descriptions'  % ARCHIVE_PATH 
IPR_DOCUMENT_PATH = '%s/devsync/ietf-ftp/ietf/IPR' % ARCHIVE_PATH
AGENDA_PATH = '%s/devsync/www6s/proceedings' % ARCHIVE_PATH
AGENDA_PATH_PATTERN = AGENDA_PATH + '/%(meeting)s/agenda/%(wg)s.%(ext)s'
CHARTER_PATH = '%s/devsync/ietf-ftp/charter/' % ARCHIVE_PATH
STATUS_CHANGE_PATH = '%s/devsync/ietf-ftp/status-changes/' % ARCHIVE_PATH
CONFLICT_REVIEW_PATH = '%s/devsync/ietf-ftp/conflict-reviews' % ARCHIVE_PATH
NOMCOM_PUBLIC_KEYS_DIR = '%s/nomcom_keys/public_keys' % ARCHIVE_PATH
IDSUBMIT_IDNITS_BINARY = '/Users/joelhalpern/scripts/idnits'
```

(There will already be a settings.py file in that directory that will import
settings_local for you. Setting CACHE_BACKEND will significantly speed up
development when using a remote database backend.)

You will also need to download and install a local copy of idnits.


Alternatively, you can download a snapshot of the database and run against
an instance of mysql installed on your own machine. Details for setting that
up are available on the [SprintDatabase](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintDatabase) page.

If you are using a local database instance, your setting_local.py will look more like

```
DATABASES = {
    'default': {
        'NAME': 'ietf_utf8',
        'ENGINE': 'django.db.backends.mysql',
        'USER': 'ietf',
        'PASSWORD': 'ietf',
    },
}
```
*Note: You'll need to update the user and password to match the user and password you used to set up your database*

## Initial Setup

You can test that everything is ready go do by changing into the IETF directory and issuing a simple admin command:
```
PYTHONPATH=../ python manage.py sql ipr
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
Error: Cannot find 'settings.py' or 'settings_local.py'.
Usually these are in the directory containing 'manage.py'.
```

It's probably because you don't have a local settings file. Create one as described above.

If the command complains about `Error loading MySQLdb module`, be sure to install the python-mysqldb package.  (py27-mysql using MacPorts).

If the command complains about `No module named pytz`, be sure to install the python-tz package.  (py27-tz using MacPorts).

If this doesn't work, and you are running python 2.6.7 or higher, it is possible that the
python egg import support is broken in its handling of PYTHONPATH.  If so, you need to find
the `easy-install.pth` file in either python's `dist-packages` or `system-packages` 
directory, and change a part of the last line (which starts out with 'import sys; new=...'):

Change this part:
```
p=getattr(sys,'__egginsert',0); sys.path[p:p]=new;
```
to instead read
```
p=getattr(sys,'__egginsert',len(os.environ.get('PYTHONPATH','').split(os.pathsep))); sys.path[p:p]=new;
```

Alternatively (this works for Lars, the above setting of `PYTHONPATH` from the command line did not), you can add these two lines to the top of your `manage.py` script:
```
import sys 
sys.path.insert(0, '../')
```


Please note that the SVN checkout comes with its own copy
of Django, and it is important to set the PYTHONPATH variable 
as shown above to make sure that copy of Django is used 
(instead of other versions, such as those coming with your Linux
distribution).


## Running the local development server
```
PYTHONPATH=../ python manage.py runserver
```

If you plan to "Sign In" on any page, there are instructions
at [AuthenticationAuthorization](https://github.com/ietf-svn-conversion/datatracker/wiki/AuthenticationAuthorization) for running your local server
using Apache. If you only want to be able to log in as one
identity, say foo.bar@example.com, you can start the django development server like this:

```
REMOTE_USER=foo.bar@example.com PYTHONPATH=../ python manage.py runserver
```

## Old Perl Scripts

The old perl scripts that we'll be converting can be read at:
```
http://trac.tools.ietf.org/tools/ietfdb/browser/branch/legacy
```
Or, if you'd prefer to check them out into a local tree, you can use subversion:
```
http://svn.tools.ietf.org/svn/tools/ietfdb/branch/legacy/
```
You won't be working in that branch -- it's only to get the old scripts so you can read them.
