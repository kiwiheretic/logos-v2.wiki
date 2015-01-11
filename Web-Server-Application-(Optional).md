## Configuration ##

You will need to [add a valid email account, email host and  password](https://docs.djangoproject.com/en/1.7/topics/email/) before [registration](http://django-registration-redux.readthedocs.org/en/latest/) via email verification will work.  Use the logos/email_settings-dist.py file and copy it to logos/email_settings.py with your email host changes and email credentials. This will enable email registration to work on the website.  

Alternatively you can use the credentials you created when you first ran "python manage.py syncdb" which should work for your sign in.


## Starting a development webserver ##

Generally I use something like the following:
```
$ python manage.py runserver
```
See the [Django documentation](https://docs.djangoproject.com/en/1.7/ref/django-admin/#runserver-port-or-address-port) for details.

## Adding Extra Pages to Website ##

The web page side of it is very experimental and subject to change and rewriting.  Currently page links are added to the [Navigation template](https://github.com/kiwiheretic/logos-v2/blob/master/templates/base_nav.html#L26).  Just add your new link to the list and it will show up as a new tab on the website.  Add your url to [urls.py](https://github.com/kiwiheretic/logos-v2/blob/master/logos/urls.py).  Nothing special about this and this is fully explained in the [urls.py django documentation](https://docs.djangoproject.com/en/1.7/topics/http/urls/).  Simply create your own view function and render your own template.  Pretty straightforward really.

For example in templates/base_nav.html you would see something like:

```html
<ul id="main-nav">
<li><a href="/">Dashboard</a></li>    
<li><a href="/web-views/nicks-css">CSS Nicks Iframe</a></li>
<li><a href="/bots/colours">Logos Colours</a></li>    
<li id="nav-logout"><a href="/accounts/logout">Logout</a></li> 
</ul>
```

If you wanted to add a new link to /my/fancy/page then you would add something like the following:

```html
<li><a href="/my/fancy/page">My Fancy Page</a></li>    
```

and then in urls.py add something like:

```python
url(r'^my/fancy/page/', 'logos.views.my_fancy_view'),
```

and then you would need to write your python view function to handle the rendering of your template something like this:

```python
@login_required()
def my_fancy_view(request):
    context = {}  # Add whatever you want to the context
    return render(request, 'logos/my_fancy_template.html', context)
```

See the [Django documentation](https://docs.djangoproject.com/en/1.7/#the-view-layer) for more details on writing view functions..

## Deployment ##

For now see the [official Django documentation on how to deploy to Nginx and other webservers](https://docs.djangoproject.com/en/1.7/howto/deployment/).