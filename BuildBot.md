# [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) 

Generally speaking, a buildbot is an automated system which either
continually or triggered by repository changes goes through the
process of checking out the most recent code in the repository,
building it, running tests, collecting the results and presenting
them to the developers.

The most well-known buildbot is probably the Mozilla Project's
[Tinderbox](http://http://www.mozilla.org/tinderbox.html), but there
also exists a quite capable buildbot written in python, called
simply [[BuildBot](http://buildbot.org/)(https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot)].

For this project, an integration has been done between Trac and
[[BuildBot](http://buildbot.org/)(https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot)], installed for this Trac instance
and also available as a 
[Python Egg](http://peak.telecommunity.com/DevCenter/PythonEggs)

The package provides changes the output from the buildbot so that
it gives links to the Trac changesets and repository, and it provides
a menu-entry, template and stylesheet for the Trac integration.# Attachments

- [TracBuildBotView-0.21-py2.4.egg](https://raw.githubusercontent.com/ietf-tools/svntrac-converted-attachments/main/datatracker/attachments/wiki/cd5/cd5ceb6d6c78054365efc32a2901aba9fa614752/668a2c0c0d7d11905afc6b34dda6c0dbfd07f5ba.egg)
