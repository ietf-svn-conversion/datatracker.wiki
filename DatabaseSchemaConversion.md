# Converting to the new schema

Getting from the old schema to the new schema is a three step process:

 1. Checkout the conversion branch (IolaSchemaConversion):
```
svn co http://svn.tools.ietf.org/svn/tools/ietfdb/branch/iola/conversion
```
 1. Run `python manage.py syncdb` to get the new model schemas into the database; they're currently in `redesign/*/models.py`; you also need to run some South migrations, do that with `python manage.py migrate`.
 1. Run the import scripts that imports data from the old schema into the new. They are in `redesign/importing/`. Note that some of them depend on others being run first, this is documented in the comments near the top (e.g. `import-groups.py` assumes `import-roles.py` has been run). You can run `import-all.sh` or just check it to see the ordering.

Importing the drafts and RFCs can take a long time, if you just need to get the thing running, skip them and instead find yourself the name of a draft or RFC and run
```
python import-document-state.py draft-ietf-foo-bar
```
or 
```
python import-document-state.py rfc1234
```
to just import that document.

All of the scripts are designed to be rerun without ill effects. Thus if a script stops because of an error, you can usually just run it again after fixing the problem and it will overwrite the previously imported data.

## Trying it out

The conversion branch code base is capable of running both the old and the new schema to make testing easier. The setting USE_DB_REDESIGN_PROXY_CLASSES controls whether the new schema is used.

Some of the code has been ported over directly to the new schema, but there is also a great deal of views that make use of an emulation layer which looks like the old models but are in fact using data from the new models. Most of the code for this layer is in redesign/*/proxy.py with a little bit of helper code in the views in some places.

This emulation is basically a giant hack to ease the migration. It is only faithful to the point necessary to get the existing view code to work; where it was deemed too time-consuming to fix the emulation, the old view code has instead been ported (this is the case for all views that change data).
