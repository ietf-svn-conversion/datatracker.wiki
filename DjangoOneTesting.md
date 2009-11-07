In order to move from Django 0.96 to 1.x, we should have automatic
tests that ensure our code is behaving correctly with both versions
(or at the very least, behaving the same way :-).

For some parts of the code, we have reasonably good test suite
coverage, and the tests succeed. For other parts, either the coverage
needs some improvement, or the tests haven't been run yet, or the
tests show different behavior with 0.96 and 1.x.

This page contains the current status of these tests.
# Sprint testing status

**Manual Testing: All tests needed has been farmed out**

**URLs which differ and needs to be fixed**:

 * **adam**: /idtracker/rfc2444/
 * **ben**: /feed/comments/draft-ietf-isis-link-attr/  (*date format difference*)
 * **arifumo**: /ann/nomcom/1607/
 * -----
 * /feed/comments/rfc3373/ (*date format difference*)
 * /ann/nomcom/2001/ 
 * /sitemap-nomcom-announcements.xml 
 * /drafts/draft-shockey-enum-cnam/ 
 * /drafts/ 
 * /drafts/_test/all_id.txt 
 * /drafts/_test/id_index.txt 
 * /drafts/_test/id_abstracts.txt  
 * /idtracker/rfc3847/ 
 * /idtracker/draft-ietf-isis-link-attr/ 
 * /idtracker/draft-ietf-isis-link-attr/comment/65232/ 
 * /idtracker/comment/65232/ 
 * /idtracker/ballot/1760/ 
 * /feed/comments/draft-ietf-isis-link-attr/ 
 * /feed/comments/rfc3373/ 
 * /feed/last-call/ 
 * /idtracker/rfc2444/ 
 * /feed/comments/rfc2444/ 
 * /feed/comments/draft-ietf-msec-newtype-keyid/ 
 * tero: /iesg/agenda/ 
 * pasi: /iesg/agenda/scribe_template.html 
 * /iesg/ann/2422/ 
 * /iesg/ann/1563/ 
 * /feed/iesg-agenda/ 
 * tony: /ipr/ (* no diff *)
 * /ipr/1140/ 
 * /ipr/1069/ 
 * /ipr/1129/ 
 * tony: /ipr/new-generic/ 
 * tony: /ipr/new-specific/ 
 * /ipr/new-third-party/ 
 * /ipr/new-generic/?_testpost=1 
 * /ipr/new-specific/?_testpost=1 
 * /ipr/new-third-party/?_testpost=1 
 * /ipr/update/ 
 * /ipr/update/657/ 
 * /ipr/update/820/ 
 * /ipr/update/844/ 
 * /ipr/update/657/?_testpost=1 
 * /ipr/update/820/?_testpost=1 
 * /ipr/update/844/?_testpost=1 
 * /ipr/update/657/?_testpost=1&email=test@example.com&name=Test&telephone=123&update_auth=on 
 * /ipr/update/820/?_testpost=1&email=test@example.com&name=Test&telephone=123&update_auth=on 
 * /ipr/update/844/?_testpost=1&email=test@example.com&name=Test&telephone=123&update_auth=on 
 * /ipr/search/?rfc_search=1034&option=rfc_search 
 * /ipr/search/?wg_search=dnsext&option=wg_search 
 * /feed/ipr/ 
 * /sitemap-ipr.xml 
 * /liaison/ 
 * /liaison/458/ 
 * /liaison/471/ 
 * /feed/liaison/recent/ 
 * /feed/liaison/from/ccamp/ 
 * /feed/liaison/from/MFA_Forum/ 
 * /feed/liaison/subject/H.248/ 
 * /sitemap-liaison.xml 
 * /list/nonwg/ 
 * /list/nonwg/update/ 
 * /list/request/ 
 * /meeting/agenda/ 
 * /meeting/agenda/?_testiphone=1 
 * /meeting/agenda.html 
 * /meeting/agenda.txt 
 * /meeting/75/materials.html?_testoverride=1 
 * /feed/wg-proceedings/ 
 * /doc/draft-ietf-avt-rtp-atrac-family/ 
 * /doc/draft-ietf-avt-rtp-atrac-family/_debug.data 
 * /doc/draft-eronen-mobike-mopo/ 
 * /doc/rfc3852/ 
 * /wg/pkix-charter.html 
 * /wg/csi-charter.html 
 * /wg/v6ops-charter.html 
 * /wg/1wg-charters.txt 
 * /wg/1wg-charters-by-acronym.txt

**Done:**

 * /ipr/search/?rfc_search=1034&option=rfc_search (checked by Tero, 1.1 output is correct)
 * /ipr/search/?wg_search=dnsext&option=wg_search (checked by Tero, 1.1 output is correct)
 * tony: /idtracker/help/state/
 * tony: /idtracker/status/last-call/
 * tony: /idtracker/status/
 * tony: /idtracker/draft-ietf-isis-link-attr/
 * tony: /idtracker/draft-ietf-isis-link-attr/comment/65232/ ?
 * ben: /idtracker/comment/65232 (Ben: Fixed. Committed ietf/templates/idtracker/documentcomment_detail.html to my branch)
 * tony: /sitemap-drafts.xml (* 1.1.1 XML does not have space between tags *)
 * tony: /sitemap-idtracker.xml (* 1.1.1 XML does not have space between tags *)
 * tony: /idtracker/ballot/1760/ (* issue with rel="nofollow" *)


# Test Suite Coverage

Run the test suite by asking the Django `manage.py` script to
run the tests:
```
   $ ietf/manage.py test
```

Improvement Needed

 * ietf: middleware may need testing
 * idrfc: TBD
 * idtracker: more search tests needed
 * idtracker/templatetags
 * ipr: file searching not covered, TBD
 * mailinglists: poor coverage (but the MLRT may get retired soon)
  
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
 * templates
 * utils: no tests here; tested by code that uses these
 * wginfo: **although some code not deployed yet, may need more testing**

# Manual Tests

**Sprint status:  All manual testing needed has been farmed out**

 * ietf: tbd
 * idrfc: mirroring scripts, tbd
 * ietfauth: test logging in (both old and new UI)
 * ipr: submission forms probably
 * mailinglists: tbd  
 * templates: test a page that returns 404, and check URL /_test500/

Others don't need manual tests.

# Django 1.x Status

Work needed

 * ietf: test once coverage is OK
 * idrfc: test once coverage is OK
 * idtracker: 
 * idtracker/templatetags: not tested yet
 * ietfauth: manual tests not done yet
 * ipr
 * mailinglists
 * templates: manual tests not done yet
 
Pass

 * announcements
 * bin
 * contrib
 * idindex
 * iesg
 * liaisons
 * meeting
 * proceedings
 * redirects
 * utils 
 * wginfo

