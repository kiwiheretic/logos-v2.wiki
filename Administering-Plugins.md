To enable or disable plugins you need to have at least **activate_plugins** permission for a given room.  **activate_plugins** allows for both enabling and disabling of plugins however a short plugin permission name was preferred.  If you have **room_admin** permission you have access to enable or disable plugins for your room.  If you have **bot_admin** permission you have access to enable/disable plugins for any room.  These are higher permissions so they include the **activate_plugins** permission.

### Listing Plugins ###

Plugins can be listed by typing .list plugins (assuming . is the room trigger)

```
<kiwiheretic> .list plugins 
<Logos2> === Loaded Plugins ===
<Logos2> Room: #christian
<Logos2>   bible.......... True
<Logos2>   system......... True
<Logos2>   scripture_game. False
<Logos2> Room: #godsfellowship
<Logos2>   bible.......... True
<Logos2>   system......... True
<Logos2>   scripture_game. False
<Logos2> Room: #logos-bot
<Logos2>   bible.......... False
<Logos2>   system......... True
<Logos2>   scripture_game. False
```

### Enabling/Disabling Plugins for Network ###

If you have **activate_plugins** or **bot_admin** you can activate/deactivate plugins for entire IRC network.

Use **activate plugin &lt;plugin_name&gt;** or **deactivate plugin &lt;plugin_name&gt;** to enable or disable  plugins respectively.

### Enabling Plugins for Individual Rooms ###

Even though a plugin is enabled for the network, they still need to be enabled for individual rooms.  This is so room owners have some control over which plugins are in use in their own rooms.

To enable a plugin use:
```
.enable plugin <#room> <plugin_id>
```
for instance ...
```
.enable plugin #myroom bible
```

To disable a plugin use...
```
.disable plugin <#room> <plugin_id>
```
for instance ...
```
.disable plugin #myroom bible
```