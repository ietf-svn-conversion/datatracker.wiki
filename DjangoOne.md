# Running Datatracker with Django 1.1

This page is out-of-date; moving to Django 1.x was completed
in December 2009.

--------

These instructions are valid as of November 2009; they will
become obsolete once we've permanently moved to Django 1.x. 

First, test that everything works correctly under 0.96:
```
PYTHONPATH=~/Django-0.96.5/ python manage.py test announcements
```

Then, go up two levels (here "pasi" is the name of the
directory created when you checked out; "ietf" is under that),
make a copy of the tree, and run the conversion script:

```
rm -rf pasi-1x
cp -R pasi pasi-1x
cd pasi-1x/ietf
python bin/convert-096.py
```

(You will be running these commands often, so it's useful
to save them as a shell script)

Run basic test case:
```
PYTHONPATH=~/Django-1.1/ python manage.py test announcements
```

If everything works, you can now work with 1.1!

```
PYTHONPATH=~/Django-1.1/ python manage.py runserver 0.0.0.0:8080
```

When you edit the source code, usually you'd do that under
the original (not converted) directory, and then re-run
the commands above. Do not run "svn commit" under the converted source tree!
