# Enhancement Ideas

This page contains ideas for new tracker features, and enhancements to
the current features.  These are largely unfiltered, so there are both
good and bad ideas, and ideas that haven't really been thought about
very much yet.

''The content of this page has been converted to individual
tickets, to facilitate tracking and classification by importance.

To add a ticket with all the right attributes, follow this link and
fill in the 'Summary' and 'Description' fields, and submit: [/newticket?keywords=sprint&type=enhancement&priority=n/a&version=&component=Other New sprint idea].  If you
feel up to it, you can also pick the appropriate component for the
idea, but it's also just fine to ignore that field.

The tickets listed on this page are also available in a regular Trac
[issue list page](http://trac.tools.ietf.org/tools/ietfdb/query?status=assigned&status=new&status=reopened&group=priority&max=0&order=id&report=13&col=id&col=summary&col=owner&col=component&keywords=~sprint&desc=1).

## Priority Tickets

[[TicketQuery(format=table,group=priority,status~=new|assigned,type=enhancement,keywords~=sprint,priority=medium|major|blocker)]]

## All tickets, grouped by component

[[TicketQuery(group=component,status~=new|assigned,type=enhancement,keywords~=sprint)]]


*'*Please don't edit this page to add or modify enhancement ideas
-- instead add a new idea as [/newticket?keywords=sprint&type=enhancement&priority=n/a&version=&component=Other a new ticket] *'*

-----------
# Pre-conversion content:

## New features/tools

Put a visual indication on older pages (like the old-iesg-tracker's view of documents on the next agenda) that the page is likely to go away and provide easy to find links to the new pages.

Periodically (monthly?) email the list of addresses on any given tools alias
(like rai-ads@ or draft-foo-bar@) to that alias to improve the chances that
lists that are wrong get corrected.

Complete the new Django-based ID submission tool.

Rewrite meeting materials manager in Django.

Rewrite draft expiration script in Python.

Rewrite IETF last call ending script in Python.

Better email archive search. For example, "show all emails from (ietf,iesg,secdir,gen-art,mib-doctors) that have draft-ietf-foo-bar in the subject line". 

Easy web access to search results for responses to last call messages in the ietf-discuss archive 

~~If a document has been in the same state for more than N weeks,
or has not been updated recently, send reminder emails to authors/ADs.
http://www.ietf.org/mail-archive/web/wgchairs/current/msg07678.html~~
(done in [v2.46](https://github.com/ietf-svn-conversion/datatracker/blob/2.46/changelog))

Make the "draft-ietf-foo-bar has changed state from X to Y" emails more informative: For example, when the draft moves away from "In Last Call", the email could suggest that the shepherd should post a "Last Call Summary" email, listing the comments received and who has the token for doing something about them. 

~~Firefox/etc. search plugin (if 1 result, go directly to document page; if
more than 1 result, show results), similar to https://addons.mozilla.org/en-US/firefox/addon/73306~~ (done in IETF77 sprint)

Generate xml2rfc bibxml files automatically
(/doc/draft-foo-bar/reference.I-D.draft-foo-bar.xml).

Better tools for developing/discussing working group charters (some work already done)

A way to see what's in Working Group LC for all or select working groups.

Explore something like the code available on Google code, at
http://code.google.com/p/idstats/ and a running instance people can play
with is up at http://ubiq.tilab.com/cgi-bin/idstats.cgi.

Feeds: new/revived Internet-Drafts, all IESG state changes, etc.

-----------
## Per-document page(s)

Show IANA state info, too.

Show photos of authors/commenters/etc.

Show dependency data in separate tab.
 * *Notes of a conversation between Bill Fenner and Aaron Stone:*
 * Currently lives at http://www.fenron.net/~fenner/ietf/deps/index.cgi
 * Bill prepared a tarball of the code
 * rsyncs the RFC and Draft corpi nightly
 * greps the corpi and inserts rows into a mysql database
 * queries the database to generate graphviz
 * turn the dot files into svg and pdf
 * only the pdf is currently shown to the web
 * could run the system on the datatracker server, put its tables in the ietfdb database
 * could rewrite from perl into python, since that's popular these days
 * could make the relationship database queryable from the django app
 * (Additional comment: Tero Kivinen also has a dependency tool)

~~Comment bubbles in ballot should be clickable; takes you to the text.~~ (done at IETF77 code sprint)

~~For RFCs, add link to the Internet-Draft (if known).~~ (done in v2.44)

~~For RFC, show the BCP/STD/FYI numbers (if any).~~ (done at 77Sprint)

~~Add a link to the comments Atom feed after other links (Check nits, etc.).~~ (done at 77Sprint)

~~Mailto-link for emailing the authors.~~ (done at IETF77 code sprint)

Add a new tab for IPR disclosures (probably showing how many there are
in the tab title: e.g. "IPR disclosures (2)"). (Functions 
ipr.related.related_docs() and ipr.search.iprs_from_docs() should be
helpful here.)

If a document is in AUTH48, add a direct link to the document's AUTH48
page (http://www.rfc-editor.org/auth48/rfcNNNN). However, this
requires knowing the to-be-RFC-number, which is not in queue2.xml (but
is in queue2.html).

For MISSREF RFC editor state, add "waiting for draft-foo-bar" (this
information is already in the database).

Use rfcmarkup to generate HTML, instead of current code (this requires
Henrik to re-license rfcmarkup, and probably adding caching of the HTML
versions instead of generating it on-the-fly every time). Other
nice-looking HTML versions include http://www.rfc-archive.org/getrfc.php?rfc=5485
and http://www.apps.ietf.org/rfc/rfc4347.html; perhaps switching between
different styles could be just based on CSS?

Print-to-PDF button, with various options (like 2-up with much less whitespace than printer's 2-up would use, or PDFs that look nice on Kindle/iPhone/whatever).

Don't include navigation elements in print CSS (and place page breaks appropriately).

For disabled tabs, show a tooltip explaining why it's disabled.

~~Allow direct links to a specific tab (e.g. .../draft-foo-bar/#history)~~ (done in ietf77 sprint)

~~For RFCs, obsoleted/updated/etc. texts should have links to the RFC in
question.~~ (done in v2.44)

~~Correctly handle RFCs that are available only in PDF format, but
not text~~ (done in v2.46) ~~(requires parsing the information from rfc-index.xml)~~ 

~~If RFC has a PDF/PS version, too, link to that~~ (done in v2.46) ~~(requires parsing the information from rfc-index.xml)~~ (done in v2.45).

For RFCs, add a new tab for errata (probably showing how many there
are in the tab title: e.g. "Errata (3)"). Requires mirroring this
info from rfc-editor.org.

New page (e.g. /doc/draft-ietf-foo-bar.html) containing just the HTML
version of the draft, without navigation bar or any metadata
(except one link at the top).

Improve the integration of the tracker into the RFC Editor's status pages for things that are in the RFC Editor Queue 

Make it possible for an IESG member to add a comment (for the document history) in the "change document state" dialog.

Show the date of last change to the various writeups on the page displayed on the IESG writeups tab.

Add a button to invoke the ARO email list search functions to the main document page.

### IESG Evaluation Record tab

~~Include status summary: "needs X more positions to progress";
"needs Y discusses to be resolved to progress", etc.~~ (done at sprint77)

### History tab

For diffs/etc., include other drafts based on heuristics (even if the database doesn't have replaced-by information). E.g. if filename is rfcNNNN-bis (or like that), offer diff from rfcNNNN.

Include both events that happened before RFC came out and after in an unified
history tab (i.e. merge information somehow).

When logged in as IESG, also show comments marked as "private".

Allowing adding comments (when logged in).

Allow toggling comments between public/private (when logged in).

The Atom feed should include everything in the history tab,
not just the document_comments table.

Consider using rfcdiff on datatracker.ietf.org (once Glen has
installed it) instead of pointing to tools.ietf.org (however,
not clear if datatracker has copies of all old drafts?).

Avoid HTTP/HTTPS warning for the diff tool form submission.

Diff tool could allow entering a URL or upload a file (which
http://tools.ietf.org/rfcdiff already supports).

Diff tools that will let me select a section of a document instead of the full document (to help when the diff programs get confused by large structural changes).

For drafts that are/have been in the RFC editor queue, add a link
to RFC editor queue history (http://www.rfc-editor.org/Qother.html).

Include RFC editor queue history (requires mirroring this data
from rfc-editor.org -- but you can get the data by searching for
empty string at http://www.rfc-editor.org/Qother.html).

For RFCs, show when RFCs updating/obsoleting this one were published.

For RFCs, show when the maturity level was changed (e.g. RFC was
progressed to Draft Standard). However, it's not clear if we have this
information current in the database ("Rfc" model has fields like
"draft_date", but it's not clear if the information is reliable).

~~For RFCs, add a pointer to the history for the Internet-Draft.~~ (done in v2.44)

Include links to IESG minutes that mention this draft (the information
is not currently in the database, but a script run once a day could
easily grep all the minute files, and put the information in the
database).

Include links to ietf-announce emails that mention this draft (usually
last call and approval announcement). 

Show when IPR disclosures were posted.


------------
## Document search

Allowing search by position: "any AD/AD name" has position
"any/Yes/NoObj/Discuss/..."

Show "has IPR disclosures" flag in search result list.

Show an error if no search term is entered (since searching for
"everything" doesn't work anyway due to maximum result set limit).

In search results and per-AD page, sort draft-ietf before individual drafts?

Remember search results when clicking "Sign In".

Allow bookmarking search results: e.g. "bookmark this search" link?

Click on column title to sort by that column.

Add BCP and STD and FYI to the advanced search capabilities.

---------------
## IESG telechat agenda

Include a summary row, counting how many pages there are (total/not
yet reviwed by me).

~~Show management item texts if logged in as IESG/Secretariat~~ (done in v2.47)
(and retire the current Perl CGI script).

Split rollcall.txt to roll call and dial-in instructions; show roll
call information in public agenda.

~~~Create a ZIP file containing all the documents on next agenda.~~~ (done in v3.0.2/sprint78)

Also add a ZIP file of the the same documents in pdf form (for kindle readers, etc.)

An XML accessor for documents on upcoming telechats

-----------------
## Meeting agenda/materials

~~Allow uploading PPTX (Office 2007-) format~~ (done on 2010-03-21)

Convert PPTs to PDF/HTML on-the-fly when uploaded (not just later
when compiling proceedings)

Allow Area Directors to upload material for their WGs.

When someone uploads agenda/minutes/slides, send mail to WG mailing list?

Audio stream/recording links (requires data mapping rooms to channels).

Somehow show meeting materials in the agenda? (not clear what this should like)

Prevent meeting materials overview page from "expiring" after a meeting ends.  Allow pages like http://datatracker.ietf.org/meeting/78/materials.html to last forever instead of being replaced with a forwarding message (but still provide a forwarding message to proceedings on the top of the page)  (Added by Glen Barney)

------------------
## IPR disclosures

Patent  and application numbers could be links (to patent or patent search)

----------
## IESG discuss page

Click on column title to sort by that column.

Show all discusses (even for docs in e.g. "AD is watching" state).

----------
## Per-WG page

Migrate functionality from http://tools.ietf.org/wg/tls/: e.g. meeting agenda/materials, charter history.

Change `wg_info/view.py` to use Django-ish model interaction and not `SearchForm`

10 latest emails from the mailing list; history of document updates 
within last 30 days; recently updated slides/meeting materials?

The list of "Related Active Documents (not working
group documents)" includes drafts that have long since expired
(and have or have not been replaced/adopted).  Can they be split out
into an expired section?


-----------------
## Announcements

Add IPR information to IETF Last Call announcements automatically

Add document names to the Subject line of Protocol Action and Document Action messages (see <http://www.ietf.org/mail-archive/web/codesprints/current/msg00136.html>

----------
## General/other (usually visible to users)

Datatracker is available both via http and https. Probably /accounts/login/ should always go to https.

"Sign out" button.  This is a bit difficult for HTTP basic authentication, but 
it's possible to do something that works with many popular browsers:
http://trac-hacks.org/wiki/TrueHttpLogoutPatch
http://www.berenddeboer.net/rest/authentication.html
https://wiki.tools.ietf.org/group/nomcom/09/logout-info
http://fishbowl.pastiche.org/2003/12/30/saving_http_authentication/

~~Make more information available in machine-readable form;
perhaps something like all_id2.txt with new fields?
(intended_status, responsible AD, state date, publication
name, WG acronym for WG drafts (can't be deduced from file name always), stream...)~~ (all_id2.txt deployed in v2.49)

Add help links (e.g. question mark) that pops up a description about what the fields/states/etc. mean

Machine-readable version of WG information? (chairs, mailing list, charter, milestones)

All emails sent by the tracker should have some header identifying them as such (to allow local sorting)

Allow hiding/unhiding the left navigation bar (similar to new tools.ietf.org) 

Implement the Archived-At message header field for IETF mailing lists. For some implementation hints, please see http://tools.ietf.org/html/rfc5064#section-3.2.


-----------------
## Infrastructure (mostly not visible to users)

~~Parse stream/wg/file-format from rfc-index.xml.~~ (done in v2.45)

~~Use Django caching for the most expensive pages (like meeting agenda/materials).~~ (done in v2.46)

Set appropriate HTTP caching headers to allow caching at least some of the pages.

Use GZIP for more pages (currently used only for ietf.idrfc.views_doc.document_main). (some progress in v2.46)

Bring the Google Sitemap up-to-date (doesn't include all new URLs; may be confused by http vs. https).


-----------
## Daily Dose of IETF

Add IETF Trust minutes (http://trustee.ietf.org/minutes.html)

Show IETF Tools Releases Atom feed (http://tools.ietf.org/tools/atomfeed.xml)

Show changes in IANA registries (used to show something earlier; see http://tools.ietf.org/dailydose/101.html)

Make individual "component feeds" available?
