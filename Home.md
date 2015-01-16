Welcome to the logos-v2 wiki!

## Preamble ##

This is where I add any development notes.  Such information such as how to use and extend this bot can be found here.  Note that any relevant documentation, that is available elsewhere, is hyper-linked into this document and should be used to supplement content in this wiki.

The original purpose of this project was to build a viable alternative to the CancelBot biblebot plugin but without its reliance on XChat.  Since then it has become more modular and the bible bot is simply one of its plugins.  In fact now it is a useful starting point for any IRC bot project without the steep learning curve of Supybot or Limnoria.

Note that whilst this project also includes the beginnings of a web project that this is completely optional.  All configuration can be performed from either the command line or from commands issued to the bot from a connected IRC network.

## Design Philosophy ##

The design philosophy is basically "keep it simple and straightforward".  Does the world really need another monster bot like Supybot or Limnoria developed on custom built frameworks?  Whilst I acknowledge that there are sometimes valid reasons to "reinvent the wheel" this project tries not to do it gratuitously.

Other than that the design philosophy pretty much adopts Twisted philosophy for event driven programming and Django for ORM (Object Relational Mapping) and database management.  Their frameworks are _tried and true_ and so I decided I didn't need to make all my own mistakes trying to figure out how to achieve the work they have already accomplished.  

In accordance with this there has been no attempt at adding threading (which would only complicate things and make the code harder to debug).  However if plugin authors want to use threading, and feel their plugin needs it to,  say, work around some blocking problem, then the Twisted threading features are available to them.

## Starting the Bot ##

The minimal command line configuration to start the bot would look like the following: 
```
$ python manage.py run_biblebot -s irc.server.net -n Logos --engine-room='#mybotcontrol' -P password
```

To see all options type the following:
```
$ python manage.py run_biblebot --help
```


# Database #
## Description ##

The various databases is stored in the folder sqlite-databases/.

* default.sqlite3.db
  *  The default django database for storing user session data and other standard django tables.
* bible.sqlite3.db
  *  Contains the actual imported bible translations and generated concordance tables.
* settings.sqlite3.db
  *  Contains the IRC room settings and mIRC colour settings for verse display.

The data model for the bibles.sqlite3.db database is as follows:

![Data Model of Logos](https://raw.githubusercontent.com/kiwiheretic/logos-v2/master/docs/images/LogosDM.png)

(The arrow heads indicate the "one" part of the "one to many" relationship).

* BibleTranslations - contains the short abbreviations for choosing a bible translation from the command line.  (eg:  !kjv john 3:!6)
* BibleBooks - contains the abbreviations for book lookups.  (eg: !jdg 1:1 to lookup Judges chapter 1 verse 1)
* BibleVerses - contains actual text of the bible verse
* BibleConcordance - contains an index for (almost) every word in the verse text back to translation, book, chapter and verse.

You can see the individual fields of each model from the [models.py source](https://github.com/kiwiheretic/logos-v2/blob/master/logos/models.py).

## Improving Performance of sqlite3 ##

With sqlite3 connect to database _bibles.sqlite3.db_

```
$ sqlite3 bibles.sqlite3.db
SQLite version 3.6.20
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> analyze;
sqlite> quit;
$
```

This makes quite an improvement on search times whilst searching for verses with logos-v2.

## Fixing Malformed Database Error ##

Sometimes you see the error _django.db.utils.DatabaseError: database disk image is malformed_.  Sometimes it occurs after running an integrity check though the command line.
```
$ sqlite3 bibles.sqlite3.db
sqlite3> pragma integrity_check;
... errors ...
```

I have seen this happen a few times.  The fix is to export the data out of the database and reimport it using sqlite3 command line utility ...

```
$ sqlite3 bibles.sqlite3.db
.output sql.txt
.dump
.quit
$ sqlite3 new.sqlite3.db
.read sql.txt
.quit
$ rm bibles.sqlite3.db
$ mv new.sqlite3.db bibles.sqlite3.db
```

#### Backing up Sqlite3 database #####

Just copying the file often results in corruption and error above.

This [sqlite3 backup advice](http://stackoverflow.com/questions/25675314/how-to-backup-sqlite-database) seems to be the best so far.


_More to come ..._



### Package Dependencies ###

Currently ...
  * Twisted 14.0
  * Django 1.7
  * Python 2.7
  * django-registration-redux 1.1
  * psutil 2.1.3
  * zope.interface 4.1.1

See the [requirements.txt](https://github.com/kiwiheretic/logos-v2/blob/master/requirements.txt) file in the source tree for most up to date information.

### Database configuration ###

If using sqlite3 database I would say very little at this stage.  Basically all that is needed (and this is taken from the README file) is:

```bash
$ python manage.py syncdb
$ python manage.py syncdb --database=bibles
$ python manage.py syncdb --database=settings
$ python manage.py syncdb --database=game-data
$ python manage.py loaddata --database=game-data scriptures.json
$ python manage.py import
```

**Note:** The import command can take quite a long time to run.

### How to run tests ###

```
$ python manage.py test
```

### Writing tests ###

Currently working on some tests for testing plugins.  For writing tests see [django testing guidelines](https://docs.djangoproject.com/en/1.6/topics/testing/).  I plan on having a better write up here soon. Here is my [initial attempt at writing a test](https://github.com/kiwiheretic/logos-v2/blob/master/bot/tests.py) for the plugin system. 

### My rant about tests ###

Still trying to figure out what constitutes a good test given the unpredictability and potential laggyness of IRC servers in general.  The amount of confusion caused by netsplits and the fact that not all IRC servers behave the same way (notably Undernet servers).

After looking at writing tests at the protocol level I was dumbfounded by the sheer effort there is in in trying to get Twisted tests to work at that level.  The biggest problem was timers and they were not just in my own code.  In my own code I use "anti flood" timers, to stop all the responses from plugins flooding a room.  This in itself has made it impossible for me to use the Twisted testing framework at that level. I've had no recourse but to throw my hands up in defeat.  

### Updated rant or possible solution ###

I may be able to test at protocol level using something like this:

```python
    def test_makeConnection(self):
        """
        Test that the client and server protocol both have makeConnection
        invoked on them by loopbackAsync.
        """
        class TestProtocol(Protocol):
            transport = None
            def makeConnection(self, transport):
                self.transport = transport

        server = TestProtocol()
        client = TestProtocol()
        loopback.loopbackAsync(server, client)
        self.failIfEqual(client.transport, None)
        self.failIfEqual(server.transport, None)
```

Taken from [this post](http://www.math.uiuc.edu/~gfrancis/illimath/windows/aszgard_mini/pylibs/twisted/test/test_loopback.py).  The only trick here is that I think the loopback process continues until loseConnection(...) is called.  So a mock IRC server would have to be used to produce the tests.  Looks like there is the beginnings of an IRC server in Twisted python [in this post](http://stackoverflow.com/questions/3141451/good-example-of-twisted-irc-server).

### Known Issues ###

* Fails to work properly on Undernet servers if bot nickname is greater than 12 characters.  The Undernet server silently truncates the name causing a whole lot of Twisted IRC events to not fire.

### Deployment instructions ###

To be written .... (really, not that complicated though.)

### Contribution guidelines ###

The best way to get started it to checkout a copy of the source code and run it yourself.  You will need access to an IRC server to test it out.

A "Quick Start" way of understanding this bot would be to understand Twisted IRC bots in general.  Here is a [good introduction](http://newcoder.io/~drafts/networks/part-3/) I found on the net.  Then have a look at the [official IRC Twisted documentation](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html)

Any questions regarding this bot, or its documentation, please [open an issue](https://github.com/kiwiheretic/logos-v2/issues) and I will do my best to answer it in a timely manner.

## How to write plugins for the IRC bot ##

Use the [sample plugin](https://github.com/kiwiheretic/logos-v2/blob/master/bot/plugins/sample_plugin.py) as a template.   Uncomment the following line in the source otherwise the plugin will not load:
```python
#plugin = ('sample', 'My Bot Plugin')
```

The plugin structure is loosely based on the [twisted documentation for IRC](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html).  Most of the methods are identical.  The Twisted "reactor" object is passed to the plugin as an instance variable "self.reactor".  See the sample plugin for an example of its use.

The current plugin structure has been designed so that if two separate plugins employ the same regex that
this is detected.  If this happens some disambiguation will be needed.  Lets take the "!help" command.  Its likely that different plugins will have their own help message.  In this case you may need to type "!bible help", "!bot help" or maybe even "!twitter help" for different plugin help messages.  Commands, that don't belong to multiple plugins, may continue to be invoked without the prefix of the plugin identifier.  In the example below the plugin defines an identifier as "my_plugin" so to invoke its help one would type "!my_plugin help".

The plugin will need to define self.commands with the list of commands that it handles.
```python
class MyPlugin(Plugin):
    plugin = ("my_plugin", "Simple Demo Plugin")

    def __init__(self):
        self.commands = ((r"help", self.help, "Prints this help" ),
                        (r"speak (?P<room>#\w+) (?P<spoken_text>.*)", self.speak, "Causes the bot to speak to room"))

    def speak(self, regex, chan, nick, **kwargs):
        room = regex.group('room')
        text = regex.group('spoken_text')
        self.say(room, text)
```
The first parameter is the regex to match for this command, the second is the callable to invoke when the regex is matched, and the third is help text that is printed when someone types !help <plugin-name>.  Notice that the callable "speak" is provided regex as its first parameter.  This is simply a python [regular expression match object](https://docs.python.org/2/library/re.html#match-objects).

### Code review ###

To be written ...
### Who do I talk to? ###

* Repo owner or admin

kiwiheretic (at) myself (dot) com

## To Do (Roadmap?) ##

* Rewrite the authentication system.
  * To use [Django authentication permission system](https://docs.djangoproject.com/en/1.7/topics/auth/customizing/#custom-permissions).
  * Create a [Django management command](https://docs.djangoproject.com/en/1.7/howto/custom-management-commands/), called "admin", which will allow for creation of authentication 
credentials and assigning of permissions (rather than those lame !sysauth and !auth IRC commands currently used).
  * Make bot password settable from admin command (and deprecate command line option).
* mIRC Colours
  * Make configurable mIRC colours for bible verses from web interface (in progress)
  * Make configurable mIRC colours for bible verses from private window in IRC
* Plugin System Improvement
  * Design a way of keeping plugin commands from clobbering one another or one plugin from hiding commands from another plugin with a command having the same regex.  **[Testing, commit [b842080](https://github.com/kiwiheretic/logos-v2/commit/b842080fc944c5d3f999da549be32782317da00a)]**
  * Write room management IRC bot plugin
  * Add [wordpress functionality](https://python-wordpress-xmlrpc.readthedocs.org/en/latest/ref/wordpress.html) to a bot plugin.
  * Make the plugin system more modular.  Preferably each should be in its own folder within the plugin folder.
  * Add web page configuration capability to plugin system.
  * Design a web page for fast and easy web scraping addon creation using a web wizard.  Kind of a "design your own plugin" web wizard.
  * Look at what's involved in making the bot compatible with supybot plugins (if feasible).
* Rewrite the [internal web server](https://github.com/kiwiheretic/logos-v2/blob/master/bot/simple_webserver.py) to be more django-like and use the [django template system](https://docs.djangoproject.com/en/1.7/#the-template-layer).  _Do we really need a separate internal web server in the bot?_
* Add command line option to allow bot to use SSL for IRC connections.  (Harder than what it looks and tends to break compatibility with Windows installs.)
* ~~Look at what's involved in making the blocking database calls asynchronous within Twisted.  I need to check to see if the django ORM can be used in a thread safe manner and therefore relegated to a separate thread.~~  (Rather complicated and involved I suspect for the sake of purity.  The reactor object is available to plugin authors and I think that is all that is needed.)
* Write a web page to perform bot functions (like join, part rooms)

* Be the first IRC bot to land on the moon ;)