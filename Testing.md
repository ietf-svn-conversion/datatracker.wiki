# Testing

[[PageOutline(2)]]

At the time of writing (repository revision 96b1f822abab7eedcf36bbe40393295b4c6d291c) the test support in the
project consists of the facilities described on this page.

## Django's Built-In Test Support

Django has some test support built in.  If you place Python 
[UnitTests](http://docs.python.org/lib/module-unittest.html) or Python 
[DocTests](http://docs.python.org/lib/module-doctest.html) in any Django
application's models.py file, Django will find it up and run it if you
do 
```
 $ python manage.py test
```

However (**Important!**) a bug in Django 0.96 prevents us from using
this directly, but a workaround is available through the
source:trunk/test/run file.  See below under Command Line Testing.

You can also add a `tests.py` file in the application directory, and
any unit tests and doctests found there will also be found and run by
the same mechanism.

More about this on djangoproject.org:
[Testing Django applications](http://www.djangoproject.com/documentation/testing/)

## Automatic URL Testing

For this project, an automatic URL retrieval facility has been added in
a top-level tests.py file (source:trunk/ietf/tests.py).  This will go
through all parameterless URLs found in an urls.py file, and if no other
URL test has been specified for it, a simple retrieval test will be done.
More about this on the [UrlTest](https://github.com/ietf-svn-conversion/datatracker/wiki/UrlTest) page.

## Specified URL Testing

In order to specify that the content of a Django URL should match the
content of another (legacy) URL, a mechanism has been set up which lets
you specify the new and old URL in a simple text file, and retrieval and
diff testing will be done.  It is also possible to specify non-200 HTTP
return codes for verification.  More about this also on the [UrlTest](https://github.com/ietf-svn-conversion/datatracker/wiki/UrlTest) page.

## [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) Testing

Each commit to the [source code repository](https://github.com/ietf-svn-conversion/datatracker/) will trigger the running
of a full test suite in a [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot), with the results available on the
[/tools/ietfdb/wiki/buildbot [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) page].  This ensures that unexpected
breakage will be visible as soon as possible after committing new code.
More about the buildbot on the [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) page.

## Command Line Testing

Because of a bug in Django 0.96, a patched version of Django is needed to
run Django's `manage.py test`.  The source:trunk/test/run script will
set up a patched Django which can run the tests, and also adds the ability
to run individual URL tests, rather than the full set of more than 200
tests at the time of this writing (96b1f822abab7eedcf36bbe40393295b4c6d291c).  Any arguments you give to test/run
will be interpreted as URL prefixes, so if you do
```
 $ test/run ipr/search idtrack
```
then all URLs known (through automatic discovery or from URLs specified in the
URL test files) which begin with `ipr/search` or `idtrack` will be
tested, but not others.  The matching is actually python regexp matching so
more advanced pattern than simple prefix matching is possible.


