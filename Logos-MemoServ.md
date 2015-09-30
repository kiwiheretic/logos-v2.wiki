## Logos MemoServ ##

Ok, this is a fairly "rough and ready" reference for logos-memoserv commands.

When you log into logos from IRC you will receive notifications of new memos.

To login, make sure your nick is the same as your username, and type:  
```!login <your-password>```  
or as an alternative  
```!login <userid> <your-password>```  
where &lt;userid&gt; is your website login.  The second option may be more useful if your nick is some weird combination of characters that was rejected via the website registration process.

The bot will respond with the number of new memos you have.

To check at other times for new memos  
```!memo check```

To list all your memos  
```!memo list```

To list only new unread memos  
```!memo list unread```

To read a memo then supply the memo # that you got from the 'list' command.  
```!memo read <memo #>```

To send a memo  
```!memo send <recipient> <message>```

To delete a memo  
```!memo delete <memo #>```

Note: The trigger in your room may be different to '!'.  If you type "what are your triggers" in a room the bot is in it will respond with its currently set triggers.
