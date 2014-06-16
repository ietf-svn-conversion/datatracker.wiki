Please add to this list as you diagnose issues with your initial setup to save the next person retracing your path.

## Lots of tests fail with 403 != 200 or 302 != 200 assertions - it appears that login is failing

You might have copied a settings_local.py file forward from an older version that was built for Django 1.2.
These lines were typical in these older settings files:

```
SESSION_ENGINE = "django.contrib.sessions.backends.cache"
CACHE_BACKEND     = 'locmem://'
```

The current version of Django does not look for those names, and needs configuration in a different form.
Delete those lines in your settings_local if they appear there and replace them with
```
CACHES = {
   'default': {
       'BACKEND': 'django.core.cache.backends.dummy.DummyCache',
   }
}
```

Or, if you have memcached running on your development machine, use this:

```
CACHES = {
   'default': {
       'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
       'LOCATION': '127.0.0.1:11211',
   }
}
```
