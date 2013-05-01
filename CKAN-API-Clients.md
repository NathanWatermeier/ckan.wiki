A list of tools and libraries for the CKAN API:

- A [Python function for posting to CKAN's Action API](https://gist.github.com/seanh/4130567),
  call a function to post a Python dict to an Action API function,
  get the response back also as a Python dict.

- [ckanclient](https://github.com/okfn/ckanclient): CKAN Python Client.
  Currently (8th Feb 2012) supports CKAN's legacy Model and Search APIs,
  the legacy elasticsearch DataStore API, minimal support for the new
  Action API, and code for uploading files to CKAN using the
  FileStore API.

- [dpm](http://github.com/okfn/dpm/):
  data package manager command-line client and Python library.

- [ckanapi](https://github.com/open-data/ckanapi): simple Python wrapper around the CKAN action API.
  Raises exceptions on errors and works locally (from a plugin) or remote in a very similar way.
  Also supports use with paste.fixture.TestApp for simplified tests (e.g. [ckanext-canada tests](https://github.com/open-data/ckanext-canada/blob/master/ckanext/canada/tests/test_navl_schema.py))

- [Ruby Client](https://github.com/apohllo/ckan)

- [Ckan_client-PHP](https://github.com/jeffreybarke/Ckan_client-PHP)

- [Ckan_client-J](https://github.com/okfn/ckanclient-j) (Java client)

- [net-ckan](https://github.com/lukec/net-ckan) (PERL client)

- [ckanjs](https://github.com/okfn/ckanjs): sophisticated Javascript client built on Backbone.

- [Google Refine CKAN Extension](http://ckan.org/2011/07/05/google-refine-extension-for-ckan/): Google 
  Refine client which allows you to get and push data to and from a CKAN instance using Google Refine.
