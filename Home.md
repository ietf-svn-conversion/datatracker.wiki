[[TOC(WikiStart,GettingStarted,SprintCoderSetup,ProjectSetup,CodeRepository,SprintDatabase,AuthenticationAuthorization,Testing,EnhancementIdeas,Convert*,depth=3)]]

# The Datatracker Conversion Project

These are the project pages for the project to convert the original Perl-based
datatracker.ietf.org web-site to a design which uses a database abstraction layer
to hide some of the nitty-gritty details of database access, and uses templates
to separate the html presentation details from the content generation.

The [django](http://djangoproject.org) framework has been chosen as a good base
for the project.

The code is available through an SVN repository which you can browse using the
'Browse Source' menu entry above.  Code checkout instructions are available
on the [CodeRepository](https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository) page.

The conversion of the public part of the datatracker is complete; the first release,
of [log:tags/2.00 version 2.00], was made on 28 June 2007, with [../roadmap?show=all follow-up releases] fixing minor
stuff -- bugs, tweaks and minor functionality -- terminating with the [milestone:2.04 2.04 release]
on 16 July 2007.

This still leaves conversion of the IESG support functionality, and conversion of
other cgi scripts which aren't properly part of the datatracker, but still
interfaces intimately with it, and would benefit from a re-write, like the draft
submission tool.  Work is under way on these.

Finally, there's all the desired enhancements to the system.  With the code openly
available in an SVN repository, everybody in the community can contribute.  We
plan on holding Code Sprints regularly, to make this even easier for people to
participate in.

## Code Sprints

A series of code sprints have been held, and will continue to be held:

 * **IETF 80**: The [IETF80Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF80Sprint#) will be held Saturday before IETF 80 in
   Prague.  Please sign up on the [IETF80SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF80SprintSignUp#) page.

 * **IETF 79**: The [IETF79Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF79Sprint#) will be held Saturday before IETF 79 in
   Beijing.  Please sign up on the [IETF79SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF79SprintSignUp#) page.

 * **IETF 78**: The [IETF78Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF78Sprint#) was held Saturday before IETF 78 in
   Maastricht.

 * **IETF 77**: The [IETF77Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF77Sprint#) was held Saturday before IETF 77 in
   Anaheim.

 * **IETF 76**: The [IETF76Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF76Sprint#) was held Saturday before IETF 76 in
   Hiroshima.

 * **IETF 75**: The [IETF75Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF75Sprint#) was be held Saturday before IETF 75 in
   Stockholm.

 * **IETF 74**: The [IETF74Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF74Sprint#) was held Saturday before IETF 74 in
   San Francisco.

 * **IETF 73**: The [IETF73Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF73Sprint#) was held Saturday before IETF 73 in
   Minneapolis.

 * **IETF 71**: On the Saturday before 
   [IETF 71](http://www.ietf.org/meetings/71-IETF.html), we held the
   [PhillySprint](https://github.com/ietf-svn-conversion/datatracker/wiki/PhillySprint).

 * **IETF 70**: The [VancouverSprint](https://github.com/ietf-svn-conversion/datatracker/wiki/VancouverSprint) was held on the Saturday before
   [IETF 70](http://www.ietf.org/PASTMEETINGS/70b-IETF.html)

The [SprintSummary](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintSummary) page shows the status after the sprints.  Please update as needed.

If you're new to code sprints on this tool, here's an attempt at a [GettingStarted](https://github.com/ietf-svn-conversion/datatracker/wiki/GettingStarted#) guide.

----

**''Here follows some of the original initial wiki notes for the project:**'

## Avoiding Second System Syndrome

As tempting as it is to do otherwise, the decision was made that the first 
phase of the project should strive to replicate the original view as much as possible,
in order to avoid spending time on feature creep and look-and-feel design and
discussions.

Another pass to update the look-and-feel across the board can be done later.

## Phase 1: Replace public pages

Replace all no-authentication-required tools.  This was completed in mid-2007 and announced at the Chicago IETF meeting plenary.
 * [Release Summaries](https://github.com/ietf-svn-conversion/datatracker/wiki/Ph1Releases#)

## Phase 2: Replace restricted pages

Replace authentication-required tools.

We already have the infrastructure to allow semi-seamless login transition from the Apache access control to django users:

 * A custom authentication class allows authentication via DES password hash and using the email address as username
    * DES hashes are upgraded to SHA1 at first login
 * A script to import htpasswd file, creating users as needed
 * An account-creation / password-recovery system is in progress.

Authorization tools:

 * django permissions
 * django groups
 * role-based permissions (e.g., "IETF Chair has these permissions", "foowg WG Chair has these permissions")
   * These require extensions to django's permission model
