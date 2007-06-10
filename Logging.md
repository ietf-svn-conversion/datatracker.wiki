# Logging

Python has two logging modules, the general **logging**
(http://docs.python.org/lib/module-logging.html), which is
very capable but also complex; and the **syslog** module
(http://docs.python.org/lib/module-syslog.html), which is
limited to logging to syslog under Unix/Linux, but also
more straight-forward to use.

One of these could replace many of the individual loggers;
e.g., mail_log, do_error_log, db_error_log, update_db_log.

A log facility is available as ietf.util.log; it will log
to syslog facility USER (which normally ends up in /var/log/user.log).

The provided log() function will extract the file, line, and
function from which it is called, and log that together with
the provided message.



