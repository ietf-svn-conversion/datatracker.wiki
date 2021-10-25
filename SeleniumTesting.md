# Selenium Testing

Selenium testing requires chrome and chromedriver.
Once those are on your path, set this in your
settings_local.py:
```
  SKIP_SELENIUM = False
```
and run this successfully in your datatracker development directory:
```
  $ ietf/manage.py test ietf.meeting.tests_js --settings=settings_sqlitetest
```



