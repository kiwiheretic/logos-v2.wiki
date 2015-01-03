Here are some of the plans for a new development branch (not yet implemented).  I will commit these to a separate development branch (not the main trunk) for now.  All stuff here is subject to change without warning.


#Plugin System Revamp#

## Why the changes to Plugin? ##

The current plugin structure has trouble if two separate plugins employ the same regex and so two or more plugins may try to act on the same command so therefore some disambiguation is needed.  I will try to avoid adding extra complexity to the user interface unnecessarily though.
The plugin command structure should be moved into a table format.  Something like:

## What will the changes look like to the user? ##

Lets take the "!help" command.  Its likely that different plugins will have their own help message.  In the future you may need to type "!bible help", "!bot help" or maybe even "!twitter help" for different plugin help messages.  Commands, that don't belong to multiple plugins, may continue to be invoked without the prefix of the plugin identifier.

## What changes to the way plugins are written? ##

The plugin will need to define self.commands with the list of commands that it handles.
```python

def __init__(self):
    self.commands = ((r"help", self.help, "Prints this help" ),
                     (r"say (?P<room>#\w+) (?P<spoken_text>.*)", self.say, "Causes the bot to speak to room"))

```
The first parameter is the regex to match for this command, the second is the callable to invoke when the regex is matched, and the third is help text that is printed when someone types !help <plugin-name>.

The callable will take the regex as a parameter.  Here is an example:

```python
def say(self, regex):
    room = regex.group('room')
    text = regex.group('spoken_text')
    super().say(room, text)
```

