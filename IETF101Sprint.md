# IETF101 Code Sprint


## Sprint Goals

The IETF 101 Code Sprint in Singapore will, as always, let you work on fixing
those things about the datatracker which you most urgently desire to
do something about.

## Sprint Participation

The Sprint will be run according to the [IETFSprintHowto](https://github.com/ietf-svn-conversion/datatracker/wiki/IETFSprintHowto#).

If you plan to participate, please sign up on the [IETF101SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF101SprintSignUp#) page.

This sprint will take place from 9:30 to 18:00 in meeting room [Ord](https://datatracker.ietf.org/meeting/101/floor-plan#ord).

The coding will end 18:00 on the dot, with dinner afterwards.
The meeting rooms map will help you find the way here: 
https://datatracker.ietf.org/meeting/101/floor-plan

We have the mailing list "codesprints@ietf.org" to help with coordination and
for use during the event. Please make sure you're subscribed before the event
starts. More info on the list is available at
[https://www.ietf.org/mailman/listinfo/codesprints](https://www.ietf.org/mailman/listinfo/codesprints).

There is also a jabber room at xmpp:codesprint@jabber.ietf.org?join

For information on setting up your environment, code checkout and commit, etc.,
see the [[SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/Docker#)(https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) with Docker] page.

During the sprint, please update the two tables below; this helps both with
coordination and with getting the code merged, released, and deployed :-)


## This sprint's plan

 * Address whatever is bothering you the most
 * Identify an area of code which lacks testing coverage, and write tests
 * Fix as many of the issues captured at [EnhancementIdeas](https://github.com/ietf-svn-conversion/datatracker/wiki/EnhancementIdeas) as we can.


Please consider the higher priority items first. If you're looking for a short task, look for rows marked ["easy"](http://trac.tools.ietf.org/tools/ietfdb/query?status=assigned&status=new&status=reopened&keywords=~sprint+easy&group=priority&max=0&col=id&col=summary&col=keywords&col=owner&col=component&desc=1&order=id) . If there's something you hope the sprint will address that's not on that list, please enter it as a new ticket using http://tools.ietf.org/tools/ietfdb/newticket

## Who's working on what?
Please fill in the following table when you've picked a task for the sprint.
It's quite all right to pick and complete multiple tasks :-)

| **Who** | **Short Description**                                     | **Related ticket numbers ** |
| --- | --- | --- |
|   Ben    |  empty search in navbar should go to front page|  1832  |
|  Suresh  | Ballot issuance without IESG evaluation | #2109 |
|  Suresh  | Publication requests to go to WG mailing list | #2045 |
  
## Completed code ready for merge and release
| **Who** | **Short Description**                                     | **Related ticket numbers ** |
| --- | --- | --- |
| Kivinen   | Moved email open assignment summary to main page.           |  #2091                        |
| Kivinen   | Fixed save-continue to work on review assignments.          |  #2383                        |
| Kivinen   | Added closed date column to closed review list.             |  #2150                        |


When you are ready to commit code which is ready form merge and release,
please use the phrase `Commit ready for merge` in your commit message, if
all related changes are contained in one commit, or `Branch ready for merge`
if all your commits to your branch, up to the current, should be merged as
one unit.  This is described more extensively in [CodeRepository](https://github.com/ietf-svn-conversion/datatracker/wiki/CodeRepository)#Requestingamergetotrunk

For sprint work on other things than the datatracker, please fill in the following table:

| **Who** | **Notes** |  |
| --- | --- | --- |


## Wishlist (for this sprint or future sprints)

  See (and add to) the list started at [EnhancementIdeas](https://github.com/ietf-svn-conversion/datatracker/wiki/EnhancementIdeas) -- current method of adding items is to [open a new trac ticket](http://trac.tools.ietf.org/tools/ietfdb/newticket?keywords=sprint&type=enhancement&priority=n/a&version=&component=Other).

If you have time to take on larger tasks between sprints, look through the full set of open tickets at http://wiki.tools.ietf.org/tools/ietfdb/report/13 for those not marked sprint.

## Special notes for setup for _this_ sprint

### Prerequisites

 * A working knowledge of python and/or web design

 * Learn the basic concepts of Django 1.10, e.g., work through [the excellent tutorial](https://docs.djangoproject.com/en/1.10/intro/).

 * Bring a laptop with Python 2.7, Subversion and (optionally) Mysql (5.x) installed, and be ready to check out a branch of the IETF web site from the tools svn server. (Some hints on preparing mac laptops are at [MacSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/MacSetup), hints for Debian 1.7 at [DebianWheezySetup](https://github.com/ietf-svn-conversion/datatracker/wiki/DebianWheezySetup))






