# Selenium Testing

In connexion with completion of the Agenda Scheduling project, Robert has started adding
Selenium testing to the test suite, as that lets us test the javascript functionality
of the agenda scheduling pages, something which otherwise is left completely untested.

The tests in ietf/meeting/tests_js.py have been written so that unless you set a flag
which indicates that selenium-based tests should be run, they will be skipped.  The
reason for this complication is that if you try to run the selenium tests without
having the python selenium module and the PhantomJS headless browser available, they
will fail.

In order to provide the environment needed to run the selenium tests, you need to
install the python selenium lib and PhantomJS.  The following should work on linux
boxes (use sudo if needed).  First, selenium:
```
  $ pip install selenium
```
Then, PhantomJS (check the latest version at https://phantomjs.org/).  I prefer to put
things like this under /usr/local, with a link to the binary in /usr/local/bin:
```
  $ cd /usr/local
  $ wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2
  $ tar xjf phantomjs-1.9.7-linux-x86_64.tar.bz2
  $ ln -s /usr/local/phantomjs-1.9.7-linux-x86_64/bin/phantomjs bin/
```
If /usr/local/bin is on your path, you should now be able to set this in your
settings_local.py:
```
  SKIP_SELENIUM = False
```
and run this successfully in your datatracker development directory:
```
  $ ietf/manage.py test ietf.meeting.tests_js --settings=settings_sqlitetest
```



