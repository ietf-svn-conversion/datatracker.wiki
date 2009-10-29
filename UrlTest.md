# [UrlTest](https://github.com/ietf-svn-conversion/datatracker/wiki/UrlTest)

The contents of this page are badly out-of-date; see [Testing](https://github.com/ietf-svn-conversion/datatracker/wiki/Testing#) for more recent documentation about testing.

----

# Old Information
An URL test facility has been added to to the project as a 
[UnitTest](http://docs.python.org/lib/module-unittest.html), since Django already 
[supports UnitTests](http://www.djangoproject.com/documentation/0.96/testing/),
and makes it easy to run them.

By default, the [UrlTest](https://github.com/ietf-svn-conversion/datatracker/wiki/UrlTest) will extact all application urls from the django urls.py
files, and try to retrieve each one of them which doesn't seem to require any
parameters.  This should cover all top-level application pages, but not any
pages which extract and show information from the database specific for a draft,
ballot, IPR disclosure, or whatever.

In order to cover those, the [UrlTest](https://github.com/ietf-svn-conversion/datatracker/wiki/UrlTest) will look in each application directory for
a file named `testurl.list`, and read that as a specification of what files
to test, and what is expected.

This is the format of the `testurl.list` file:
```

# Comments are permitted if prefixed by a hash sign

# Blank lines are also permitted.  The significant lines consist of
# three white-space separated fields, where the third is optional:

# HTTP code	URL to test		URL to compare with
200		/ipr/			https://datatracker.ietf.org/public/ipr_list.cgi
302		/accounts/profile/	# Expect a redirect
skip		/admin/			# Don't test the admin interface
200,404		/accounts/		# Multiple codes may be given, comma-separated
#200, 404	/accounts/		# but this won't work

```

If the third column is omitted, only a verification of the expected
http result code will be done.  If the third column is supplied, the
URL will be fetched, and the significant text will be extracted from
both the test-url and known good url, and compared.  Any differences
will be shown in the [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) test results.  After inspecting the
diff, and finding it acceptable, you can place a copy of the diff
under the test/diff/ directory, with the same name as the URL-to-test,
except that all "/" characters should be converted to underscore.

So for instance, for the first URL in the sample above, a diff file
would be `test/diff/_ipr_`.

