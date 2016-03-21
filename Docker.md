```rst

==============================================###### Datatracker Development in a Docker Container (beta)==============================================


Intro
=====

Docker_ is a toolkit which lets you package software together with its
dependencies in lightweight containers, and run it in isolated virtual
environments.

During and just after IETF-94 I've spent quite a bit of time setting up a docker
image which provides the dependencies needed to run the datatracker, and it's now
available for beta testing.  Hopefully this should make it substantially easier to
get started with datatracker development.

Steps
=====

1. Set up Docker on your preferred platform.  Official installers
   exist for many Linux flavours, OS X, Windows and Cloud services.
   Here's the full `List of Installation Instructions`_.

   Docker containers require the services of an underlying Linux API,
   which means that on OS X and Windows, these have to be provided
   by a virtual machine which runs a minimal Linux image.  The virtual
   machine used on non-Linux platforms is commonly VirtualBox.  On Linux
   kernels with version 3.8 or later, no virtual machine is needed, as
   the docker images can be fully supported with the native kernel
   services.

   Please follow the Docker installations all the way through to 
   successfully running the ``hello-world`` example in a terminal
   window ( ``$ docker run hello-world``).


2. Check out your datatracker branch as usual, in a suitable directory.
   We'll assume ``~/src/dt/`` here, and assume you are ``'coder'`` and the current release is ``'6.17.1.dev0``'::

      ~/src/dt/ $ svn co https://svn.tools.ietf.org/svn/tools/ietfdb/personal/coder/6.17.1.dev0

3. In the checked-out working copy, you'll find a ``docker/`` directory
   and a ``data/`` directory at the top level.  We're first going to set
   up a copy of the MySQL database files under the ``data/`` directory.

   There is a command in the ``docker/`` directory, ``setupdb`` which will
   do this for you, or you can do it manually.

   Either run::

      ~/src/dt/6.8.2.dev0/ $ docker/setupdb

   or do this step-by-step: fetch down a pre-built copy of the datatracker
   database, place it in the ``data`` directory, unpack it, and fix permissions::

      ~/src/dt/6.8.2.dev0/ $ cd data
      ~/src/dt/6.8.2.dev0/data/ $ wget https://www.ietf.org/lib/dt/sprint/ietf_utf8.bin.tar.bz2
      ~/src/dt/6.8.2.dev0/data/ $ tar xjf ietf_utf8.bin.tar.bz2
      ~/src/dt/6.8.2.dev0/data/ $ chmod -R go+rwX mysql


4. In the ``docker/`` directory you'll also find a wrapper script named
   ``'run'``.  We will be using the wrapper to run a pre-built docker
   image fetched from the docker hub::

      ~/src/dt/6.8.2.dev0/ $ docker/run

   This will pull down the latest docker ietf/datatracker-environment image,
   start it up with appropriate settings, map the internal ``/var/lib/mysql/``
   directory to the external ``data/mysql/`` directory where we placed
   the database, set up a python virtualenv for you, install some
   dependencies, and drop you in a bash shell where you can run the
   datatracker.

5. (For Sprint95 at least): There are a few steps to finish setting up the virtual environment and the filesystem::

       (virtual) $ pip install --upgrade -r requirements.txt

   You will either want to manually create the directories for holding the things the datatracker will look for in the filesytem, or use rsync to get a copy. To manually create the structure, and fill things in as you need them (this is fastest)::

       (virtual) $ mkdir data/developers
       (virtual) $ mkdir data/developers/ietf-ftp
       (virtual) $ mkdir data/developers/ietf-ftp/internet-drafts
       (virtual) $ mkdir data/developers/ietf-ftp/rfc
       (virtual) $ mkdir data/developers/ietf-ftp/charter
       (virtual) $ mkdir data/developers/ietf-ftp/status-changes
       (virtual) $ mkdir data/developers/ietf-ftp/conflict-reviews
       (virtual) $ mkdir data/developers/www6s
       (virtual) $ mkdir data/developers/www6s/staging
       (virtual) $ mkdir data/developers/www6s/wg-descriptions
       (virtual) $ mkdir data/developers/www6s/proceedings
       (virtual) $ mkdir data/developers/www6/
       (virtual) $ mkdir data/developers/www6/iesg
       (virtual) $ mkdir data/developers/www6/iesg/evaluation

   Alternatively, to use rsync to create the structure and get the current files (warning - this takes about 3 Gb) ::

       (virtual) $ rsync rsync.ietf.org::developers data/developers/

   In either case, you will also need to create a place for the datatracker to put newly generated nomcom keys::

       (virtual) $ mkdir data/nomcom_keys
       (virtual) $ mkdir data/nomcom_keys/public_keys
       
   Place the following in ietf/settings_local.py::

       SECRET_KEY = 'jzv$o93h_lzw4a0%0oz-5t5lk+ai=3f8x@uo*9ahu8w4i300o6'

       DATABASES = {
           'default': {
               'NAME': 'ietf_utf8',
               'ENGINE': 'django.db.backends.mysql',
               'USER': 'django',
               'PASSWORD': 'RkTkDPFnKpko',
               },
           }

       DATABASE_TEST_OPTIONS = {
           'init_command': 'SET storage_engine=InnoDB',
           }

       IDSUBMIT_IDNITS_BINARY = "/usr/local/bin/idnits"

       ARCHIVE_PATH = './data/developers'
       INTERNET_DRAFT_PATH = '%s/ietf-ftp/internet-drafts' % ARCHIVE_PATH
       INTERNET_DRAFT_ARCHIVE_DIR = INTERNET_DRAFT_PATH
       INTERNET_ALL_DRAFTS_ARCHIVE_DIR = INTERNET_DRAFT_PATH
       IDSUBMIT_REPOSITORY_PATH = INTERNET_DRAFT_PATH
       IDSUBMIT_STAGING_PATH = '%s/www6s/staging/'% ARCHIVE_PATH
       RFC_PATH = '%s/ietf-ftp/rfc/' % ARCHIVE_PATH
       IESG_WG_EVALUATION_DIR = '%s/www6/iesg/evaluation' % ARCHIVE_PATH
       IETFWG_DESCRIPTIONS_PATH = '%s/www6s/wg-descriptions'  % ARCHIVE_PATH 
       IPR_DOCUMENT_PATH = '%s/ietf-ftp/ietf/IPR' % ARCHIVE_PATH
       DOCUMENT_PATH_PATTERN = '%s/ietf-ftp/{doc.type_id}/' % ARCHIVE_PATH
       AGENDA_PATH = '%s/www6s/proceedings' % ARCHIVE_PATH
       AGENDA_PATH_PATTERN = AGENDA_PATH + '/%(meeting)s/agenda/%(wg)s.%(ext)s'
       CHARTER_PATH = '%s/ietf-ftp/charter/' % ARCHIVE_PATH
       STATUS_CHANGE_PATH = '%s/ietf-ftp/status-changes/' % ARCHIVE_PATH
       CONFLICT_REVIEW_PATH = '%s/ietf-ftp/conflict-reviews' % ARCHIVE_PATH
       NOMCOM_PUBLIC_KEYS_DIR = '/%s/nomcom_keys/public_keys/' % ARCHIVE_PATH

   Note that this forces the draft repository and draft archive to be the same directory. Feel free to separate them if you are already keeping a full copy of the draft archive separately (or want to mirror it into data from rsync.ietf.org::id-archive (about 6Gb)).

   Depending on what you are going to work with, you may later need to obtain the dot and pyang binaries and tell the datatracker where they are by adding this to your setting_local.py (paths here are examples only)::

       DOT_BINARY = '/opt/local/bin/dot'
       UNFLATTEN_BINARY= '/opt/local/bin/unflatten'
       PS2PDF_BINARY = '/opt/local/bin/ps2pdf'
       IDSUBMIT_PYANG_COMMAND = '/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/pyang -p %(workdir)s --verbose --ietf  %(model)s' 

   Finally, generate the draft and group alias files::

       (virtual) $ ietf/bin/generate-wg-aliases
       (virtual) $ ietf/bin/generate-draft-aliases

6. You are now ready to run the tests::

      (virtual) $ ietf/manage.py test --settings=settings_sqlitetest

   and then start the dev server::

      (virtual) $ ietf/manage.py runserver 0.0.0.0:8000

   Note the IP address ``0.0.0.0`` used to make the dev server bind
   to all addresses.  The internal port 8000 has been mapped to port
   8000 externally, too.  In order to find the IP address of the
   VirtualBox, run ``'$ docker-machine ip'`` *outside* the virtual
   environment::

      ~/src/dt/6.8.2.dev0/ $ docker-machine ip
      192.168.59.103

      ~/src/dt/6.8.2.dev0/ $ open http://192.168.59.103:8000/


..  _Docker: https://www.docker.com/
..  _`List of Installation Instructions`: https://docs.docker.com/v1.8/installation/
..  _VirtualBox: https://www.virtualbox.org/



```
