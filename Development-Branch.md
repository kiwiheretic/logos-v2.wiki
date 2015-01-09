Here are some of the plans for a new development branch (not yet implemented).  I will commit these to a separate development branch (not the main trunk) for now.  All stuff here is subject to change without warning.

#Plugin System Revamp#

## Why the changes to Plugin? ##

Also we need to change the current practice of using blocking calls in the IRC driver. The entire plugin system should run in its own thread.  This is to avoid problems that occur on other bot systems, like supybot, as [evidenced by this open issue on their bug tracking system](https://github.com/Supybot/Supybot/issues/2).
 
## What changes to plugin author will there be? ##

I need to make the IRC driver non blocking.  (This is not a critical feature right now.  Currently only the [Django ORM](https://docs.djangoproject.com/en/1.6/#the-model-layer) blocks.)  Therefore all ORM calls should be removed from the [IRC driver](https://github.com/kiwiheretic/logos-v2/blob/master/bot/IRC.py) and be passed into Twisted's thread handling mechanism.  ~~(Question to myself: Can this be done using the [Twisted "deferred" mechanism?](http://twistedmatrix.com/documents/13.0.0/core/howto/threading.html), perhaps using [DeferToThread](http://twistedmatrix.com/documents/13.0.0/api/twisted.internet.threads.html#deferToThread)~~ Cannot use this because the reactor is already running when we decide to add callbacks or errbacks).

