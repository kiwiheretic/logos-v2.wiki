## Folder Structure ##

There is a certain layout to the code base and for the most part it follows the typical Django project
layout.  The main folders at a glance:

* logos/ - This is the principle django project, contains [settings.py](https://docs.djangoproject.com/en/1.7/topics/settings/), and starts the bot, etc.
* bibles/ - contains all the text files for importing into database, used by *bibleapp*.
* bibleapp/ - django app for the bible part of the bot
* cloud_notes/ - django app for the cloud notes web and bot app
* cloud_memos/ - django app for the cloud memos web and bot app
* pybb/ - django forum app that is pretty basic from the [pybb open source project](https://pythonhosted.org/pybb/)
* room_manage/ - django web and bot app for IRC room management (in development)
* assets/ - css and js for the web pages
* vendor/ - not currently used, was testing *codemirror* project
* templates/ - html templates, mainly base templates
* sqlite-databases/ - where the database files are stored
* bot/ - NON-django Twisted code, mainly IRC event handling

## IRC Factory and IRC Bot ##

This stuff discussed here is primarily located in the bot/ folder.
Logos is fairly heavily uses and bases its code templates on the Twisted library.  The main IRC bot is in the bot/ folder and simply handles (or redirects) twisted events and many of the events are directed to any installed plugins.

![Logos UML diagram](https://raw.githubusercontent.com/kiwiheretic/logos-v2/master/docs/images/logos-uml.png)

_IRCFactory_ and _IRCBot_ are simply subclasses of the Twisted client factory and Twisted IRC protocol objects respectively.

A quick note to clear up any confusion.  The _plugins_ attribute of _IRCBot_ is simply a reference to a single _pluginDespatcher_ object.  It is not really a list of plugins.  That role is relegated to the _pluginDespatcher_ class itself.  Therefore this attribute is badly named and should really be renamed at some point for code clarity.

_NicksDB_ is an in-memory "database" (probably better termed a python object containing a number of dictionaries) of all the nicks the bot has collected and knows about.  This is essentially to remove the necessity of individual plugins from having to create and maintain their own nickname databases.

_AuthenticatedUsers_ is a class that keeps track of all the users that are currently logged into the bot.
