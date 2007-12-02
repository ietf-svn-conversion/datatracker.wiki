# Authentication

We're using django's authentication system, with a custom backend that allows using email addresses as the username, and .htaccess-style crypt passwords for transition.  This means that users log in via a form and the fact that they are logged in is stored in the session, which is cookie-based.  The default lifetime for this session cookie is 2 weeks, but that is configurable in the django settings.

4a1a2c6f11add2a79c0413460baf1cf0610b5398 is the intial commit of a self-service account system on the auth branch.  This branch should live only until we decide to deploy django accounts in production; until then it's for testing.

#149 tracks some of the ideas about authentication (and in fact would probably have been better as a wiki page, not a ticket).

# Authorization

django permissions allow some authorization info, but we need more flexible things like "wg chair or wg secretary can _".  One thought is to have a generic relation to these common tables (e.g., a permission assigned to "wg chair" by content type is one of the current user's permissions if the current user is the wg chair of the appropriate wg - thus permissions are a little bit more dynamic than the current django infrastructure envisions.)

We should also be able to assign permissions to roles, e.g., "IETF chair can _", "NOMCOM chair can _", "IAD can _".  What about "the wg's AD can _"?
# Role Based Authorization
## Roles

There is multiple roles where each user can be in. Most of the roles
have also context associated to it, i.e. user gains permission for
that role only if the context also matches.

 * WG Chair
 * WG Secretary
 * Area Director
 * Author
 * Participant
 * Advisory
 * WG Editor
 * IETF Role (there is no context that could be used for this)

## Contexts

Each operation should set these contexts (if they are valid for the
query) before doing the actual query for permissions.

 * filename (actually the `InternetDraft` object)
 * group-name (BOF/WG/Pseudo)


## Processing

 1. map user to the set of roles with partial expansion of the valid contexts
  * Cached in the session, re-evaluated on request.
  * Fixed python code to user name and convert it to list of roles with
    filter (i.e. it will say "WG Chair if <group> in (set)", or "Author
    if <filename> in (set)")
  * Check "Roles => cached data mapping" section for more information
    how information is cached.
 1. Filter all roles as to their relevance in this context
  * i.e. take the set of roles with filters, and check the
    filters based on the context variables.
  * If we do not have group-name given we take the `group` field
    from the `InternetDraft` object
  * Then we check the cached `GroupSet` hash and see if the
    group name given by the context is there, if so we say this
    role is relevant to this query.
    I.e. `push(@new_groups, @{$GroupSet{$group]);`
  * Then we check the `InternetDraft` object and see if `filename`
    from there is listed in the the cached `Filename` hash.
    I.e `push(@new_groups, @{$FilenameSet{InternetDraft.filename])`
  * Finally we add non context base roles (`AddedGroupsSet`) to the list.
 1. Roles that match add permissions from the django group with same name
  * Those django groups do not have any members, but they have
    some permissions. 

## Roles => cached data mapping

 WG Chair::
	  `GroupSet :# SELECT group_acronym FROM GChairs WHERE person <user>`
 WG Secretary::
	  `GroupSet :# SELECT group_acronym FROM GSecretaries WHERE person <user>`
 WG Editor::
	  `GroupSet :# SELECT group_acronym FROM GEditors WHERE person <user>`
 Area Director::
	  `GroupSet :# SELECT group FROM AreaGroup,AreaDirectors WHERE AreaGroup.area AreaDirectors.area AND AreaDirectors.person = <user>`
 IETF Role::
	  No context, so might need to be special case, so most likely
	  just:
	  `AddedGroupSet :# SELECT role_name FROM role WHERE person <user>`
 Author::
	  `FilenameSet :# SELECT document FROM IDAuthors WHERE person <user>`
 Participant::
	  not there yet, but will be something like:
	  `GroupSet :# SELECT group_acronym FROM GParticipants WHERE person <user>`
 Advisory::
	  `GroupSet :# SELECT group_acronym FROM GTechAdvisors WHERE person <user>`
	  
Those *Set can be represented as hash table using the value returned
by SELECT as key and list of Roles as a value, i.e. in pseudo perl
code: `map { push(@{$GroupSet{$_], $Role); } (SELECT ...)`

