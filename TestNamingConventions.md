```
#!rst
Test Naming
==================

App Testing Conventions Proposal
------------------------------------

Each app has a set of more or less standard files.  Each of those require
a slightly different test approach.  There's:

  - urls.py
  - models.py
  - views.py
  - forms.py
  - utils.py

Additionally, we're adding these:

  - factories (Created by 'makefactories', using factory_boy)

  - resources (Created by 'makeresources', providing resource descriptions for Tastypie)

For each of the first group of files above, we should have a similarly
named test_*.py file:

tests_urls
  - visit each url, but don't consider full url component variation (handle that in tests_views); this should catch missing argument match-ups between urls and views, though

tests_models
  - a test class for each model, with tests testing each method; make it possible to unselect all model tests in order to pinpoint code which isn't exercised even when all views are covered

tests_views
  - for each view, loop nested over max, min, random none of each variable part. verify important aspects of the returned pages.

tests_forms
   - for each form, loop nested over max, min, random, none field variables

tests_utils
  - for each utility function, loop nested over max, min, random, none of each argument

tests_management
  - 

Non-App Tests
------------------

utils
  - invoke a test mode of makefactories to verify that there are no missing factories or fields
  - invokes a test mode of makeresources to verify that there are no missing resources or fields
```
