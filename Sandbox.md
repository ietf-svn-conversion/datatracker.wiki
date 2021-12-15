(If you followed a link looking for a place to experiment with wikiformatting, it has been moved to [EditingSandBox](https://github.com/ietf-svn-conversion/datatracker/wiki/EditingSandBox) to disambiguate page names).

There is a test instance of the datatracker for use in training sessions during and potentially between meetings.

It is kept in sync with the current datatracker release.

The database is resynchronized daily (that means any changes you make will be overwritten by a copy of the production database within a day).

You can login with any valid username (log in as users with different roles to see how the views change by role). All account passwords have been set to 'password'.

It is safe to perform any action, the production database will not be affected. It is safe to perform actions that would send mail in the production system. Any mail that this instance sends is wrapped in a container and sent to the sandbox-mailouput@ietf.org mailing list. It is _not_ sent to the original target addresses.

You can find this test instance at http://sandbox.ietf.org.

You can inspect any mail this instance sends by looking at https://mailarchive.ietf.org/arch/search/?email_list=sandbox-mailoutput

