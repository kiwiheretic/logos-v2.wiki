## IRC Factory and IRC Bot ##

Logos is fairly heavily uses and bases its code templates on the Twisted library.  The main IRC bot is in the bot/ folder and simply handles (or redirects) twisted events and many of the events are directed to any installed plugins.

![Logos UML diagram](https://raw.githubusercontent.com/kiwiheretic/logos-v2/master/docs/images/logos-uml.png)

_IRCFactory_ and _IRCBot_ are simply subclasses of the Twisted client factory and Twisted IRC protocol objects respectively.

A quick note to clear up any confusion.  The _plugins_ attribute of _IRCBot_ is simply a reference to a single _pluginDespatcher_ object.  It is not really a list of plugins.  That role is relegated to the _pluginDespatcher_ class itself.  Therefore this attribute is badly named and should really be renamed at some point for code clarity.

_NicksDB_ is an in-memory "database" (probably better termed a python object containing a number of dictionaries) of all the nicks the bot has collected and knows about.  This is essentially to remove the necessity of individual plugins from having to create and maintain their own nickname databases.

_AuthenticatedUsers_ is a class that keeps track of all the users that are currently logged into the bot.
