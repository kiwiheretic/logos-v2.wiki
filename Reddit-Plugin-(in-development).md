### Setup ###

Add the following to the crontab.

```
0 * * * *           <path to bash_scripts>/manage.sh <path to virtualenv> reddit_maintenance
```

In order to retrieve comments from reddit the _reddit_background_ server needs to be running.  (This takes too long to perform in a foreground request/response process).  To run:

```bash
$ python manage.py reddit_background
```

or usually run with screen as : 
```bash
$ screen -d -m python manage.py reddit_background
```

(Be sure to have your virtualenv activated before running these commands.)

### Commands ###

To add a subreddit as a feed:
```
!add subreddit #room /r/worldnews
```
this adds the subreddit /r/worldnews and as new posts
become available they are displayed in the specified room.

To remove a subreddit as a feed:
```
!remove subreddit #room /r/worldnews
```

To list all subreddits for a room:
```
!list subreddits #room
```