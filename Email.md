# E-Mail

The system sends email to ietf.tracker.archive@gmail.com when sending email.  Depending on the mode, it will do different things:

 * Production: it will send to the actual recipients, and will send a copy to gmail.
 * Testing: it will send only to gmail.
 * Development: it will send only to gmail.

When a Python exceptions happens in production mode, that will also cause
an email to be sent.

The gmail account has filters to classify these messages with gmail "labels".

The gmail account to log into is ietf.tracker.archive. The password is known by
(at least) Glen, Henrik, Bill, and Pasi.

