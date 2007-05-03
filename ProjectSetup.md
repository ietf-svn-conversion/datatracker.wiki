[[PageOutline(2)]]

# Project Setup

## Access Control

During development, this Trac installation and the source code repository is under
access control.  Of course, if you read this, you probably already have
gotten yourself a login and password for the tools servers by using
the [/newlogin Password Manager] ,;-)

## Checking out the Source Code

We assume you've installed [Django](http://www.djangoproject.org/).

The source is stored in a SVN ([Subversion](http://svnbook.red-bean.com/)) 
repository on merlot.tools.ietf.org.

You check out the code the first time by going to the directory where you
want to place your project source directory, and do
```
svn checkout http://merlot.tools.ietf.org/svn/tools/ietfdb ietfdb
```

You should be asked to provide username and password if this is the first
checkout from merlot.tools.ietf.org.  Use the same username and password
you use to access this Trac wiki and issue-tracker.

That should give you a new directory 'ietfdb' with a subdirectory 'ietf'
that holds the django project code.

(If you don't want this double directory hierarchy, you can do for instance
```
svn checkout svn co http://merlot.tools.ietf.org/svn/tools/ietfdb/ietf ietfdb
```
instead, only checking out the ietf/ subdirectory, which currently holds
everything, and naming the created directory 'ietfdb'.)

Then cd into the directory that holds the code.  Further svn operations
(updating your checkout with new stuff from the repository, or checking
in your code) is done from within the directories created by the checkout
operation:
```
svn update
svn add FILENAME
svn commit OPTIONAL-FILENAMES
```

You can browse the code in the repository, checkins, diffs etc. by following
the Browse_Source link in the menu above.

## Running django from the source tree

 * Check out source
 * cd to the ietf directory
 * Create settings_local.py - it needs at least a SECRET_KEY= setting (run "django-admin.py startproject foo" and take it from foo/settings.py if you don't have another way)
 * run "python manage.py runserver"; it will default to binding to localhost only, if you want to bind to a public address try "python manage.py runserver 0.0.0.0:9876"
   * alternately, configure a real server to talk to fastcgi, etc. or use mod_python

## Work Status

Each cgi script which needs to be converted has been added as a task to the
ticket system of this Trac instance, and each group of scripts which together
make up an application has been collected into a Milestone.  You can see an
overview of the status of all milestones by going to the 
[/tools/ietfdb/roadmap Roadmap] (see the Roadmap link in the menu above) or
by looking at a report: {6} (see the View_Tickets link in the menu above).

To start working on a rewrite, pick a task from one of the milestones which
has status *new*, and assign it to yourself.  That will prevent two people
from working on the same thing.

Use email and jabber liberally to communicate with the other people in the
project.  Jabber addresses:

   Bill:   fenner@gmail.com

   Henrik: henrik@levkowetz.com or levkowetz@gmail.com

   Michael: homin1972@gmail.com

   Vid: vidluther@gmail.com

