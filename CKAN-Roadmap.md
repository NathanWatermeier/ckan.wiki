CKAN 2.1
--------

_We haven't yet discussed or decided what we want in 2.1 but here's a bunch of ideas that have been floating around, feel free to add to this:_

* Frontend functional tests
* API functional tests (we have some but they seem to leave a lot to be desired)
* Remaining documentation tasks
* Fix issues with dynamic config changing and plugin loading, make CKAN testable
* Write example plugins for each plugin interface, with tests  
  (this requires all dynamic config changing and plugin loading fixes)
* Sort out IGroupForm & IOrganizationForm in the same way we have done with IDatasetForm
* Sort out the user profile and user dashboard confusion
* Sort out the activity streams vs history confusion
* Sort out the filestore vs datastore confusion
* Deployment automation (ckanbuild, ansible)
* Organizations on the front page  
  This is a small one.
  Currently CKAN can only show groups on the front page, although showing orgs has been done for
  certain sites in extensions. Maybe we should add easily showing orgs on the front page to core.
* Static pages  
  This seems like a nice, easy feature to implement. A lot of sites seem to want custom static pages
  which can be done in an extension but is a bit of a pain. Make it doable via the ckan-admin pages.