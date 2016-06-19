## Logos NoteServ

### Admin ###

When installing this app for a system with existing users the administrator needs to run the commands:

```bash
$ python manage.py notes initdb
```

This command is idempotent.

Also the following needs to run as a cron job:

```bash
$ python manage.py update_index
```

otherwise "search notes" will not work.

### Commands ###
NoteServ is a note service accessible from the web application
or by IRC commands to the bot.  Currently this is documenting just the IRC interface.  To see documentation for the web interface visit my [wordpress site](https://biblebot.wordpress.com/cloud-notes/).
As always I assume that your trigger is "!".  It may vary in your case.

NoteServ is a logged in service, so you need to be logged into the bot for it to work.  
Either ```!login <username> <password>``` or if your IRC nick is your username  
you can ```!login <password>```

To start logging notes from IRC:
```!notes on```

If you start a line with a # symbol then anything on that line will
be recorded to your note file.  
eg: ```# My TODO List```

To list your notes:  
``` !notes list ```

*Example Output*  
``` 
-Logos- 201 Logos Notes 13-Oct-2015  
-Logos- 196 Authority   
-Logos- 195 Logos Notes 10-Oct-2015  
-Logos- 194 Communion 10-Oct-2015
```  

Usually only a few are shown to avoid flooding your screen.  To continue the list add a hyphen.

```!notes list -```  
*Example Output*  
```
-Logos- 191 Logos Notes 03-Oct-2015  
-Logos- 189 Logos Notes 30-Sep-2015  
-Logos- 187 Logos Notes 20-Sep-2015  
-Logos- 186 Logos Notes 25-Aug-2015
```

You can change the title of a note with:

```
!notes title 187 My new note title
```

To read a particular note refer to it by its number:  
```!notes read 187 ```    
*Example Output*  

```
 Bible Note:   ESV Psalms 1:1 Blessed is the man who walks not in the counsel of the wicked, nor stands in the way of sinners, nor sits in the seat of scoffers;  
ESV Psalms 1:2 but his delight is in the law of the LORD, and on his law he meditates
```

To continue reading the note:  
```!notes read more```

*Example Output*  

``` 
day and night.  ESV Psalms 1:3 He is like a tree planted by streams of water that yields its fruit in its season, and its leaf does not wither. In all that he does, he prospers.   
[1] ESV Proverbs 20:18 Plans are established by counsel; by wise
```
