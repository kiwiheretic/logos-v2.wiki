## Introduction ##

This is where I add any development notes.  Such information such as how to use and extend this bot can be found here.  Note that any relevant documentation, that is available elsewhere, is hyper-linked into this document and should be used to supplement content in this wiki.

## Design Philosophy ##

The design philosophy is basically "keep it simple and straightforward".  Does the world really need another monster bot like Supybot or Limnoria developed on custom built frameworks?  Whilst I acknowledge that there are sometimes valid reasons to "reinvent the wheel" this project tries not to do it gratuitously.

Other than that the design philosophy pretty much adopts Twisted philosophy for event driven programming and Django for ORM (Object Relational Mapping) and database management.  Their frameworks are _tried and true_ and so I decided I didn't need to make all my own mistakes trying to figure out how to achieve the work they have already accomplished.  

In accordance with this there has been no attempt at adding threading (which would only complicate things and make the code harder to debug).  However if plugin authors want to use threading, and feel their plugin needs it to,  say, work around some blocking problem, then the Twisted threading features are available to them.

### Cron Jobs ###

One of the things I have recently discovered is that web services requests seems to not only momentarily block the bot, they also seem to cause it to permanently slow down until restarted.  I dont really understand why this is happening or not properly.  However, moving these web requests to a django management task run by a periodic cron scheduler seems to have solved this problem (or at least moved the problem to a place where it doesn't matter).

### Why not threads? ###

I haven't ruled out threading for plugins but threads come at a cost.  Basically, RAM, and I'm developing on a 512Mb Ram VPS at the moment.  I figured the most conservative estimate for the number of threads will be the number of active plugins multiplied by the number of active networks.  (Network instances don't share plugins.  The reasoning there is to try and isolate a plugin failure causing the bot to fail in several IRC networks.)

I don't think there is any advantage to having a thread pool as that would only cause more potential failure points.  (One rogue plugin could stall all available threads causing the entire bot to crash!)  Therefore it would be best to statically assign each plugin to a separate thread.

Probably not too much work but it will necessitate me putting mutexes around the input and output queues and hopefully not creating deadlocks. I would probably implement this as a conditional command line flag which can be turned on or off.  Something like **--threads** . 

I looked at adding threads and even had a go at partially implementing.  
The only read advantage of threads for the plugin system is that it mitigates
the effect of blocking code and handles exceptions slightly better.  It didn't really
make sense to allocate more than one thread per plugin (or network-plugin) because 
if a service stalled, perhaps due to a online service going down, then throwing more 
threads at the problem achieves nothing and wastes ram. 

The more practical problem is that threads stalls the bot from exiting properly (even with Ctrl-C) and
this was a major pain.  Even checking that all the threads were exiting properly still stalled
an orderly shutdown.  I am wondering if python 2.7 imports of some python libraries are simply not thread safe
and even though the threads all exit some resource is just simply not "letting go".  Therefore a gradual move to
python 3 and AsyncIO may be the real answer to these problems.

### Threads don't solve everything ###

Threads don't help much with cpu bound tasks.  I found this to be the case with the symbolics plugin. It created excessive blocking to the bot.  So I moved this code to a separate Twisted UDP server run as a Django management task.  The plugin now simply acts as a UDP client to the symbolics UDP server running as a seperate process.

### Why not use Celery for asynchronous tasks? ###

I had a look at Celery and ran into a number of problems.  One was its comparatively 
large memory footprint.  Secondly the Celery server wouldn't terminate nicely with SIGTERM
but only with SIGKILL.  I didn't want to use anything this unstable in my project.  Thirdly
the Celery project only offers support through StackExchange which is a platform that is not free speech but
is designed, by their own admission, to suppress discussion.  Therefore I considered not a good fit for this
project.

Hence I decided to simply use my own UDP server to handle messages and if I need
to send responses I might eventually use redis or memcached myself.  Actually I currently lean towards using the Django 
key-value caching store in a backend agnostic fashion (if I need such a solution).

### Contribution guidelines ###

The best way to get started it to checkout a copy of the source code and run it yourself.  You will need access to an IRC server to test it out.

A "Quick Start" way of understanding this bot would be to understand Twisted IRC bots in general.  Here is a [good introduction](http://newcoder.io/~drafts/networks/part-3/) I found on the net.  Then have a look at the [official IRC Twisted documentation](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html)

Any questions regarding this bot, or its documentation, please [open an issue](https://github.com/kiwiheretic/logos-v2/issues) and I will do my best to answer it in a timely manner.

See also [writing plugins.](https://github.com/kiwiheretic/logos-v2/wiki/Writing-Plugins)

### Code review ###

To be written ...
What actually is a _code review_?  Hmmmmm

### Why did you use a blocky Django ORM inside Twisted? ###

Basically because I am lazy and I didn't want to make my life unnecessarily hard.  I know this is technically wrong and there is a performance penalty for doing that but the code is so much easier to write, follow and understand
if I don't try and make everything asynchronous.  In my book, code readability counts!!  In practice, IRC networks are
so laggy they dwarf any small amount of performance losses caused by ORM blocking calls. 

### Will this project eventually support Python 3? ###

Possibly, this is a long term goal to port this bot to Python 3.  However Twisted is not currently supported by Python 3 so usage of Twisted libraries could not be carried over.  Twisted has a [road map](https://twistedmatrix.com/trac/wiki/Plan/Python3) to support Python 3 themselves so
maybe if I wait long enough maybe this problem will go away. There is not much in the way of Asynchronous Networking libraries currently supported by Python 3.  Have been looking at the possibility of using [Asyncio Library] (https://docs.python.org/3/library/asyncio.html) but this needs a fair amount of work to change over.

### Writing tests ###

Writing test cases is pretty much based on python 2.7 [unittest](https://docs.python.org/2/library/unittest.html) testing.  The key difference is that you subclass your test from _LogosTestCase_ rather than _unittest.TestCase_.  Tests can be invoked from the Django system by typing:
```
python manage.py test
```
Other [Django testing documentation](https://docs.djangoproject.com/en/1.7/topics/testing/) may be useful also.  I plan on having a better write up here soon. Here is my [sample test for the bible plugin](https://github.com/kiwiheretic/logos-v2/blob/master/plugins/bible/tests.py) for the plugin system. Basically any python file that begins with _test_ will be invoked by the Django testing framework.  If writing a new bot plugin then its a good idea to put the test file in the same folder as the plugin.py file.

### My rant about tests ###

Still trying to figure out what constitutes a good test given the unpredictability and potential laggyness of IRC servers in general.  The amount of confusion caused by netsplits and the fact that not all IRC servers behave the same way (notably Undernet servers).

After looking at writing tests at the protocol level I was dumbfounded by the sheer effort there is in in trying to get Twisted tests to work at that level.  The biggest problem was timers and they were not just in my own code.  In my own code I use "anti flood" timers, to stop all the responses from plugins flooding a room.  This in itself has made it impossible for me to use the Twisted testing framework at that level. I've had no recourse but to throw my hands up in defeat.  

### Possible answer to rant ###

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

### Logos Code Walkthrough ###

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

### To Do (Roadmap?) ###

* Rewrite the authentication system.
  * Completed in commit ebce99d625be95dfa66d2f18095aae2f66afaae9.  The authentication system now uses Django authentication with Guardian permissions.
  * Make usernames (nicks) [case independent](http://blog.shopfiber.com/?p=220) in the database. [commit e30bfd31]
* mIRC Colours
  * Make configurable mIRC colours for bible verses from web interface (in progress)
  * Make configurable mIRC colours for bible verses from private window in IRC
* Plugin System Improvement
  * Create a mechanism for activating or deactivating plugins on a per room basis.  This should have an "enable_plugins" permission in the permission system.  **[commit b0f7978](https://github.com/kiwiheretic/logos-v2/commit/b0f7978087603b4b8375ad99ae1035f82c430737)]**
  * Design a way of keeping plugin commands from clobbering one another or one plugin from hiding commands from another plugin with a command having the same regex.  **[Testing, commit [b842080](https://github.com/kiwiheretic/logos-v2/commit/b842080fc944c5d3f999da549be32782317da00a)]**
  * Write room management IRC bot plugin
  * ~~Add [wordpress functionality](https://python-wordpress-xmlrpc.readthedocs.org/en/latest/ref/wordpress.html) to a bot plugin.~~ (Superceded by NoteServ or Cloud Notes).
  * Make the plugin system more modular.  Preferably each should be in its own folder within the plugin folder [completed commit a059f14].
  * Add web page configuration capability to plugin system. (in progress.)
  * Design a web page for fast and easy web scraping addon creation using a web wizard.  Kind of a "design your own plugin" web wizard.
* Write a web page to perform bot functions (like join, part rooms)
* Be the first IRC bot to land on the moon ;)

## To do or not to do (that is the question) ##

Sometimes it seems as though what might otherwise be a good idea starts to look impractical later on down the track.  I've listed some of these things here and maybe at some point in the future they will be revisited.

* Look at what's involved in making the blocking database calls asynchronous within Twisted.  I need to check to see if the django ORM can be used in a thread safe manner and therefore relegated to a separate thread.  (Rather complicated and involved I suspect for the sake of purity.  The reactor object is available to plugin authors and I think that is all that is needed.)
* Look at what's involved in making the bot compatible with supybot plugins (if feasible).
* Add command line option to allow bot to use SSL for IRC connections.  (Harder than what it looks and tends to break compatibility with Windows installs.)

