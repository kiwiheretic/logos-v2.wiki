## Preamble ##



## Configuration ##

~~The new twitter plugin requires a bit of set up.  You need to supply some twitter information in the form of a json file (called secrets.json) which lives in the same folder as the twitter plugin (plugins\twitter).  There is a secrets-dist.json file that you can, and should, use as a template.  Here is a sample secrets.json file.  (This actually has invalid contents so don't use this.  I'll explain how to generate your own.)~~

You need four keys (passwords) from twitter to use this plugin.  These are the **consumer key**, **consumer_secret**, **access token** and **token secret**.  To get these values you need to go to https://apps.twitter.com/ and login with your twitter account and create your own.  Click on the **Create New App** button and fill in some details.  none of these details on this page matter for the twitter plugin but are required for your twitter account.  After submitting this page you need to click on the **Keys and Access Tokens** tab, scroll to the bottom and click on **Create my access token** button.  This should give you all the information you need to cut and paste into your secrets.json file.

Entering keys is now performed via the web interface. After logging on to the web app select **Administration** -> **plugins**.  Scroll down and find the Twitter Plugin and click the **site settings** link.  There enter your keys and save.  (Better instructions coming soon, or whenever I get around to it :-P ).

## Commands ##

You need the 'twitter_op', 'room_admin' or 'net_admin' permission to use most of these twitter plugin commands:

Remember to enable this plugin with:

**!activate plugin twitter**  
**!enable plugin &lt;room&gt; twitter**  

To set how often new tweets are polled use the following:  
**!set check time &lt;seconds&gt;**

Needs 'net_admin' permission.  (Might change this in future.)  Sets the timer on how often to check for new tweets.  Defaults to 60 seconds.  You probably want to set this to something more like 1 hour (3600 seconds) once you're satisfied its working properly.

**!set &lt;#room&gt; twitter display limit &lt;count&gt;**

Needs 'twitter_op', 'room_admin', or 'net_admin' permissions.  Sets the numbers of tweets to display in a room each time the twitter timer expires.

**!add follow #channel @twitter_handle_to_follow**  

Needs 'twitter_op', 'room_admin', or 'net_admin' permissions.  Adds a twitter handle to follow in the given IRC channel

**!remove follow #channel @twitter_handle_to_follow**  

Needs 'twitter_op', 'room_admin', or 'net_admin' permissions.  Removes a twitter handle from following in the given IRC channel

**!pull tweets** 

Used for testing your twitter feed primarily.  Will initiate a request for new tweets from Twitter without waiting for the timer.

