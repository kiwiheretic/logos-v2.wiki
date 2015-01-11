Welcome to the logos-v2 wiki!

## Preamble ##

This is where I add any development notes.  Such information such as how to use and extend this bot can be found here.  Note that any relevant documentation is hyper linked into this document and should be used to supplement content in this wiki.

The original purpose of this project was to build a viable alternative to the CancelBot biblebot plugin but without its reliance on XChat.  Since then it has become more modular and the bible bot is simply one of its plugins.  In fact now it is a useful starting point for any IRC bot project without the steep learning curve of Supybot or Limnoria.

Note that whilst this project also includes the beginnings of a web project that this is completely optional.  All configuration can be performed (at least currently) from either the command line or from commands issued to the bot from IRC.

## Design Philosophy ##

The design philosophy is basically "keep it simple and straightforward".  Does the world really need another monster bot like Supybot or Limnoria built on custom frameworks?  Whilst I acknowledge that there are sometimes valid reasons to "reinvent the wheel" this project tries not to do it gratuitously.

Other than that the design philosophy pretty much adopts Twisted philosophy for event driven programming and Django for ORM (Object Relational Mapping) and database management.  Their philosophies seem to be "tried and true" and so I decided I didn't need to make all my own mistakes trying to figure out how to achieve the work they have already accomplished.  In accordance with this there has been no attempt at adding threading (which would only way complicate things).  However if plugin authors want to use threading, and feel their plugin needs it to,  say, work around some blocking problem, then the Twisted threading features are available to them.

## Configuration ##

You will need to [add a valid email account, email host and  password](https://docs.djangoproject.com/en/1.7/topics/email/) before [registration](http://django-registration-redux.readthedocs.org/en/latest/) via email verification will work.  Use the logos/email_settings-dist.py file and copy it to logos/email_settings.py with your email host changes and email credentials. This will enable email registration to work on the website.  

Alternatively you can use the credentials you created when you first ran "python manage.py syncdb" which should work for your sign in.

Be sure to install all python import dependencies with the following:
```
$ pip install -r requirements.txt
```
I prefer to do this within a virtual environment.

## Starting the Bot ##

The minimal command line configuration to start the bot would look like the following: 
```
$ python manage.py run_biblebot -s irc.server.net -n Logos --engine-room='#mybotcontrol' -P password
```

To see all options type the following:
```
$ python manage.py run_biblebot --help
```

## Starting a development webserver ##

Generally I use something like the following:
```
$ python manage.py runserver
```
See the [Django documentation](https://docs.djangoproject.com/en/1.7/ref/django-admin/#runserver-port-or-address-port) for details.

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

## Improving Performance using sqlite3 ##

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

## Adding Extra Pages to Website ##

The web page side of it is very experimental and subject to change and rewriting.  Currently page links are added to the [Navigation template](https://github.com/kiwiheretic/logos-v2/blob/master/templates/base_nav.html#L26).  Just add your new link to the list and it will show up as a new tab on the website.  Add your url to [urls.py](https://github.com/kiwiheretic/logos-v2/blob/master/logos/urls.py).  Nothing special about this and this is fully explained in the [urls.py django documentation](https://docs.djangoproject.com/en/1.7/topics/http/urls/).  Simply create your own view function and render your own template.  Pretty straightforward really.

For example in templates/base_nav.html you would see something like:

```html
<ul id="main-nav">
<li><a href="/">Dashboard</a></li>    
<li><a href="/web-views/nicks-css">CSS Nicks Iframe</a></li>
<li><a href="/bots/colours">Logos Colours</a></li>    
<li id="nav-logout"><a href="/accounts/logout">Logout</a></li> 
</ul>
```

If you wanted to add a new link to /my/fancy/page then you would add something like the following:

```html
<li><a href="/my/fancy/page">My Fancy Page</a></li>    
```

and then in urls.py add something like:

```python
url(r'^my/fancy/page/', 'logos.views.my_fancy_view'),
```

and then you would need to write your python view function to handle the rendering of your template something like this:

```python
@login_required()
def my_fancy_view(request):
    context = {}  # Add whatever you want to the context
    return render(request, 'logos/my_fancy_template.html', context)
```

See the [Django documentation](https://docs.djangoproject.com/en/1.7/#the-view-layer) for more details on writing view functions..

## Deployment ##

For now see the [official Django documentation on how to deploy to Nginx and other webservers](https://docs.djangoproject.com/en/1.7/howto/deployment/).

### Dependencies ###

Currently ...
  * Twisted 14.0
  * Django 1.7
  * Python 2.7
  * django-registration-redux 1.1
  * psutil 2.1.3
  * zope.interface 4.1.1

See the [requirements.txt](https://github.com/kiwiheretic/logos-v2/blob/master/requirements.txt) file in the source tree for most up to date information.

### Database configuration ###

Very little.  Uses sqlite3.

### How to run tests ###

Ummm .... still trying to figure out what constitutes a good test given the unpredictability and potential laggyness of IRC servers in general.

### Deployment instructions ###

As above

### Contribution guidelines ###

The best way to get started it to checkout a copy of the source code and run it yourself.  You will need access to an IRC server to test it out.

A "Quick Start" way of understanding this bot would be to understand Twisted IRC bots in general.  Here is a [good introduction](http://newcoder.io/~drafts/networks/part-3/) I found on the net.  Then have a look at the [official IRC Twisted documentation](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html)

Any questions regarding this bot please [open an issue](https://github.com/kiwiheretic/logos-v2/issues) and I will do my best to answer it in a timely manner.

## How to write plugins for the IRC bot ##

Use the [sample plugin](https://github.com/kiwiheretic/logos-v2/blob/master/bot/plugins/sample_plugin.py) as a template.  It's loosely based on the [twisted documentation for IRC](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html).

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

### Writing tests ###

Currently looking into tests something along the lines of [this post](http://newcoder.io/~drafts/networks/part-5/) which talks about writing synchronous tests for Twisted.  Other than that I expect it will be something in line with [django testing guidelines](https://docs.djangoproject.com/en/1.6/topics/testing/) (at least as much as possible).

### Code review ###

To be written ...
### Who do I talk to? ###

* Repo owner or admin

kiwiheretic (at) myself (dot) com

## To Do (Roadmap?) ##

* Add command line option to allow bot to use SSL for IRC connections.  (Harder than what it looks and tends to break compatibility with Windows installs.)
* Make configurable mIRC colours for bible verses from web interface (in progress)
* Make configurable mIRC colours for bible verses from private window in IRC
* Make bot password settable from a protected INI file on the file system (as opposed to being a command line option).
* Rewrite the authentication system to use [Django authentication permission system](https://docs.djangoproject.com/en/1.7/topics/auth/customizing/#custom-permissions).
* Design a way of keeping plugin commands from clobbering one another or one plugin from hiding commands from another plugin with a command having the same regex.  (This will probably be done on  a separate branch due to the massiveness of the changes to the code base and plugins that will result.)  **[In Progress]**
* Look at what's involved in making the blocking database calls asynchronous within Twisted.  I need to check to see if the django ORM can be used in a thread safe manner and therefore relegated to a separate thread.  (Rather complicated and involved I suspect for the sake of purity.)
* Write a web page to perform bot functions (like join, part rooms)
* Write room management IRC bot plugin
* Rewrite the [internal web server](https://github.com/kiwiheretic/logos-v2/blob/master/bot/simple_webserver.py) to be more django-like and use the [django template system](https://docs.djangoproject.com/en/1.7/#the-template-layer).
* Make the plugin system more modular.  Preferably each should be in its own folder within the plugin folder.
* Add a web page configuration capability to each plugin.
* Design a web page for fast and easy web scraping addon creation using a web wizard.  Kind of a "design your own plugin" web wizard.
* Look at what's involved in making the bot compatible with supybot plugins (if feasible).
* Be the first IRC bot to land on the moon ;)