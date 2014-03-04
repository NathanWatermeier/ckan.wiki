### Rational

In CKAN 2.3 we are adding a new way to view data that is stored within CKAN.  Previously this feature was called Resource previews.  This feature had the following limitations:
* It restricted each resource to a single preview type. This was defined by which plugin was deemed more important (but this was not clearly defined)
* There was only one preview per resource.
* There where no ways of storing a predefined configurations of these previews if wanted a particular configuration of a preview to be displayed.
* No uniform way to embed previews in other sites with particular configuration.

### Approach

The Resource Views feature gets over all these limitations and adds a new extension point IResourceViews in order to create the new View types.  Old Resource Previews using the IResourcePreview interface will still work and show up as the first View in the new interface, but this extension point is not encouraged for use anymore.  There was no way we could change the old extension point without breaking backwards compatibility.  However, migration should be fairly simple as they share many of the same methods.

The main difference between the new behaviour and the old behaviour is that 

### Extension Point Details

Examples of use can be found in core extension and they all use this extension point the same way an external plugin would too.  It will be easier to use these as a good place to start when creating your own.

https://github.com/ckan/ckan/blob/1251-resource-view/ckanext/imageview/plugin.py
https://github.com/ckan/ckan/blob/1251-resource-view/ckanext/pdfpreview/plugin.py
https://github.com/ckan/ckan/blob/1251-resource-view/ckanext/reclinepreview/plugin.py
https://github.com/ckan/ckan/blob/1251-resource-view/ckanext/textpreview/plugin.py
https://github.com/ckan/ckan/blob/1251-resource-view/ckanext/webpageview/plugin.py

Also a few external plugins have already been made using this extension point:

https://github.com/okfn/ckanext-vegaview
https://github.com/ckan/ckanext-basiccharts

### Authorization

Resource Views inherit authorization of the Resource they belong to.  The resource inherits in turn authorization from the dataset it belongs to.  There is no current way to make a resource view separate from a resource but there are plans to be able to feed custom config to a view in order to embed your own custom version of a view in another page (the api for this is not finalized).

### API

Action API endpoint have all necessary functions to view, create, delete and reorder Resource views.

resource_view_show
resource_view_list
resource_view_create
resource_view_update
resource_view_reorder
resource_view_delete



### Reordering/Default Resource Views

There is no way to mark a resource as the default one shown.  However each resource view has an order it appears against a Resource.  The default one shown is the first in the order, so you can just move the Resource view to being first to make it effectively the default.  The only exception to this is if the old Resource Preview extension is used and that preview is always the first View in order to preserve old behaviour. 

### Mpp