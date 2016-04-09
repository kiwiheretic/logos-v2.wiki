Welcome to the logos-v2 wiki!

## Preamble ##

This is where I add any development notes.  Such information such as how to use and extend this bot can be found here.  Note that any relevant documentation, that is available elsewhere, is hyper-linked into this document and should be used to supplement content in this wiki.

The original purpose of this project was to build a viable alternative to the CancelBot biblebot plugin but without its reliance on XChat.  Since then it has become more modular and the bible bot is simply one of its plugins.  In fact now it is a useful starting point for any IRC bot project without the steep learning curve of Supybot or Limnoria.

Note that whilst this project also includes the beginnings of a web project that this is completely optional.  All configuration can be performed from either the command line or from commands issued to the bot from a connected IRC network.

## Design Philosophy ##

The design philosophy is basically "keep it simple and straightforward".  Does the world really need another monster bot like Supybot or Limnoria developed on custom built frameworks?  Whilst I acknowledge that there are sometimes valid reasons to "reinvent the wheel" this project tries not to do it gratuitously.

Other than that the design philosophy pretty much adopts Twisted philosophy for event driven programming and Django for ORM (Object Relational Mapping) and database management.  Their frameworks are _tried and true_ and so I decided I didn't need to make all my own mistakes trying to figure out how to achieve the work they have already accomplished.  

In accordance with this there has been no attempt at adding threading (which would only complicate things and make the code harder to debug).  However if plugin authors want to use threading, and feel their plugin needs it to,  say, work around some blocking problem, then the Twisted threading features are available to them.

### Why did you use a blocky Django ORM inside Twisted? ###

Basically because I am lazy and I didn't want to make my life unnecessarily hard.  I know this is technically wrong and there is a performance penalty for doing that but the code is so much easier to write, follow and understand
if I don't try and make everything asynchronous.  In my book, code readability counts!!  In practice, IRC networks are
so laggy they dwarf any small amount of performance losses caused by ORM blocking calls. 

### Will this project eventually support Python 3? ###

Possibly, this is a long term goal to port this bot to Python 3.  However Twisted is not currently supported by Python 3 so usage of Twisted libraries could not be carried over.  Twisted has a [road map](https://twistedmatrix.com/trac/wiki/Plan/Python3) to support Python 3 themselves so
maybe if I wait long enough maybe this problem will go away. There is not much in the way of Asynchronous Networking libraries currently supported by Python 3.  Have been looking at the possibility of using [Asyncio Library] (https://docs.python.org/3/library/asyncio.html) but this needs a fair amount of work to change over.

## Command line options (Starting the Bot) ##

The minimal command line configuration to start the bot would look like the following: 

```
$ python manage.py run_bot -s irc.server.net -n Logos --engine-room='#mycontrolroom' 
```
Here is a summary of the options:

* -s or --server excepts parameters in the following format.
The parameter may simply be a server name like 'irc.rizon.net'
Alternatively it is a series of key:value pairs separated by / characters.  
The current keys are:  network, port, control, nick, and nickserv.  Examples would be "-s network:irc.rizon.net/port:6667/nick:myBot/nickserv:mypassword".  The network key name is optional and may be ommitted.  For instance "-s irc.rizon.net/port:6667/nick:myBot/nickserv:mypassword". The only required option is the network name.  All parameters on for this argument override the parameters specified by other command line options (eg: -port ).   
* -s &lt;IRC-Server-Name&gt; or --server, specify the IRC server host name to connect to.  *(Recently added the ability to specify port number, ie: -s irc.server.net:6668, thus deprecating the --port option.  Also you can specify -s multiple times to connect to multiple IRC servers.  However you cannot currently specify different nicks, ie: different -n options,  for different IRC servers.)*
* --port &lt;IRC Port&gt; if the bot is connecting to the IRC server on a port other than 6667.  *(deprecated)*
* -n &lt;IRC Nickname&gt; or --nickname, specify the IRC nickname that the bot should use.
* -p &lt;NickServ Password&gt; or --nick-password, the NickServ password if the bot nick is registered.
* --engine-room &lt;#EngineRoom&gt; , the IRC room that to initially connect to.
* --room-key &lt;Key&gt; , If the Engine Room has an IRC password to join it.
* --startup-script &lt;path/to/script&gt; , Used to execute a script of IRC commands (in RFC1459 format) when the bot starts up.  (You probably don't need this.)
* --monitor-idle-times , Used to allow the bot to monitor idle times of nicks in room by issuing successive /WHOIS commands.

(**Note:** _We no longer need a bot password option, to access bot services, passed on the command line and it is no longer used.  You should now create an admin user using the [manage.py shell commands](https://github.com/kiwiheretic/logos-v2/wiki/Administering-users-from-shell)_ )
  
To see all options type the following:
```
$ python manage.py run_bot --help
```

### Running the Web Application ###

For development its simply:

$ python manage.py runserver

I run the web application on my production webserver using uWSGI.  My setup is as follows:

```bash
#!/bin/bash
# Note --http should be used if pointing a browser directly
# to this socket.  Otherwise if upstream from nginx use --socket
source $HOME/venvs/logos-v2/bin/activate
uwsgi --chdir=/home/splat/logos-v2-chatopia \
    --module=logos.wsgi:application \
    --env DJANGO_SETTINGS_MODULE=logos.settings \
    --master --pidfile=/tmp/logos.chatopia.net.pid \
    --http-socket=127.0.0.1:9299 \
    --processes=2 \
    --static-map /static=/home/splat/logos-v2-chatopia/assets \
    --chmod-socket=666 \
    --harakiri=20 \
    --max-requests=5000 \
    --vacuum \
    --daemonize=/home/splat/logs/logos.chatopia.pw.log # background the process

```

Replace the parameters map with your path to the logos project on your system with /assets appended to it.

### Package Dependencies ###

Currently ...
  * Twisted 14.0
  * Django 1.7
  * Python 2.7 (Doesn't yet work on Python 3!!)
  * django-registration-redux 1.1
  * psutil 2.1.3
  * zope.interface 4.1.1

See the [requirements.txt](https://github.com/kiwiheretic/logos-v2/blob/master/requirements.txt) file in the source tree for most up to date information.


### How to run tests ###

```
$ python manage.py test
```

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

### Known Issues ###

* Fails to work properly on Undernet servers if bot nickname is greater than 12 characters.  The Undernet server silently truncates the name causing a whole lot of Twisted IRC events to not fire.

* The bot leaks lots of memory after running for awhile.  This happens if _DEBUG = True_ is set in logos/settings.py file.  Here is the [reason it happens](https://docs.djangoproject.com/en/dev/faq/models/#why-is-django-leaking-memory).  Change it to _False_ to fix.

### Deployment instructions ###

To be written .... (really, not that complicated though. The [README.md](https://github.com/kiwiheretic/logos-v2/blob/master/README.md) file is currently the best place to start.)

### Contribution guidelines ###

The best way to get started it to checkout a copy of the source code and run it yourself.  You will need access to an IRC server to test it out.

A "Quick Start" way of understanding this bot would be to understand Twisted IRC bots in general.  Here is a [good introduction](http://newcoder.io/~drafts/networks/part-3/) I found on the net.  Then have a look at the [official IRC Twisted documentation](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html)

Any questions regarding this bot, or its documentation, please [open an issue](https://github.com/kiwiheretic/logos-v2/issues) and I will do my best to answer it in a timely manner.

See also [writing plugins.](https://github.com/kiwiheretic/logos-v2/wiki/Writing-Plugins)

### Code review ###

To be written ...
### Who do I talk to? ###

* Repo owner or admin

kiwiheretic (at) myself (dot) com

## To Do (Roadmap?) ##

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

## Other Pages ##

* [Administering Users (shell)](https://github.com/kiwiheretic/logos-v2/wiki/Administering-users-from-shell)
* [Administering Users (IRC)](https://github.com/kiwiheretic/logos-v2/wiki/Adminstering-Users-(IRC))
* [Administering Plugins](https://github.com/kiwiheretic/logos-v2/wiki/Administering-Plugins)
* [Logos Code Walkthrough](https://github.com/kiwiheretic/logos-v2/wiki/Structure-of-Logos-Code-Base)
