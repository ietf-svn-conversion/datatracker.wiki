# Redirects

This will probably be its own django application, with a database table to track redirects.

table contents:

 * cgi script name
 * new url, in python string format, which will be rendered % { dict of cgi parameters }
 * default command, which will be removed from the new url
 * url base of new tool


xample of default command: redirecting /public/pidtracker.cgi to /idtracker/%{dTag}/%{command}/ but remove view_id/ from the url because that's the default action.

 * This is now implemented and partly tested.  It was somewhat naive.  Different commands will require different new url formats; this may work as 2 tables, one being the cgi script name and the command parameter name, and the other having command values and new urls.

 * Really, there are 3 things here:
   * CGI script
   * New URL suffix (e.g., %(dTag)s/%(command)s/) and piece to remove
   * Set of command values for each URL suffix (e.g., everything that takes a dTag can point to the same URL suffix)


(note: don't know how to handle rfc_flag requiring a different new url - is it enough to have two new urls and a field that says what to use to decide which to use, or does it just get to code at that point?)

Also, anything that's too complex for the database table can be handled by a custom view and an entry in urls.



## Alternative possibility

Another possibility, if the cgi parameters don't need too much mangling, is to
do this with Apache's 
[RedirectMatch](http://httpd.apache.org/docs/2.2/mod/mod_alias.html#redirectmatch) or mod_rewrite rules.

 * Full compatability with certain scripts will requre cgi parameter mangling.  While I think mod_rewrite can do this (since I think mod_rewrite is probably turing-complete), it's probably easier to write this fairly simple bit.  Remember that we don't have to write any code to get a database administration front end for the table.

Ok.  I was thinking a bit of the overhead, but this is much less an issue with
fastcgi (or mod_python, for that matter -- I haven't checked if that's an
option and whether it buys anything over fastcgi) than if this was to be done
by regular cgi scripts.

 * mod_python is the preferred method, apparently; I was planning on fastcgi for my server so that I didn't have to load Yet Another Module.
