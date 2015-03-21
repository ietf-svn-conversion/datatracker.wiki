```
#!rst
Test Naming Conventions
============================


Each app has a set of more or less standard files.  Each of those require
a slightly different test approach.  We have:

  - urls.py
  - models.py
  - views.py
  - forms.py
  - utils.py

We also have 

  - resources (Created by 'makeresources', providing resource descriptions for Tastypie)

And in order to make it easier to build tests, we will be adding

  - factories (Created by 'makefactories', providing factory_boy factories for the models in the app)

For each of the first group of files above, we should have a similarly
named test_*.py file:

tests_urls.py
  - visit each url, but don't consider full url component variation (handle that in tests_views); this should catch missing argument match-ups between urls and views, though

tests_models.py
  - a test class for each model, with tests testing each method; make it possible to unselect all model tests in order to pinpoint code which isn't exercised even when all views are covered

tests_views.py
  - for each view, loop nested over max, min, random none of each variable part. verify important aspects of the returned pages.

tests_forms.py
   - for each form, loop nested over max, min, random, none field variables

tests_utils.py
  - for each utility function, loop nested over max, min, random, none of each argument

Non-App Tests
------------------

utils
  - invoke a test mode of makefactories to verify that there are no missing factories or fields
  - invokes a test mode of makeresources to verify that there are no missing resources or fields
```
