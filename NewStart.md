[[PageOutline(2-3)]]

# The Datatracker Script Conversion Project

These are the project pages for the project to convert the original Perl-based
datatracker.ietf.org web-site to a design which uses a database abstraction layer
to hide some of the nitty-gritty details of database access, and uses templates
to separate the html presentation details from the content generation.

The [django](http://djangoproject.org) framework has been chosen as a good base
for the project.


## Phase 1

Replace all no-authentication-required tools.

## Phase 2

Replace authentication-required tools.  This means building an authentication system, hooking into django's authentication framework either with the existing apache authentication or with other.  Note that datatracker.ietf.org uses basic authentication, but django doesn't support old-style DES passwords.  (Perhaps we can supply our own auth class with its own check_password function - this is to look into)
