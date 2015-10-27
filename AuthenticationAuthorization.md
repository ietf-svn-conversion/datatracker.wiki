# Authentication and Authorization

The content of this page has been commented out as it was badly out of date.  Adding a description of the
current Authentication/Authorization setup (Django with a email roundtrip for email validation) would be
welcome.

<!--

This page describes how authentication and authorization works
currently (as of January 2010).

Apache is configured to use normal HTTP basic authentication for the
/accounts/login/ URL (more details below). The Apache authentication
uses normal htpasswd files, maintained by the secretariat manually
(change requests via email/RT). For the time being, there is no
automatic functionality for creating accounts or resetting lost
passwords.

The results of this authentication are used in Django via 
[RemoteUserBackend](http://docs.djangoproject.com/en/dev/howto/auth-remote-user/) and the code under ietf/ietfauth/.  
Note that Apache will not request authentication for any other URL
than /accounts/login/; instead, access control is done by Django code
(based on a cookie set by the login page). 

Pages that absolutely require authentication redirect the client to /accounts/login/; for an example, see iesg/views.py (look for "group_required"). 
Other pages may show different views to unauthenticated users. For example, anyone can view the document page, but the "Edit" button is visible only for IESG members (see templates/idrfc/doc_main.html and look for "in_group").

For authorization information (who is allowed to do what), Django uses the existing database tables (used by current Perl CGI scripts) that tell e.g. which users are IESG members, who is chairing what WG, and so on. These tables
are used to populate the Django group memberships when the user logs 
in (see ietfauth/auth.py). 

Currently, five different groups/roles are supported: Area_Director,
IETF_Chair, IAB_Chair, IRTF_Chair, and Secretariat. It is expected that more will be added in the future (for example, WG or BOF chairs are allowed to upload agendas/slides/minutes). Some of these can be based on information in the database. The secretariat
also maintains couple of access control lists in Apache (used to restricting
e.g. IESG-internal web pages); if needed, these files could be read 
by Django and used to populate group memberships.

## Testing Authentication Code

Since Django relies on Apache for user authentication, this means "manage.py runserver" does not work as-is for testing access-controlled functionality.

For simple testing, you can set the REMOTE_USER environment variable;
for example:

```
REMOTE_USER=foo.bar@example.com PYTHONPATH=../ python manage.py runserver localhost:<port>
```

For full testing, you may want to run Django via Apache.

```
<Location "/">
  PythonPath "['/home/yourname/directory/2.00/'] + sys.path"
  SetHandler python-program			 
  PythonHandler django.core.handlers.modpython
  SetEnv DJANGO_SETTINGS_MODULE ietf.settings 
  PythonDebug On
</Location>
<LocationMatch "^/accounts/login/">
  AuthType Basic
  AuthName "IETF Datatracker"
  AuthUserFile "/home/yourname/apache.passwd"
  require valid-user
</LocationMatch>
<LocationMatch "^/(robots.txt|images|css|js|media)"> 
  SetHandler None
</LocationMatch> 
```

--------------------

## Current plan (September 2009)

 * We're beginning to add access-controlled functionality to the Django datatracker code, since it makes no sense to have totally separate "public tracker" and "non-public tracker" code.  The first access-controlled functionality will be common tasks done by IESG (such as balloting).

 * When moving access-controlled functionality to Django, the first priority is given to functionality used by several community members (as opposed to functionality used only by the secretariat) that is used often (not just once a month) and that's relatively simple.  The amount and complexity of the code should be kept limited, since bugs in code that modifies the database could have more serious consequences than public read-only pages.

 * For authentication, the existing Apache htpasswd files will be used. These files are maintained by the secretariat the same way as currently (change requests via email/RT). For the time being, there won't be any automatic functionality for creating accounts or resetting lost passwords.

 * The Django code will not access the htpasswd files in any way; the actual authentication is done by Apache. Apache configuration needs to be modified so that "/login/" URL (or something -- details TBD) requires a password.  Django's authentication framework gets the user name from the REMOTE_USER environment variable set by Apache (this requires Django version 1.1).

 * Apache will not request authentication for any other URLs; instead, access control is done by Django code (based on a cookie set by the login page). Pages that absolutely require authentication would redirect the client to /login/; other pages might show different views to unauthenticated users (e.g., anyone can view the ballot page, but the "Edit" button is visible only for IESG members).

 * For authorization information (who is allowed to do what), Django will use the existing database tables (used by current Perl CGI scripts) that tell e.g. which users are IESG members, who is chairing what WG, and so on. It would also be possible to read the Apache's .perms file, but it's not clear if this would be needed.

 * I have not yet worked out all the details how this will be implemented, especially how this works with Django's Group and Permission objects.

The next actions will be 

 * Henrik and Pasi will work on getting the current functionality (without authentication) working with Django 1.1, and deploying it (possibly even before Hiroshima).

 * Pasi will modify the Django authentication code to implement the above, and do one simple access-controlled functionality (probably IESG balloting) as an example/test.

 * Henrik will talk with Glen about using Django's admin framework to replace some of the current secretariat tools.


----

## Old Information (pre-September 2009)

We're using django's authentication system, with a custom backend that allows using email addresses as the username, and .htaccess-style crypt passwords for transition.  This means that users log in via a form and the fact that they are logged in is stored in the session, which is cookie-based.  The default lifetime for this session cookie is 2 weeks, but that is configurable in the django settings.

4a1a2c6f11add2a79c0413460baf1cf0610b5398 is the intial commit of a self-service account system on the auth branch.  This branch should live only until we decide to deploy django accounts in production; until then it's for testing.

#149 tracks some of the ideas about authentication (and in fact would probably have been better as a wiki page, not a ticket).

### Authorization

django permissions allow some authorization info, but we need more flexible things like "wg chair or wg secretary can _".  One thought is to have a generic relation to these common tables (e.g., a permission assigned to "wg chair" by content type is one of the current user's permissions if the current user is the wg chair of the appropriate wg - thus permissions are a little bit more dynamic than the current django infrastructure envisions.)

We should also be able to assign permissions to roles, e.g., "IETF chair can _", "NOMCOM chair can _", "IAD can _".  What about "the wg's AD can _"?
### Role Based Authorization
#### Roles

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

#### Contexts

Each operation should set these contexts (if they are valid for the
query) before doing the actual query for permissions.

 * filename (actually the `InternetDraft` object)
 * group-name (BOF/WG/Pseudo)


#### Processing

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

#### Roles => cached data mapping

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



-->
