
# Test Coverage

Improvement Needed

 * ietf: testurl.list not currently run; middleware needs testing
 * idrfc
 * idtracker: more search tests needed
 * idtracker/templatetags
 * ipr: file searching not covered, TBD
 * mailinglists: poor coverage
 * templates: missing at least 404, 500
  
Satisfactory

 * announcements
 * bin: **some unused/untested code: notify-expirations, send-scheduled-mail**
 * contrib: no tests here; tested by code that uses these
 * idindex
 * iesg: **but rare agenda cases are difficult to test**
 * ietfauth: no tests, but will go away soon
 * liaisons
 * meeting
 * proceedings
 * redirects
 * utils: no tests here; tested by code that uses these
 * wginfo: **although some code not deployed yet, may need more testing**

# Manual Tests

 * ietf: tbd
 * idrfc: mirroring scripts, tbd
 * ietfauth: test logging in (both old and new UI)
 * ipr: submission forms probably
 * mailinglists: tbd  

Others don't need manual tests.

# Django 1.x Status

Work needed

 * ietf
 * idindex: used to be OK, but needs retesting
 * idrfc
 * idtracker
 * idtracker/templatetags:
 * ietfauth
 * ipr
 * mailinglists
 * templates
 
Pass

 * announcements
 * bin
 * contrib
 * iesg
 * liaisons
 * meeting
 * proceedings
 * redirects
 * utils 
 * wginfo

