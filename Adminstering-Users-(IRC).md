Once you have the **bot_admin** permission ([assigned from the shell](https://github.com/kiwiheretic/logos-v2/wiki/Administering-users-from-shell)) you are able to perform most actions from IRC.  Note that the instructions on this page assume that the trigger has been set to ".".  

### Logging into Bot ###

Before you can issue the commands below you need to be logged into the bot with the **!login &lt;password&gt;** command.  This requires that you currently are using the nick corresponding to the username that has been added to the database for this password.  (See **.add user** command below).  **It is highly recommended that you log into the bot in a private message so that you don't risk compromising the security of your login.**   

### Adding Users ###

To add users you must have the **bot_admin** permission.  Once you have it you can perform the following. 
```
.add user <nick> <email> <password>
```
So to assign a nick like _fred_ with email address of _fred@me.com_ and a password of _spaghetti_ you would type the following:

```
.add user fred fred@me.com spaghetti
```
Thus fred would be entered into the database as **fred**.  He would have to asume the nick **fred** and type **.login spaghetti** before he was recognised by the bot.

### listing users ###

To see a list of users type
```
.list users
```

### What does &lt;network&gt; refer to? ###

**Read this to avoid some confusion:**
I add this section because there seems to be some confusion what is meant by &lt;network&gt;.  It always refers to the IRC server, not the network the hosting computer is part of.  Perhaps it would have been better to name it &lt;IRC-server-name&gt; in hindsight.  It needs to match the server name that was entered on the command line when starting the bot (the -s option).


### assigning permissions to users ###

To see all the available permissions type 
**.list permissions** or **.list perms** for short form.

Example:
```
<Kiwiheretic> .list perms
<Logos2> === Network Permissions ===
<Logos2> bot_admin, join_or_part_room, irc_cmd, set_pvt_version, change_pvt_trigger
<Logos2> === Room Permissions ===
<Logos2> room_admin, change_trigger, set_default_translation, set_verse_limits, set_greeting, can_speak, enable_plugins
```

These are all the permission IDs for the different access to the bot.  There are two that are special: **bot_admin** and **room_admin**.  The **bot_admin** has every permission automatically.  The **room_admin** has every room permission for his assigned rooms.  **Note:  You must have _bot_admin_ permission in order to assign permissions.  (I may later change this to include _room_admin_ permission for their selected rooms.)** 

To assign a permission, say _can_speak_, to user _fred_, in room #myroom, you would type:
```
.assign perm #myroom can_speak to fred
```

The _can_speak_ permission allows someone to speak trhough the bot using the **.say** command.

### Removing Permissions from Users ###

To remove a permission you would use the following:
```
.unassign perm <room> <perm_id> from <nick>  
```

For instance to remove _can_speak_ from fred type:
```
.unassign perm #myroom can_speak from fred
```

### Network permissions ###

To assign a network permission you need to be a **bot_admin**.  You just leave out the room parameter when you use the **.assign** command.  For example you would type:
```
.assign perm irc_cmd to fred 
```
The _irc_cmd_ allows fred to issue any IRC command as the bot.  For instance change the bot nick (which would change the bot's nick on all rooms on IRC).

To remove the same permission from fred we would use:

```
.unassign perm irc_cmd from fred
```

## Currently Implemented Permissions ##

Some permissions are network wide, others are only applicable to a given room.  The later are called room permissions.  This is a list of currently implemented permissions with their permission identifiers and descriptions.

* **bot_admin** - (Network) Do anything at all with the bot
* **room_admin** - (Room) Perform any room function in your authorised room(s) with the bot
* **activate_plugins** - (Network) Activate or deactivate plugins for use on a network.
* **enable_plugins** - (Room) Enable or disable a plugin for one of your authorised rooms.
* **join_or_part_room** - (Network) Allow to join or part the bot to rooms 
* **can_speak** - (Room) Can speak through the bot for a given room
* **set_greeting** - (Room) Can set greeting message for given room
* **change_trigger** - (Room) Can change trigger for a given room
* **change_pvt_trigger** - (Network) Can change private window trigger
* **irc_cmd** - (Network) Can cause bot to issue any IRC command as bot
* **set_pvt_version** - (Network) Can set default bible translation used in private window
* **set_default_translation** - (Room) Can set default bible translation used in a given room
* **set_verse_limits** - (Room) Can set bible search results and verse display limits that the bot can display in room in one go.  (Useful to reduce flooding.)