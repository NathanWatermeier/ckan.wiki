CKAN 2.1
--------

_We haven't yet discussed or decided what we want in 2.1 but here's a bunch of ideas that have been floating around, feel free to add to this:_

* Frontend functional tests  
  Currently we don't have any which is quite bad. We need to first define a good way of doing these in CKAN
  and then write them. There are a couple of gists about this: <https://gist.github.com/tobes/5055723>, 
  <https://gist.github.com/tobes/5081840>
* API functional tests  
  We have some but they seem to leave a lot to be desired, there are API functions that 500, break things,
  return wrong errors, etc and yet all the tests are passing. These tests probably need rewriting along the
  same lines as the frontend ones
  * Related: the API's behaviour is inconsistent and broken wrt partial updates. We need to decide and document
    how partial updates are supposed to work and then fix the behaviour (and add tests)
* Remaining documentation tasks  
  See the [docs label on github issues](https://github.com/okfn/ckan/issues?labels=docs&page=1&state=open)
* Fix issues with dynamic config changing and plugin loading, make CKAN plugins and configurations easily
  testable on Travis
* Write example plugins for each plugin interface, with tests  
  (this requires the dynamic config changing and plugin loading fixes)
* Sort out IGroupForm & IOrganizationForm in the same way we have done with IDatasetForm
* Sort out the user profile and user dashboard confusion  
  The fact that we have separate user profile and dashboard pages is confusing. Also it's not reflected in the
  single user edit page that edits both the stuff on the user profile and the stuff on the user dash, and
  creates a "Sean updated their profile" activity even if I only updated some private dash thing (eg. my
  password). There have been various email threads about this. Some people want to merge them
  into one page. Others want to keep them separate. But we at least need a review of what goes on what page and
  how the editing works.
* Sort out the activity streams vs history confusion  
  See [this email thread](http://lists.okfn.org/pipermail/ckan-dev/2013-March/004183.html)
* Sort out the filestore vs datastore confusion  
  See [this wiki page](https://github.com/okfn/ckan/wiki/Spec:-DataStore-and-FileStore-Consolidation)
* Deployment automation ([ckanbuild](https://github.com/okfn/ckanbuild), [ansible](http://ansible.cc/))
* Organizations on the front page  
  This would be a small new feature.
  Currently CKAN can only show groups on the front page, although showing orgs has been done for
  certain sites in extensions (e.g. [ckanext-sa](https://github.com/okfn/ckanext-sa)). Maybe we should add easily
  showing orgs on the front page to core.
* Static pages  
  This seems like a nice, easy feature to implement. A lot of sites seem to want custom static pages
  which can be done in an extension (eg. [ckanext-sa](https://github.com/okfn/ckanext-sa)),
  but is a bit of a pain. Make it doable via the web interface, ckan-admin pages.
* Various i18n improvements: Use Transifex properly, improve check_po_files.py, i18n best practices docs for developers and translators (see Stefan's email to ckan-dev) (there's a couple of github issues about this)