# Converting to the new schema

Before you begin, make sure you got data from old schema loaded in a local MySQL. Then getting from the old schema to the new schema consists of these steps:

 1. Checkout the conversion branch (IolaSchemaConversion):
```
svn co http://svn.tools.ietf.org/svn/tools/ietfdb/branch/iola/conversion
```
 1. The new data will end up in a new database "ietf_new". So you need to grant access to it. Run `mysql` and type:
```
grant all privileges on ietf_new.* to ietf@localhost;
grant all privileges on test_ietf_new.* to ietf@localhost;
flush privileges;
create database ietf_new;
```
    (Please note that the repository version of ietf/settings.py ships without a
    password setting, and the stanza above also doesn't set any password.  In a
    production setting you should probably set a password for the database with
    ` set password for ietf@localhost = password("<PASSWORD>"); ` (replace
    '<PASSWORD>' with your actual password) and set up
    a DATABASES = {} structure in your settings_local.py to define the databases
    with password settings.)

 1. Run `python manage.py syncdb --noinput --all` inside the "ietf/" subdirectory to get the new model schemas into the new database.
 1. Run the import scripts that import data from the old database into the new. They are in `redesign/importing/`. The easiest way to import everything is running the `import-all.sh` script.

Importing the drafts and RFCs can take a long time, if you just need to get the thing running, skip them and instead find yourself the name of a draft or RFC and run
```
python import-docs.py draft-ietf-foo-bar
```
or 
```
python import-docs.py rfc1234
```
to just import that document.

All of the scripts are designed to be rerun without ill effects. Thus if a script stops with an error, you can usually run it again after fixing the problem and it will overwrite the previously imported data.

## Trying it out

The conversion branch code base is capable of running both the old and the new schema to make testing easier. The setting `USE_DB_REDESIGN_PROXY_CLASSES` in `settings.py`controls whether the new schema is used.

Some of the code has been ported over directly to the new schema, but there are also a great deal of views that make use of an emulation layer that pretends to be the old models but are in fact using data from the new models. Most of the code for this layer is in redesign/*/proxy.py with a little bit of helper code in the views in some places.

This emulation is basically a giant hack to ease the migration. It is only faithful to the point necessary to get the existing view code to work; where it was deemed too time-consuming to fix the emulation, the old view code has instead been ported (this is the case for all views that change data).
