Welcome to the logos-v2 wiki!

Cool I have a wiki :)

I think I will add any development notes here about how to use and extend this bot.

This wiki is a work in progress but I guess that's the definition of a wiki anyway.

## Configuration ##

First of all I made a dumb mistake with putting my own email credentials in logos/settings.py.  
I have since changed my email password.  You will need to add a valid email account, email host and 
password before registration via email verification will work.  Other than that the account you created when you first ran "python manage.py syncdb" should work for your initial sign in.

## Adding Extra Pages to Website ##

The web page side of it is very experimental and subject to change and rewriting.  Currently page links are added to the [Navigation template](https://github.com/kiwiheretic/logos-v2/blob/master/templates/base_nav.html#L26).  Just add your new link to the list and it will show up as a new tab on the website.  Add your url to [urls.py](https://github.com/kiwiheretic/logos-v2/blob/master/logos/urls.py).  Nothing special about this and this is fully explained in the [urls.py django documentation](https://docs.djangoproject.com/en/1.7/topics/http/urls/).  Simply create your own view function and render your own template.  Pretty straightforward really.

## Deployment ##

For now see the [official Django documentation on how to deploy to Nginx and other webservers](https://docs.djangoproject.com/en/1.7/howto/deployment/).