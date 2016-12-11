# Database #
## Description ##

The various databases is stored in the folder sqlite-databases/.

* default.sqlite3.db
  *  The default django database for storing user session data and other standard django tables.  Also contains the user and network permission records.
* bible.sqlite3.db
  *  Contains the actual imported bible translations and generated concordance tables.
* settings.sqlite3.db
  *  Contains the IRC room settings and mIRC colour settings for verse display.  (This one is kind of deprecated and the data will be moving into default.sqlite3.db.)
* game-data.sqlite3.db
  *  Contains the game scores and scriptures for the scripture game.  Used exclusively by the Scripture Challenge game plugin.

The data model for the bibles.sqlite3.db database is as follows:

![Data Model of Logos](https://raw.githubusercontent.com/kiwiheretic/logos-v2/master/docs/images/LogosDM.png)

(The arrow heads indicate the "one" part of the "one to many" relationship).

* BibleTranslations - contains the short abbreviations for choosing a bible translation from the command line.  (eg:  !kjv john 3:!6)
* BibleBooks - contains the abbreviations for book lookups.  (eg: !jdg 1:1 to lookup Judges chapter 1 verse 1)
* BibleVerses - contains actual text of the bible verse
* BibleConcordance - contains an index for (almost) every word in the verse text back to translation, book, chapter and verse.

You can see the individual fields of each model from the [models.py source](https://github.com/kiwiheretic/logos-v2/blob/master/logos/models.py).

## Improving Performance of sqlite3 ##

With sqlite3 connect to database _bibles.sqlite3.db_

```
$ sqlite3 bibles.sqlite3.db
SQLite version 3.6.20
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> analyze;
sqlite> quit;
$
```

This makes quite an improvement on search times whilst searching for verses with logos-v2.

## Fixing Malformed Database Error ##

Sometimes you see the error _django.db.utils.DatabaseError: database disk image is malformed_.  Sometimes it occurs after running an integrity check though the command line.
```
$ sqlite3 bibles.sqlite3.db
sqlite3> pragma integrity_check;
... errors ...
```

I have seen this happen a few times.  The fix is to export the data out of the database and reimport it using sqlite3 command line utility ...

```
$ sqlite3 bibles.sqlite3.db
.output sql.txt
.dump
.quit
$ sqlite3 new.sqlite3.db
.read sql.txt
.quit
$ rm bibles.sqlite3.db
$ mv new.sqlite3.db bibles.sqlite3.db
```

#### Backing up Sqlite3 database #####

Just copying the file often results in corruption and error above.

This [sqlite3 backup advice](http://stackoverflow.com/questions/25675314/how-to-backup-sqlite-database) seems to be the best so far.

### Database configuration ###

If using sqlite3 database I would say very little at this stage.  Basically all that is needed (and this is taken from the README file) is:

```bash
$ python manage.py migrate
$ python manage.py migrate --database=bibles
$ python manage.py migrate --database=settings
$ python manage.py migrate --database=game-data
$ python manage.py loaddata --database=game-data scriptures.json
$ python manage.py bible --import
```

**Note:** The import command can take quite a long time to run.
