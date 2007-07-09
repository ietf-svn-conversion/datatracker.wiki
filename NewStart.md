[[PageOutline(2-3)]]

# The Datatracker Script Conversion Project

These are the project pages for the project to convert the original Perl-based
datatracker.ietf.org web-site to a design which uses a database abstraction layer
to hide some of the nitty-gritty details of database access, and uses templates
to separate the html presentation details from the content generation.

The [django](http://djangoproject.org) framework has been chosen as a good base
for the project.

## Avoiding Second System Syndrome

As tempting as it is to do otherwise, the decision was made that the first 
phase of the project should strive to replicate the original view as much as possible,
in order to avoid spending time on feature creep and look-and-feel design and
discussions.

Another pass to update the look-and-feel across the board can be done later.

## Phase 1: Replace public pages

Replace all no-authentication-required tools.

## Phase 2: Replace restricted pages

Replace authentication-required tools.

This means building an authentication system, hooking into django's authentication framework either with the existing apache authentication or with other.  Note that datatracker.ietf.org uses basic authentication, but django doesn't support old-style DES passwords.  (Perhaps we can supply our own auth class with its own check_password function - this is to look into)
