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

### When the Bot Joins or Leaves ###

There are two methods you can add to your plugin.
```
    def joined(self, chan):
        """ Do any room initialisation here """

    def left(self, chan):
        """ Do any room cleanup here """
```
These two events are triggered when the bot enters or leaves a room.  There is one caveat.  If these methods are in a plugin that is disabled when the bot starts up these events will not be triggered.  They will instead be triggered when the plugin is enabled and disabled (even though the bot remains in the room at this time).  I thought that, at this stage, not to create two new events _on_plugin_enable_ and _on_plugin_disable_ as this would complicate the life of the plugin writer and these existing join and part methods serve the same purpose (as least as far as I can tell).
