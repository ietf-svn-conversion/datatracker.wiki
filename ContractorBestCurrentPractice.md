# Best Current Practice for IETF IDIQ Contractors

**The contents of this page is outdated, please read [ContractorInstructions](https://github.com/ietf-svn-conversion/datatracker/wiki/ContractorInstructions) instead.**

 * As stated in the IDIQ requirements, we expect you to follow an
   incremental development methodology, such as for instance Scrum
   (but *not* limited to Scrum).

 * Do regular and frequent commits to the IETF code repository
   set up for your project.  We've seen commit frequencies ranging
   from 3-4 commits every 2-3 days (good) to 1-2 commits every 14-21
   days (very bad).  Frequent commits makes progress and code visible
   both to you and to the IETF.

 * Try to commit working code, so that it's possible to look at the
   current status of a project by checking out the latest repository
   version and running it in Django development mode.  This is wanted,
   but less important than regular and frequent commits.

 * If you come across something unexpected in the code or in the
   requirements, ask the Program Manager (PM) about it at once by email
   or Jabber.  Don't wait till the end of the day to 'batch up' questions.

 * Please run a beta server with your latest working commit.  This will
   both let the IETF look at the current state of the project, and will
   also make it easy to set up beta testing of the code when it comes
   close to completion, to avoid late changes.

 * Provide weekly reports on the project by email.  These should not exceed
   about 60 lines of content, but should be informative.

 * Add test cases for central functionality, and make sure that your
   test cases are run when doing
```
   $ PYTHONPATH=$PWD ietf/manage.py test <app-name>
```
   The test suite contains tests which compare the current code, template
   and code coverage of the test suite with what the coverage was at the
   time of the latest release.  It is expected that test coverage should
   **increase** when your code is merged in.  Please pay attention to this
   early, and make sure to run the full test suite regularly.

 * Check the issue tracker for issues relevant to your project, and make
   sure to follow up on new issues, and note when a commit is related to
   the issues in your commit messages.  The commit text is checked for
   issue-related keywords, and issues are updated accordingly, as described
   in [SvnTracHooks](https://github.com/ietf-svn-conversion/datatracker/wiki/SvnTracHooks).  Each fix for a major bug should also be accompanied
   by a test for that particular bug.

 * A project summary page should be available on the Wiki for the IETF
   datatracker software, and should be listed on the [Contractors](https://github.com/ietf-svn-conversion/datatracker/wiki/Contractors#)
   page.  Expect the PM to check this page regularly, in addition to
   keeping an eye on the commits and your weekly reports.

 * Keep in mind that at the end of the project, it is expected that your
   code can be merged pretty cleanly into the repository trunk (at trunk/).
   Normally this will be simple as most contractor projects don't overlap,
   and work outside the projects (such as during IETF code sprints) don't
   touch the project areas, but it's possible to do SVN merges *to* your
   branch which will make later merges to trunk/ difficult, because some
   merge changes from another branch have already been applied to trunk,
   but are also in your branch.
