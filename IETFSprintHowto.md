# IETF Sprint HowTo

The following writeup attempts to capture what has been successful in *running*
IETF Code Sprints.  See [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup) for a writeup of how to participate in
a Code Sprint.

 1. Create a Code Sprint description page (e.g., [IETF77Sprint](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF77Sprint#)) which gives
    an overview of what's planned for the sprint.
 1. Create a Code Sprint Signup page (e.g., [IETF77SprintSignUp](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF77SprintSignUp#) which lets
    people sign up for the sprint -- that provides participant commitment and
    advance info for the sprint organizers.
 1. Write Setup Information (e.g., [SprintCoderSetup](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintCoderSetup), [SprintDatabase](https://github.com/ietf-svn-conversion/datatracker/wiki/SprintDatabase)) which lets
    the participants set up their environment ahead of time or at the sprint
    start.
 1. Announce the sprint on the IETF mailing list and announcement list (normally
    done by the IETF Chair).
 1. Make sure that room and food planning is done (normally done by the
    Secretariat).
 1. Just before the start of the sprint, when the signup page can be expected to
    be reasonably complete, use the information from that to create an individual
    SVN branch for each sprint participant.  The 
    [mksprintbranch](https://github.com/ietf-svn-conversion/datatracker/tree/sprint/mksprintbranch) script can be used to facilitate
    this.
 1. As people pick tasks, have them update the code sprint plan (e.g.,
    [the IETF 77 Sprint Plan](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF77Sprint#thissprintsplan)) with their task.
 1. As people complete tasks to the point where the code is ready to be merged,
    have them update the completed code table in the sprint description with the
    relevant information (as in 
    [the IETF 77 Sprint Completed Code](https://github.com/ietf-svn-conversion/datatracker/wiki/IETF77Sprint#completedcodereadyformergeandrelease)).
 1. As soon as some code is ready to merge, do a brief code review, do the merge,
    and note the relevant information in the completed code table.  Release all
    merged code during the day.
 1. The signup page and the completed code table is used by the IETF Chair to
    acknowledge the people who participated and contributed during the plenary.
