### Listing loaded translations

To see all translations currently loaded into database:
```
python manage.py bible --list-translations
```

### Adding new translations

The translations need to be in CancelBot format (I kind of called it that but this format is explained below) and placed into the bibles/ folder.  The folder name, containing all the translations files should be the translation abbreviation that will be used to select this particular version from IRC.  For example:

```
bibles/
   |
   +--- kjv/
   |     |
   |     +-- gen.txt
   |     +-- exo.txt
   |     ...
   |
   +--- dby/
         |
         +-- gen.txt
         +-- exo.txt
         ...
```

In this case _kjv_ and _dby_ are translation names and will be the names that can be used for verse lookups from IRC.  For instance !kjv John 3:16 or !dby John 3:16 (for the Darby translation).

The file names themselves must follow a certain scheme.  This is shown below:

```
     Genesis  -------->  gen.txt
      Exodus  -------->  exo.txt
   Leviticus  -------->  lev.txt
     Numbers  -------->  num.txt
 Deuteronomy  -------->  deu.txt
      Joshua  -------->  jos.txt
      Judges  -------->  jdg.txt
        Ruth  -------->  rut.txt
    1 Samuel  -------->  1sa.txt
    2 Samuel  -------->  2sa.txt
     1 Kings  -------->  1ki.txt
     2 Kings  -------->  2ki.txt
1 Chronicles  -------->  1ch.txt
2 Chronicles  -------->  2ch.txt
        Ezra  -------->  ezr.txt
    Nehemiah  -------->  neh.txt
      Esther  -------->  est.txt
         Job  -------->  job.txt
      Psalms  -------->  psa.txt
    Proverbs  -------->  pro.txt
Ecclesiastes  -------->  ecc.txt
Songs of Solomon  -------->  son.txt
      Isaiah  -------->  isa.txt
    Jeremiah  -------->  jer.txt
Lamentations  -------->  lam.txt
     Ezekiel  -------->  eze.txt
      Daniel  -------->  dan.txt
       Hosea  -------->  hos.txt
        Joel  -------->  joe.txt
        Amos  -------->  amo.txt
     Obadiah  -------->  oba.txt
       Jonah  -------->  jon.txt
       Micah  -------->  mic.txt
       Nahum  -------->  nah.txt
    Habakkuk  -------->  hab.txt
   Zephaniah  -------->  zep.txt
      Haggai  -------->  hag.txt
   Zechariah  -------->  zec.txt
     Malachi  -------->  mal.txt
     Matthew  -------->  mat.txt
        Mark  -------->  mar.txt
        Luke  -------->  luk.txt
        John  -------->  joh.txt
        Acts  -------->  act.txt
      Romans  -------->  rom.txt
1 Corinthians  -------->  1co.txt
2 Corinthians  -------->  2co.txt
   Galatians  -------->  gal.txt
   Ephesians  -------->  eph.txt
 Philippians  -------->  phi.txt
  Colossians  -------->  col.txt
1 Thessalonians  -------->  1th.txt
2 Thessalonians  -------->  2th.txt
   1 Timothy  -------->  1ti.txt
   2 Timothy  -------->  2ti.txt
       Titus  -------->  tit.txt
    Philemon  -------->  phl.txt
     Hebrews  -------->  heb.txt
       James  -------->  jam.txt
     1 Peter  -------->  1pe.txt
     2 Peter  -------->  2pe.txt
      1 John  -------->  1jo.txt
      2 John  -------->  2jo.txt
      3 John  -------->  3jo.txt
        Jude  -------->  jud.txt
  Revelation  -------->  rev.txt

```

Make sure these book names follow this scheme so that the importer will find them.  Rename files if necessary so that they match this.

The file contents themselves should look something like this:

```
1:1 In the beginning was the Word, and the Word was with God, and the Word was God.
1:2 The same was in the beginning with God.
1:3 All things were made by him; and without him was not any thing made that was made.
1:4 In him was life; and the life was the light of men.
```

The first number is the chapter, followed by a colon, and then the verse, a space and then the verse on one line.  One verse per line.  

Once you have all this set up then, from the command line, and within the top folder (the same folder containing manage.py) run the following command.

```
python manage.py bible --import
```

This command may take some time to finish.  Good time to take a break and make a cup of coffee. ;-)
That should be all there is to it.  The translation should appear in the list below by typing **!versions** from the IRC room.  (Remember to substitute ! for whatever your room trigger is set to.)
