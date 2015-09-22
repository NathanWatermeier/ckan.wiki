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



