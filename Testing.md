# Testing

At the time of writing (October 2009), the test support in the
project consists of the facilities described on this page.

We're doing automated testing using Django's test support 
(see [Testing Django applications](http://docs.djangoproject.com/en/dev/topics/testing/)), with three different types of test cases:

 * Simple URL tests: these tests download a list of URLs (specified
   in file "testurl.list") and check that something reasonable
   is returned (correct return code, no Python exceptions). You can 
   also compare the output with "known-good" version -- the test
   case fetches the same page from both, and does a diff.
   (See further below for instructions.)

 * Python [UnitTests](http://docs.python.org/lib/module-unittest.html): some    
   functionality (such as filling out a form) can't be adequately tested by 
   just fetching an URL. See, for example, [/browser/branch/2.00/ietf/ipr/tests.py ipr/tests.py].

 * Python [DocTests](http://docs.python.org/lib/module-doctest.html): currently
   used only in [/browser/branch/2.00/ietf/idtracker/templatetags/ietf_filters.py idtracker/templatetags/ietf_filters.py] (see [/browser/branch/2.00/ietf/idtracker/tests.py /idtracker/tests.py] for how to tell Django about them).

Whenever you add a new page, you should add at least a simple
URL test for it. 

## Running Tests

To run all tests, just do:

```
$ python manage.py test
```

To run tests for a single application (subdirectory under ietf/), do:

```
$ python manage.py test ipr
```

To compare the output against a known-good version running on localhost port 8080,
do:

```
$ export IETFDB_REF_PREFIX=http://127.0.0.1:8080/
$ python manage.py test ipr
```

Note that if you're running under Django 0.96, you need to have the
patch in [/browser/branch/2.00/test/61b387faabaeb06cea1f7f38ddf0b16bc8581448.patch test/61b387faabaeb06cea1f7f38ddf0b16bc8581448.patch] installed (the test suite will complain
about that if you don't).

