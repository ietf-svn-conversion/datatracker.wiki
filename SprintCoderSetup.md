# Sprint Coder Setup

** This page provides instructions for setting up a development environment using [Docker](https://docker.io/).
If you need to set the environment locally, check out [NativeSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/NativeSetup).
Native setup is however not the recommended way to set up for sprint coding. **


## Intro

[Docker](https://docker.io/) is a toolkit which lets you package software together with its
dependencies in lightweight containers, and run it in isolated virtual
environments.

The docker image is available from 
https://hub.docker.com/r/ietf/datatracker-environment/,
but there are still preliminary steps needed to set up the database -- just pulling the image
won't get you a complete working datatracker environment.  Here are the steps:

## Setup Steps

 * Set up Docker on your preferred platform.  Official installers
   exist for many Linux flavours, OS X, Windows and Cloud services, and can be found at the [Docker Store](https://store.docker.com/search?offering=community&type=edition). The free version (CE, Community Edition) is fine.
   


   Please follow the Docker installation all the way through to 
   successfully running the `hello-world` example in a terminal
   window ( `$ docker run hello-world`).

 * Install or verify `subversion`.  You will need subversion 1.8.0 or later
   on your platform in order to check out the repository.

 * Check your email for a notification about the personal branch that has
   been created for you to work in. The personal branches are created based
   on your signup on the the sprint signup page. If you signed up ahead
   of time, you probably received an email notification during the week
   leading up to the code sprint; if you just popped in without prior
   signup, please let the people running the sprint know so that they can
   push the button on the script that reads the signup page and creates
   your personal branch. 

 * Check out your datatracker branch as usual, in a suitable directory.
   We'll assume `~/src/dt/` here, and assume you are `'coder'` and the current release is `'6.81.4.dev0`':
   ```
      ~/src/dt/ $ svn co https://svn.tools.ietf.org/svn/tools/ietfdb/personal/coder/6.81.4.dev0
   ```
   If your host machine uses a locale in which dates may contain UTF-8
   characters, the `ietf/__init__.py` file may contain characters with
   a non-ASCII encoding. To fix this, `export LC_ALL=C` before checkout.

 * In the checked-out working copy, you'll find a `docker/` directory
   and a `data/` directory at the top level.  We're first going to set
   up a copy of the MySQL database files under the `data/` directory.
   There is a command in the `docker/` directory, `setupdb` which will
   do this for you, or you can do it manually.
   Either run:
   ```
      ~/src/dt/6.81.4.dev0/ $ ./docker/setupdb
   ```
   or do this step-by-step: fetch down a pre-built copy of the datatracker
   database, place it in the `data` directory, unpack it, and fix permissions:
   ```
      ~/src/dt/6.81.4.dev0/ $ cd data
      ~/src/dt/6.81.4.dev0/data/ $ wget https://www.ietf.org/lib/dt/sprint/ietf_utf8.bin.tar.bz2
      ~/src/dt/6.81.4.dev0/data/ $ tar xjf ietf_utf8.bin.tar.bz2
      ~/src/dt/6.81.4.dev0/data/ $ chmod -R go+rwX mysql
   ```

 * In the `docker/` directory you'll also find a wrapper script named
   `'run'`.  We will be using the wrapper to run a pre-built docker
   image fetched from the docker hub:
   ```
      ~/src/dt/6.81.4.dev0/ $ ./docker/run
   ```
   This will pull down the latest docker ietf/datatracker-environment image,
   start it up with appropriate settings, map the internal `/var/lib/mysql/`
   directory to the external `data/mysql/` directory where we placed
   the database, set up a python virtualenv for you, install some
   dependencies, and drop you in a bash shell where you can run the
   datatracker.

 * Note that the new shell in the virtual machine is started in your home
   directory. Change directory (cd) to your checked out copy of the datatracker
   source.
   ```
       (virtual) $ cd <wherever you checked out your working copy to>
   ```

 * Start by making sure you have fresh and current copies of the dependencies:
   ```
       (virtual) $ pip install --upgrade -r requirements.txt
   ```
   Note: An older version of pip is used (9.0.1). You can ignore the 
   recommendation to upgrade.

 * (Optional) When you get to this point, and also every time you return to 
   the docker image after some time has elapsed, you may want to download and
   load the latest database dump.  The `docker/setupdb` step gives you a
   basic copy of the database, but that copy isn't updated as often as the daily
   snapshots.  During Sprint Saturdays that copy is usually fresh enough, but
   otherwise you should consider updating it.  To download and load the
   latest daily snapshot, run:
   ```
       (virtual) $ ./docker/updatedb
   ```
   This command will take some time to run; it will first download the latest available
   daily snapshot, and then load that into the database.  It should take between 5 and
   10 minutes in total, if you have decent connectivity, and are running on reasonably
   new hardware (this statement has a timestamp of Mar-2017).
   
 * Make sure the migrations have all been run against the database:
   ```
       (virtual) $ ./ietf/manage.py migrate
   ```
   This step may throw some warning messages about not being to apply patches, but those can be ignored (will be fixed in the next version of the docker image).

 * You are now ready to run the tests:
   ```
      (virtual) $ ./ietf/manage.py test --settings=settings_sqlitetest
   ```
 * Then start the dev server:
   ```
      (virtual) $ ./ietf/manage.py runserver 0.0.0.0:8000
   ```
   or you can run this in a separate terminal window:
   ```
      ~/src/dt/6.81.4.dev0/ $ ./docker/devserver
   ```
   '''This, and the mailserver command have an issue - if you use ctrl-C to stop the server, it only disconnects 
   from the virtual machine - the command it has run is still running, and you need to go into a shell in the 
   virtual machine to stop it.'''
   Note the IP address `0.0.0.0` used to make the dev server bind
   to all addresses.  The internal port 8000 has been mapped to port
   8000 externally, too.  If you are using a recent native Docker for
   Mac or Docker for Windows install, you will find the datatracker
   on localhost:8000:
   ```
      ~/src/dt/6.81.4.dev0/ $ open http://localhost:8000/
   ```
   If you are running an older install of Docker,
   you may have to find the IP address of the VirtualBox which provides
   the virtual environment.  If so, run `'$ docker-machine ip'` *outside*
   the virtual environment:
   ```
      ~/src/dt/6.81.4.dev0/ $ docker-machine ip
      192.168.59.103

      ~/src/dt/6.81.4.dev0/ $ open http://192.168.59.103:8000/
   ```

 * (Optional) Your local version of Datatracker does not actually send 
   email messages. If you are testing email functionality, you can see what
   would have been sent by running the following in a separate terminal 
   window:
   ```
      ~/src/dt/6.81.4.dev0/ $ ./docker/mailserver
   ```
   Any emails generated will print to the terminal window. 

 * The container has empty directories to hold the files the datatracker uses. You'll find them under data/developers. You can put files in the directories individually if and when you need them. (For instance, you can put drafts in data/developers/ietf-ftp/internet-drafts one at a time to see them displayed on the document's main page in your test instance - otherwise, you'll simply get a "cannot read" message.) Alternatively, you can  use rsync to get all of the current files (warning - this takes about 3 Gb):
   ```
       # only if you have the space and time:
       (virtual) $ rsync -avz rsync.ietf.org::developers/ data/developers/
   ```
   Note that the settings_local.py this container provides forces the draft repository and draft archive to be the same directory. Feel free to separate them if you are already keeping a full copy of the draft archive separately (or want to mirror it into data from rsync.ietf.org::id-archive (about 6Gb)).
  
 * Depending on what you are going to work on, you may later need to obtain the dot and pyang binaries and tell the datatracker where they are by adding this to your setting_local.py (paths here are examples only):
   ```
       DOT_BINARY = '/opt/local/bin/dot'
       UNFLATTEN_BINARY= '/opt/local/bin/unflatten'
       PS2PDF_BINARY = '/opt/local/bin/ps2pdf'
       SUBMIT_PYANG_COMMAND = ('/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/pyang'
                                 '-p %(workdir)s --verbose --ietf  %(model)s' )
   ```


## Workflow

 * Pick something to work on.  This could be any of the following:
    - something you miss in the datatracker, and would like to add
    - fixing a bug that irks you in particular
    - fixing a bug or implementing an idea from the curated list of [EnhancementIdeas](https://github.com/ietf-svn-conversion/datatracker/wiki/EnhancementIdeas)
   Once you have picked something, please add it to the table on the sprint wiki page (e.g., IETF87Sprint)
   so that other people will know not to pick the same thing to work on, or will know to contact you
   in order to cooperate on it.

 * Do the coding. Talk with your fellow sprinters about what you're doing. Ask for advice as needed. Whenever possible,
   please add tests to cover the code you've added.

 * **Run the test suite** to make sure that it still passes.
   ```
       (virtual) $ ./ietf/manage.py test --settings=settings_sqlitetest
   ```


 * Commit your code to your branch.  Provide a commit message which can be used in the changelog and
   announcement of what's gone into a release.  Indicate which bug your code fixes, using the syntax
   described in [SvnTracHooks](https://github.com/ietf-svn-conversion/datatracker/wiki/SvnTracHooks) -- typically *Fixes issue !#1234*.  Also, if your commit is ready to
   merge, indicate this with the phrase *Commit ready for merge*.  The merge request phrases are
   also described in [[CodeRepository](https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository#requestingamergetotrunk)(https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository)].  Some examples:

   ```
      svn commit ietf/foo/bar.py -m "Changed to use the right fozboz function instead of frooboz.\
        Fixes issue #42.  Commit ready for merge."

      svn commit ietf/baz.py -m "Partially addresses issue #43, removing redundant code. Also related to #44."
   ```

## Jabber and Email   
   
We have the mailing list "codesprints@ietf.org" to help with coordination and for use during the event. Please make sure you're subscribed before the event starts. More info on the list is available at [https://www.ietf.org/mailman/listinfo/codesprints](https://www.ietf.org/mailman/listinfo/codesprints).

There also is a jabber room at codesprint@jabber.ietf.org.


## **RUN THE TESTS**

Before doing anything else, while your current directory is the one above the ietf directory, make sure that one of the following commands runs to completion without errors:
```
 $ ./ietf/manage.py test --settings=settings_sqlitetest
 or
 $ ./ietf/manage.py test --settings=settings_sqlitetest -v 3    # for more verbose output
```
If you see any errors or failures, you probably have a configuration problem or are missing a required python module.
If it's not obvious what to do to correct the problem, please ask for help. The [Troubleshooting](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetupTroubleshooting#) page may provide some hints. Once you resolve the problem, consider adding a new hint on that page.

A specific subset of test cases containing a failure can be re-run without re-running all of the test cases using (for example):
```
 $ ./ietf/manage.py test --settings=settings_sqlitetest -v 3 ietf.submit.tests.SubmitTests
```

## Running the local development server
```
 $ python manage.py runserver
```

You can sign in with any valid username using the password 'password'. Signing out will allow you to sign in with a different username. Trying your new code out as people with different roles will help find issues early.
