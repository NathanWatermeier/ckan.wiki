This page is currently just a list of pain points on trying to run flask side-by-side with Pylons.

## Flask 'g'

Cannot override the flask g with the pylons g (which is app_global_context)

So for trying to load /ckan-admin/ we find that the base.html extends the CKAN page.html - where it uses g.main_css for loading resources.  To get this to work in Flask we need to either:

   1. Use a name other than g for the Flask global and duplicate lots of templates so they use glbls.main_css instead of g.main_css, or 
   2. Add all the ckan globals to the Flask globals.


