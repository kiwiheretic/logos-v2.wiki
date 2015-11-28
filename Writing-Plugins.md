## How to write plugins for the IRC bot ##

Use the [sample plugin](https://github.com/kiwiheretic/logos-v2/blob/master/plugins/sample/plugin.py) as a template.   Uncomment the following line in the source otherwise the plugin will not load:
```python
#plugin = ('sample', 'My Bot Plugin')
```

The plugin structure is loosely based on the [twisted documentation for IRC](http://twistedmatrix.com/documents/8.1.0/api/twisted.words.protocols.irc.IRCClient.html).  Most of the methods are identical.  The Twisted "reactor" object is passed to the plugin as an instance variable "self.reactor".  See the sample plugin for an example of its use.

All the plugins are now in their own folder under the top level _plugins/_ folder.  The plugin itself should be  named _plugin.py_ inside of its own plugin folder.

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

#### Last Resort Matches (Optional Reading) ####

This is kind of an *esoteric* feature which for the vast majority of cases you 
won't need to know or care about.  The basic idea is that if none of the normal commands
match the last resort commands are checked (and only then)!

If we add a last resort command to the above example it might look something
like this:

```python
class MyPlugin(Plugin):
    plugin = ("my_plugin", "Simple Demo Plugin")

    def __init__(self):
        self.commands = ((r"help", self.help, "Prints this help" ),
                        (r"(\w+) (.*)", self.special_command, "Execute a special command", "LastResortMatch")
                        (r"speak (?P<room>#\w+) (?P<spoken_text>.*)", self.speak, "Causes the bot to speak to room"))

```

This is therefore useful if you want to create a bot command not invoked by the usual prefix.  Note the
extra option "LastResortMatch" part of the same tuple.  This is to prevent the use of ambiguity checking on these commands
as they generally can potentially match several other commands as well.  (In the example above if the user typed:
"!speak #room Hi!" it would also, erroneously, match our special command, which is not what we want.)
Thus these only match as a last resort.

### When the plugin is activated or deactivated on the network ###

These methods are invoked if present in the plugin whenever the plugin is activated for the whole network.  (This means these methods are entirely optional.)  For example, this might be useful for the stopping and starting of timers used by the plugin.  Especially if one timer is used to service all room functions and not just a particular room.

```python
    def on_activate(self):
        """ When this plugin is activated for the network """
        # stuff happens here
        # ... somewhere in the code we would set success to True or False
        # and reason to None or a string explaining why plugin couldn't activate.
        
        return (success, reason)
        
    def on_deactivate(self):
        """ When this plugin is deactivated for the network """
```

The on_activate method should return a tuple (or list) of two values.  If successful it should return (True, None) or (False, reason).  The reason is a string explaining why the plugin failed to activate.

In practice I don't think you will use these event methods a whole lot.  Normally you only want to know when the bot is activated for a particular room.  See the next section for details.

### When the Bot Joins or Leaves ###

There are two methods you can add to your plugin.  They are called not only when the bot joins or leaves a room but also if the plugin is enabled or disabled for that room.  In other words enabling a plugin for the room is considered equivalent to joining the room for the first time (as far as the plugin is concerned).  I can't see any downside to this.  Even though the _userJoined_ and _userLeft_ events will not fire during the time a plugin is disabled the same information can be obtained used the Bot Information methods described in the next section.  

The following methods are invoked, if present in the plugin class, whenever the bot joins or leaves a room (if the plugin is enabled) or whenever the plugin is enabled or disable for that room.
```
    def joined(self, chan):
        """ Invoked when the plugin is enabled or when the bot joins the room
        (while the plugin is enabled).  Do any room initialisation here """

    def left(self, chan):
        """ Invoked when the plugin is disabled or when the bot leaves the room  
        (providing the plugin is enabled).
        Do any room cleanup here """
```
These two events are triggered when the bot enters or leaves a room.  There is one caveat.  If these methods are in a plugin that is disabled when the bot starts up these events will not be triggered.  They will instead be triggered when the plugin is enabled and disabled (even though the bot remains in the room at this time).  

### When a nick joins or leaves a room ###

When a nick enters or leaves a room the bot is monitoring the following events will be triggered:

```python
    def userJoined(self, user, channel):
        self.say(channel, "%s has just joined %s" % (user,channel))

    def userLeft(self, user, channel):
        self.say(channel, "%s has just left %s" % (user,channel))

    def userQuit(self, user, quitMessage):
        # The control room or engine room is often the room designated for notices
        # and or messages if no other room is specified
        self.say(self.control_room, "%s has just quit with message  %s" % (user,quitMessage))
        
```

If you simply want to keep track of what nicks are in a room then the *get_room_nicks(room)* method may be sufficient and is described below in this page.

### Tracking nick changes ###

If you specifically want to know when a nick changes then you can use the following event:

```python
    def userRenamed(self, old, new):
        self.notice(new, "You changed your nick from %s to %s" % (old, new))

```
### Accessing Room/Nick Information from Bot Database ###

These are all base class methods of the Plugin class available for your use in writing your own plugin.
This is a good place to check for nick and room information before you try to write extra plugin code yourself.  
Make sure your "wheel" isn't here first before inventing it yourself.

__Finding all rooms the bot is in__  
This is quite forward simply use the following base class method for the plugin.

```python
"""Get a list of all rooms the bot is in.  
Returns a python list of strings of room names.
eg. ['#thebot','#Testing','#TheClub']"""
rooms = self.get_rooms()
```

__Finding all rooms a nick is in__

This doesn't find all rooms a nick is in over the entire network.  Just the
rooms the bot itself is in that the nick is also in.

```python
"""This returns a list of strings, eg: [ "#myroom1", "#myroom2" ] """
rooms = self.get_rooms_for_nick(nick)
```

__Finding the IRC hostname for a given nick__  

Call the following base class method.  eg: self.get_host(nick)

```python
"""Get the hostname for the specified nick.  Returns
a string specifying the hostname"""
hostname = self.get_host(nick):
```

The only problem with this is that there can be a lag between seeing a 
nick and being able to extract its host information from the network.
Therefore the above method may return None in some circumstances.  If you
wish to be notified when this information is available use the *userHosts* event.

```python
    def userHosts(self, nicklist):
        """ Called when userhost info is available 
"""
        for nick, userhost in nicklist:
            host = userhost.split('@')[1]

```

Notice the *nicklist* is a list of (nick, host) pairs where nick and host
are strings.

__Finding all nicks in a room__  
There are a number of methods that are available in the plugin base class which might prove useful to the plugin author.  One of the problems that a plugin author might want to solve is keeping track of what nicks are in a room.  There is a base class function that already provides this.

```python
"""Get all nicks in a particular room"""
# This method returns a list of strings giving the nicks
# that are in the requested room.  eg. ['Fred','John', 'Harry'].
all_nicks = self.get_room_nicks(room):
```

This will only work if the bot is in the room that nicks are requested for.  (In other words it doesn't work by magic.  There is no way that the bot can get information that an ordinary IRC user cannot.)

__Finding OP status of nick__

To find out if a nick in a room has ops:

```python
"""Returns a string containing one of characters "~%@&". """
op_status = self.get_op_status(nick, room)
```

### Finding nick idle times (in development) ###
  
(The bot needs to be started with the --monitor-idle-times command line option before idle nick times will be monitored.)  You can simply call the plugin base class method _self.get_nick_idle_times(nick)_.  This returns two values, the idle time in seconds and a [python datetime object](https://docs.python.org/2/library/datetime.html) giving the time for when the idle time was last checked.

```python
""" Get idle time and last time checked for a given nick.
Returns (idle_time, time_last_checked).  idle_time is an
integer and time_last_checked is a standard datetime object
in the UTC timezone. """
nick_idle_times = self.get_nick_idle_times(nick)
```

A method, you can override in our base class, _self.onIdleCheckCompleted()_ is called whenever a nick scan of idle times has been performed.  If your plugin declares this method it is invoked when an idle scan has completed.

```python
    def onIdleCheckCompleted(self):
        """ This event is called whenever and idle check has been
        completed for all the nicks the bot knows about."""
```

You would hook into this event's method if you wanted to know, for example, if certain nicks have been idle for a long time and take some action on that information.  Just checking the idle times with _self.get_nick_idle_times(nick)_ may not be sufficient as the person may have spoken in the room since then.  If you need to know that the idle times are current and are fully up to date then this method is where you would write your code.

__Note:__ This information is acquired by performing an iterative ~~_/whois_~~ _/userhost_ on all nicks.  In a large room this can take several seconds and on a slow network in the order of minutes!!!  Therefore if _None_ is returned it may need to be checked for again in a short while.

### Adding Custom Permissions ###

To add custom permissions you need to add them to the [models.py](https://github.com/kiwiheretic/logos-v2/blob/master/logos/models.py) file under the models NetworkPermissions or RoomPermissions.

Example:
```python
class NetworkPermissions(models.Model):    
    network = models.TextField()
    class Meta:
        permissions = (
            ('bot_admin', 'Create user logins and assign permissions'),
            ('join_or_part_room', 'Join or part bot to rooms'),
            ('irc_cmd', 'Issue arbitrary command to bot'),
            ('set_pvt_version', 'Set bible version default in private chat window'),
            ('change_pvt_trigger', 'Set trigger used in private chat window'),
            
        )
                
class RoomPermissions(models.Model):
    network = models.TextField()
    room = models.TextField()
    class Meta:
        permissions = (
            ('room_admin', 'Assign permissions to existing users of own room'),
            ('change_trigger', 'Change trigger'),
            ('set_default_translation', 'Set default room translation'),
            ('set_verse_limits', 'Set room verse limits'),
            ('set_greeting', 'Set room greeting message'),
            ('can_speak', 'Speak through bot'),
            ('start_game', 'Can start scripture game'),
        )
```

That's pretty much all there is to declaring a permission.  You would just add it to the list on one of those model classes.  You will need to run **python manage.py syncdb**, from the shell, before your permission will be written to the database.

### Acting on permissions (deprecated) ###

This section is deprecated.  Use the permission decorators in the section below instead.

To act on a network permission you add the following to your plugin:

```python 
        if self.get_auth().is_authorised(nick, '#', 'my_custom_network_permission'):
            ## Do your authorised task here...
        else:
            self.msg(chan, "You are not authorised or not logged in")       
```

or to act on a room permission...

```python 
        if self.get_auth().is_authorised(nick, room, 'my_custom_room_permission'):
            ## Do your authorised task here...
        else:
            self.msg(chan, "You are not authorised or not logged in")       
```

One more thing, if is_authorised(...) is passed an invalid permission identifier then one of the asserts will fail inside this method and raise an AssertError.  Maybe at a future time I will raise a proper exception for it.

### Using Authorisation Decorators ###

If you want your command to be used only if the user has a certain permission then you can use either of these two decorators: @irc_room_permission_required('&lt;permission&gt;') or @irc_network_permission_required('&lt;permission&gt;').  Here are some examples given below:

```python
    from bot.logos_decorators import irc_room_permission_required, \
       irc_network_permission_required

    @irc_network_permission_required('warn_user')
    def warn(self, regex, chan, nick, **kwargs):
        bad_nick = regex.group('nick').lower()
        self.notice(bad_nick, "You're being a baddie, Stop it!!!")

    
    @irc_room_permission_required('kick_user')
    def kick_baddie(self, regex, chan, nick, **kwargs):
        kick_nick = regex.group('nick').lower()
        room = regex.group('room')
        reason = "You're a bad person" 
        self.kick(room, kick_nick, reason=reason)
```

In the above example 'kick_user' room permission is needed in order for the user to be allowed to invoke the following function and the user must specifically have this permission for the room to which it is applied.  The 'warn_user' is a network permission and is room independent.

The regex's need to define a (?P&lt;room&gt;...) named group if the permission is determined by another parameter on the user command line.  If this parameter is missing it will be presumed to be acting in the room that this command was issued in.  (In other words it won't work in a private message window for instance.)  In python it would look something like this:

```python
class RoomMgmtCommands(Plugin):
    plugin = ("mgmt", "Room Management")

    def __init__(self, *args):
        super(RoomMgmtCommands, self).__init__(*args)

        self.commands = ( \
            (r'warn\s+(?P<nick>\S*)', self.warn, "Warn a user"),
            (r'kick\s+(?P<room>#[a-zA-Z0-9-]+)\s+(?P<nick>\S*)', self.kick_baddie, "Kick user from room"),
        )
```

### Declaring Persistent Data for your Plugin ###

You can define your own database tables using the [Django models conventions](https://docs.djangoproject.com/en/1.7/#the-model-layer).  These should be declared in a models.py file in your plugin folder.  The only caveat is that they must declare an app label that is defined as "logos" (see example below).  **Don't forget to do this!! It might seem to work for some things and will mysteriously fail some time later with a hard to track down bug because you forgot to add the app_label.**  See this example below for a hypothetical room management plugin for handling IRC bans.

```python
from django.db import models

DB_ROUTER="settings"

class NickBans(models.Model):
    nick = models.TextField()
    ban_reason = models.TextField(null=True, blank=True)
    class Meta:
        app_label = 'logos'
```

The DB_ROUTER line is completely optional.  You can omit that from your models.py file if you wish and in many cases you may choose to do just that.  This mostly a matter of preference and personal taste.  I use it to specify a different database to the default one which in this case is called settings.  The complete parameters are in logos/settings.py and, at the time of writing of this document, consists of the following statements:

```python
DATABASES = {
    'default' : {
        'ENGINE': 'django.db.backends.sqlite3', # Add 'postgresql_psycopg2', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': os.path.join(DB_ROOT, 'default.sqlite3.db'),
        'USER': '',
        'PASSWORD': '',
        'HOST': '',                      # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',                      # Set to empty string for default.
    },        

    'bibles': {
        'ENGINE': 'django.db.backends.sqlite3', # Add 'postgresql_psycopg2', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': os.path.join(DB_ROOT, 'bibles.sqlite3.db'),  # Or path to database file if using sqlite3.
        'TEST_NAME': os.path.join(DB_ROOT, 'test-bibles.sqlite3.db'),
        # Don't overwrite the test database
        'CLOBBER_TEST_DB':False,
        'USER': '',
        'PASSWORD': '',
        'HOST': '',                      # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',                      # Set to empty string for default.
    },
     'settings': {
        'NAME': os.path.join(DB_ROOT, 'settings.sqlite3.db'), 
        'ENGINE': 'django.db.backends.sqlite3',
        'USER': '',
        'PASSWORD': '',
        'HOST': '',                      # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',          
    },
     'game-data': {
        'NAME': os.path.join(DB_ROOT, 'game-data.sqlite3.db'), 
        'ENGINE': 'django.db.backends.sqlite3',
        'USER': '',
        'PASSWORD': '',
        'HOST': '',                      # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',          
    }
}
```
In the example above I have four databases set up.  The one in the dictionary is referring to the 'settings' section of the dictionary which can be changed to select a different database engine, if desired.  See [the Django documentation](https://docs.djangoproject.com/en/1.7/ref/databases/) for more information.

The rest of the model syntax is purely in accord with the Django documentation on models.  Remember you have to invoke "python manage.py syncdb" from the command line before your database tables are created in accordance with standard Django conventions.

One simple, but complete, example of this is the _url_catcher_ plugin.  This simply captures all urls it sees and puts them into a database.  The url database table is defined in [models.py](https://github.com/kiwiheretic/logos-v2/blob/master/plugins/url_catcher/models.py) in the url_catcher plugin folder.

```python
from django.db import models

class CapturedUrls(models.Model):
    timestamp = models.DateTimeField(auto_now_add=True)
    nick = models.CharField(max_length=90)
    room = models.CharField(max_length=60)
    url = models.CharField(max_length=200)
    class Meta:
        app_label = 'logos'
```

The actual plugin itself can be [seen on GitHub repository](https://github.com/kiwiheretic/logos-v2/blob/master/plugins/url_catcher/plugin.py).  Its a fairly basic and simple plugin to learn from.

### Saving option data to database ###

Sometimes you only want to save option data for your plugin and usually its overkill to create separate database tables for this.  For storing information that is room independent then you can use **set_global_option** or **get_global_option**.  If you envisage having different settings for different rooms then you can use **get_room_option** and **set_room_option**.  Here is a synopsis of what these methods look like and examples of their use.

```python
def set_global_option(option, value):
    """ Set a global option for a given plugin"""

def get_global_option(option):
    """ Get a global option for a given plugin"""

def get_room_option(network, room, opt):
    """ Get a room specific option for a given plugin"""

def set_room_option(network, room, opt, value):
    """ Set a room specific option for a given plugin"""
```

To use these you import the function names from logos.roomlib.  Normally you would just pass self.network as the network name.  Here is an example usage for setting the room trigger:

```python
    from logos.roomlib import set_room_option, get_room_option

    @irc_room_permission_required('change_trigger')  
    def set_trigger(self, regex, chan, nick, **kwargs):
        # Command issued to bot to change the default activation
        # character.
        arg = regex.group(2)
        room = regex.group('room')
        set_room_option(self.network, room, \
            'trigger', arg)  

        self.msg(chan, "Trigger for room %s set to \"%s\"" % (ch,  arg))
```

For changing a network wide setting this is similar.  Here is an example in changing the private message window trigger:

```python
    from logos.roomlib import set_global_option, get_global_option

    @irc_network_permission_required('change_pvt_trigger') 
    def set_pvt_trigger(self, regex, chan, nick, **kwargs):
            # Command issued to bot to change the default activation
            # character.
            arg = regex.group(1)
            set_global_option('pvt-trigger', arg)
            self.msg(chan, "Private window trigger set to \"%s\"" % (arg,))
```
### Logos Signals (in development) ###

The plugin architecture is designed so that plugins can be independent of each other and plugin authors shouldn't have to concern themselves whether another dependent plugin is loaded or not.  However, sometimes plugins will want to be notified of something happening in another plugin.  In order to keep everything sane I decided to implement this using signals.  An event in one plugin causes a signal to be emitted to any other interested plugins.  They capture this signal by declaring an _onSignal_ method in the plugin that wishes to receive the notification.  Here are the currently implemented events:

* login  
Someone just logged into the logos bot.
* logout  
Someone just logged out of the bot or left IRC or left all rooms the bot was observing.
* verse_lookup  
Someone just used Logos to look up a bible verse.  The signal data includes the verses just looked up.
* verse_search  
Someone just used Logos to perform a concordance search.  The signal data includes results of the concordance search just performed.

To capture a signal in your plugin, say the _login_ signal, then you would include the following method in your plugin:

```python
    def onSignal_login(self, source, data):
         """ This method is called when someone is logged in """
```

Signal method names always begin with the identifier "onSignal_" and are followed by the name of the event.  In this case the "login" event is captured by the "onSignal_login" method inside your plugin.  The source is a variable which references the plugin class object that emitted the signal and the data is some information (usually a dictionary) of information pertaining to the login event.  For instance in this case _data_ is a dictionary of the following: {'nick':'the-irc-nick':'user':&lt;Django user object&gt;}.  It will, however, vary from event to event.

(..more to come..)

### Enabling your Plugin ###

Before your plugin will do anything you have to enable it.  The line ...

```python
    plugin = ("my_plugin", "Simple Demo Plugin")
```

defines your plugin.  The first word in the parenthesis (shown in this example as "my_plugin") is your &lt;plugin_id&gt; and must be enabled before your plugin will do anything useful.

```
!net enable plugin <plugin_id>
!enable plugin #<room> <plugin_id>
```

If the name of your plugin was "my_plugin" and the name of your test room was #my-test-room this would be:

```
!net enable plugin my_plugin
!enable plugin #my-test-room my_plugin
```

This will enable the plugin to work in the room you specify above.  Always check your plugin is enabled by issuing  *!list plugins*.

```
<Logos2> === Plugins ===
<Logos2>   === Network Level ===
<Logos2>     bible.......... True
<Logos2>     scripture_game. False
<Logos2>     system......... True
<Logos2>     my_plugin...... True
<Logos2>   === Room Level ===
<Logos2>     Room: #Logos2
<Logos2>       bible.......... True
<Logos2>       system......... True
<Logos2>       my_plugin...... True
<Logos2> *** End of List ***
```
You should see your plugin enabled at both the network and the room you are testing in.

### Common errors while developing plugins ###

**ERROR ImportError: No module named &#42;.plugin**

The above error would occur with whatever your plugin name is replacing the asterix in the error message above.   This is probably due to a missing &#95;&#95;init&#95;&#95;.py file in your plugin folder.  Simply create an empty file with this name and put it into your plugin folder.

It can also happen if you don't have all your package dependencies installed.  (That is imports within your plugin are failing.)

**sre_constants.error: unbalanced parenthesis**

This can be an obscure error because your plugin module is not necessarily mentioned in the backtrace.  Check that your regexes in self.commands have a ) for every ( in the regular expression string as this is usually the cause.