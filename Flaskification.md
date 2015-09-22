This page is currently just a list of pain points on trying to run flask side-by-side with Pylons.

## Flask 'g'

Cannot override the flask g with the pylons g (which is app_global_context)

So for trying to load /ckan-admin/ we find that the base.html extends the CKAN page.html - where it uses g.main_css for loading resources.  Flask doesn't seem to let you override the g that is available to templates ..

```python
    from ckan.lib.app_globals import app_globals
    app.jinja_env.globals.update(g=app_globals)
```

The end result of this may be either:

    1. Managing two copies of page.html (euw)
    2. Duplicating app_globals to add them to the Flask g.

## Routes

When trying to use h.url, or h.url_for we look up the route in flask using flask's routing system, but it may fail if the route is defined in Pylons.  If you then try and make the call to the Pylons routing, it will complain about Pylons not being setup - this is because we're in Flask :( 

```python
 File "/vagrant/ckan/ckan/lib/helpers.py", line 139, in url
    my_url = _pylons_default_url(*args, **kw)
  File "/usr/lib/ckan/default/local/lib/python2.7/site-packages/paste/registry.py", line 155, in __call__
    return self._current_obj()(*args, **kw)
  File "/usr/lib/ckan/default/local/lib/python2.7/site-packages/paste/registry.py", line 197, in _current_obj
    'thread' % self.____name__)
TypeError: No object (name: url) has been registered for this thread
```

## Helpers 

The template helper functions use a lot of pylons and webhelpers functions, which means realistically to keep things running side-by-side there is a need to maintain a flask_helpers module which is a function-signature-level duplicate of helpers.  

The alternative is to fork the page.html for flask/pylons so that it will only call specific URLs - this won't help with looking up Pylons URLs.



