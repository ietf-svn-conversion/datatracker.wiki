# [BuildBot](https://github.com/ietf-svn-conversion/datatracker/wiki/BuildBot) 

This page is out-of-date; we are not currently (October 2009) 
using a buildbot.

----

# Old Information Follows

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
a menu-entry, template and stylesheet for the Trac integration.

The egg is available for download here: 
[attachment:TracBuildBotView-0.21-py2.4.egg?format=raw TracBuildBotView-0.21-py2.4.egg]
and these are the installation instructions:

 * run easy_install on the egg:
   ```
	$ easy_install TracBuildBotView-0.21-py2.4.egg
   ```
 * add to your trac.ini a new section [buildbot]:
   ```
	[buildbot]
	# Replace the URL with the appropriate value for your buildbot:
	buildbot_url = http://localhost:8010
   ```
 * add to your trac.ini, under [components]:
   ```
	[components]
	buildbottrac.* = enabled
   ```
 * add to your trac.ini, under [trac]:
   ```
	mainnav = wiki,timeline,roadmap,browser,buildbot,tickets,newticket
   ```
 * in your buildbot's master.cfg, add a waterfall status target (the port
   number must match what you specified in trac.ini):
   ```
	import buildbottrac.html
	c['status'].append(buildbottrac.html.Waterfall(http_port=8010))
   ```
 * restart your buildbot, and maybe reload apache:
   ```
	$ sudo /etc/init.d/buildbot restart
	$ sudo /etc/init.d/apache reload
   ```
# Attachments

- [TracBuildBotView-0.21-py2.4.egg](https://raw.githubusercontent.com/ietf-tools/svntrac-converted-attachments/main/datatracker/attachments/wiki/cd5/cd5ceb6d6c78054365efc32a2901aba9fa614752/668a2c0c0d7d11905afc6b34dda6c0dbfd07f5ba.egg)
