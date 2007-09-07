# Authentication

We're using django's authentication system, with a custom backend that allows using email addresses as the username, and .htaccess-style crypt passwords for transition.  This means that users log in via a form and the fact that they are logged in is stored in the session, which is cookie-based.  The default lifetime for this session cookie is 2 weeks, but that is configurable in the django settings.

4a1a2c6f11add2a79c0413460baf1cf0610b5398 is the intial commit of a self-service account system on the auth branch.  This branch should live only until we decide to deploy django accounts in production; until then it's for testing.

#149 tracks some of the ideas about authentication (and in fact would probably have been better as a wiki page, not a ticket).

# Authorization

django permissions allow some authorization info, but we need more flexible things like "wg chair or wg secretary can ___".  One thought is to have a generic relation to these common tables (e.g., a permission assigned to "wg chair" by content type is one of the current user's permissions if the current user is the wg chair of the appropriate wg - thus permissions are a little bit more dynamic than the current django infrastructure envisions.)

We should also be able to assign permissions to roles, e.g., "IETF chair can ___", "NOMCOM chair can ___", "IAD can ___".  What about "the wg's AD can ___"?
