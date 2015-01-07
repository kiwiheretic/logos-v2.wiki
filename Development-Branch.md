Here are some of the plans for a new development branch (not yet implemented).  I will commit these to a separate development branch (not the main trunk) for now.  All stuff here is subject to change without warning.

#Plugin System Revamp#

## Why the changes to Plugin? ##

The current plugin structure has trouble if two separate plugins employ the same regex and so two or more plugins may try to act on the same command so therefore some disambiguation is needed.  I will try to avoid adding extra complexity to the user interface unnecessarily though.

Also we need to change the current practice of using blocking calls in the IRC driver. The entire plugin system should run in its own thread.  This is to avoid problems that occur on other bot systems, like supybot, as [evidenced by this open issue on their bug tracking system](https://github.com/Supybot/Supybot/issues/2).
 
## What will the changes look like to the user? ##

Lets take the "!help" command.  Its likely that different plugins will have their own help message.  In the future you may need to type "!bible help", "!bot help" or maybe even "!twitter help" for different plugin help messages.  Commands, that don't belong to multiple plugins, may continue to be invoked without the prefix of the plugin identifier.

## What invisible changes to plugin author will there be? ##

I need to make the IRC driver non blocking.  (This is not a critical feature right now.  Currently only the [Django ORM](https://docs.djangoproject.com/en/1.6/#the-model-layer) blocks.)  Therefore all ORM calls should be removed from the [IRC driver](https://github.com/kiwiheretic/logos-v2/blob/master/bot/IRC.py) and be passed into Twisted's thread handling mechanism.  ~~(Question to myself: Can this be done using the [Twisted "deferred" mechanism?](http://twistedmatrix.com/documents/13.0.0/core/howto/threading.html), perhaps using [DeferToThread](http://twistedmatrix.com/documents/13.0.0/api/twisted.internet.threads.html#deferToThread)~~ Cannot use this because the reactor is already running when we decide to add callbacks or errbacks)

## What visible changes that will affect plugin authors? ##

The plugin will need to define self.commands with the list of commands that it handles.
```python

def __init__(self):
    self.commands = ((r"help", self.help, "Prints this help" ),
                     (r"speak (?P<room>#\w+) (?P<spoken_text>.*)", self.speak, "Causes the bot to speak to room"))

```
The first parameter is the regex to match for this command, the second is the callable to invoke when the regex is matched, and the third is help text that is printed when someone types !help <plugin-name>.

The callable will take the regex as a parameter.  Here is an example:

```python
def speak(self, regex, chan, nick, **kwargs):
    room = regex.group('room')
    text = regex.group('spoken_text')
    self.say(room, text)
```