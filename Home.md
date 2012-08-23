[[TOC(WikiStart,GettingStarted,SprintCoderSetup,ProjectSetup,CodeRepository,SprintDatabase,AuthenticationAuthorization,Testing,EnhancementIdeas,Convert*,depth=3)]]

# The Datatracker Development Project

These are the project pages of the Datatracker Development Project.

The project used to be focused on converting the original Perl-based
datatracker.ietf.org web-site to [Django](http://djangoproject.org),
but that activity is now pretty much done, and the focus has moved
on.  Please see the history of this page for historical information.

The datatracker code is available through an SVN repository which you can
browse using the 'Browse Source' menu entry above.  Code checkout
instructions are available on the [CodeRepository](https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository) page.

At this time (February 2011) Datatracker development is happening
on several fronts:

 * During code sprints (see below) IETFers get the chance to scratch
   their own particular itches, which has contributed a number of
   features and fixes over the last couple of years.

 * Conversion from the old 'it-just-grew' database design to a new
   design is in the last stages.  An overview of the new schema is available
   on the [DatabaseSchemaDescription](https://github.com/ietf-svn-conversion/datatracker/wiki/DatabaseSchemaDescription) page, and a description of how to convert
   the current database to the new one is available on the [DatabaseSchemaConversion](https://github.com/ietf-svn-conversion/datatracker/wiki/DatabaseSchemaConversion)
   page. 


   The design was done by Henrik
   Levkowetz and reviewed by Pasi Eronen.  See a graphical representation
   of the [old](http://merlot.tools.ietf.org/src/db/new/redesign/old-models.png)
   and [new](http://merlot.tools.ietf.org/src/db/iola/conversion/redesign/models.png)
   schema.
   It is being implemented by a contractor, IOLA.  See IolaSchemaConversion.

 * Major Functionality enhancements are accomplished by first developing
   specification drafts, see [DatatrackerDrafts](https://github.com/ietf-svn-conversion/datatracker/wiki/DatatrackerDrafts); which are then implemented by
   wiki:Contractors.
   

## Code Sprints

A series of code sprints have been held, and will continue to be held:

 * **IETF 85**: The [IETF85Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF85Sprint#) will be held Saturday before IETF 85 in
   Atlanta.  Please sign up on the [IETF85SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF85SprintSignUp#) page.

 * **IETF 84**: The [IETF84Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF84Sprint#) was held Saturday before IETF 84 in
   Vancouver.  Please sign up on the [IETF84SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF84SprintSignUp#) page.

 * **IETF 83**: The [IETF83Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF83Sprint#) was held Saturday before IETF 83 in
   Paris.  Please sign up on the [IETF83SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF83SprintSignUp#) page.

 * **IETF 82**: The [IETF82Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF82Sprint#) was held Saturday before IETF 82 in
   Taipei.

 * **IETF 81**: The [IETF81Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF81Sprint#) was held Saturday before IETF 81 in
   Quebec City.

 * **IETF 80**: The [IETF80Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF80Sprint#) was held Saturday before IETF 80 in
   Prague.

 * **IETF 79**: The [IETF79Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF79Sprint#) was held Saturday before IETF 79 in
   Beijing.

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

