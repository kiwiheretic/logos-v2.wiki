This page is a work in progress.

## Basic structure of a Logos Test

This is very similar to Django testing.

```
# Import the plugin you wish to test
from .bot_plugin import YourPlugin

# Subclass your test class from LogosTestCase
from bot.testing.utils import LogosTestCase

class YourTestClass(LogosTestCase):
    # set plugin_class to the actual class
    # of the plugin you wish to test
    plugin_class = YourPlugin
    def setUp(self):
        # do your test setup here
        pass

    def tearDown(self):
        # clean up any unneeded test data
        pass
```

## Testing individual plugin methods

`
self.method(method_name, *args, **kwargs)
`