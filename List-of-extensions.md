**This page is deprecated in favour of the new Extension Registry - http://extensions.ckan.org/**

----

**This is a list of "external" CKAN Extensions - that is extensions which are *not* [built-in extensions (which are shipped with CKAN itself)](http://docs.ckan.org/en/master/extensions.html).**

There is also [a spreadsheet](https://docs.google.com/spreadsheets/d/1izCpljO6Et7zLUKcUlB4BzsMZTurENp56Iqi9kXOtgs/edit?usp=sharing) which may or may not be more up-to-date. 

## Extensions supported by Core CKAN Developer Team

These extensions are currently supported by the core CKAN developer team.

[ckanext-repo](https://github.com/okfn/ckanext-repo)
Shows the current branch and commit of an source install CKAN instance.  For developers only.

[ckanext-disqus](https://github.com/okfn/ckanext-disqus)
Allows users to comment on dataset pages with Disqus.

[ckanext-googleanalytics](https://github.com/okfn/ckanext-googleanalytics)
Integrates Google Analytics data into CKAN. Gives download stats on dataset pages, list * of most popular datasets, etc.

[ckanext-qa](https://github.com/okfn/ckanext-qa)
Provides link checker, 5 stars of openness and other Quality Assurance features.

[ckanext-harvest](https://github.com/okfn/ckanext-harvest)
Allows to import metadata from other CKAN instances and provides a framework for building other harvesters.

[ckanext-spatial](https://github.com/okfn/ckanext-spatial)
Adds geospatial capabilities to CKAN datasets, including a spatial search API.

[ckanext-htsql](https://github.com/okfn/ckanext-htsql)
Adds [HTSQL](http://htsql.org/) support to the datastore API.

[ckanext-pages](https://github.com/ckan/ckanext-pages)
Adds a basic CMS to CKAN.

[ckanext-dashboard](https://github.com/ckan/ckanext-dashboard)
Organizes views in to a single dashboard.

[ckanext-viewhelpers](https://github.com/ckan/ckanext-viewhelpers)
Adds a few helper methods that are useful for CKAN's views (requires the new [Resource View](https://github.com/ckan/ckan/tree/1251-resource-view)).

[ckanext-basiccharts](https://github.com/ckan/ckanext-basiccharts)
Increases the charting options available within CKAN (requires the new [Resource View](https://github.com/ckan/ckan/tree/1251-resource-view)).




## Unsupported Extensions

These extensions may work fine but are not currently supported by the CKAN core developer team.

[ckanext-dcat](https://github.com/okfn/ckanext-dcat)
(Work in progress!) Extension that allows CKAN to expose and consume metadata from other catalogs using documents serialized using DCAT.

[ckanext-rdf](https://github.com/okfn/ckanext-rdf)
Consolidated handling of RDF export and import for CKAN.

[ckanext-wordpresser](https://github.com/okfn/ckanext-wordpresser)
A plugin / WSGI middleware for combining CKAN with a Wordpress site.

[socrata-harvester](https://github.com/socrata/socrata-harvester)
A harvester to allow CKAN directories to keep in sync with a Socrata store.

[ckanext-sparql](https://github.com/georgepm/ckanext-sparql)
Puts a Sparql Interface Form in a CKAN instance.

[ckanext-realtime](https://github.com/alexandrainst/ckanext-realtime)
Makes your CKAN site into a Realtime Data Portal. By using CkanRT.js library, client applications can subscribe to realtime events from Observable Datastores.

[ckanext-oauth2](https://github.com/conwetlab/ckanext-oauth2)

[ckanext-privatedatasets](https://github.com/conwetlab/ckanext-privatedatasets)
Allows you to give access to specific user accounts for private datasets.

### data.gov.uk

[ckanext-datapreview](https://github.com/datagovuk/ckanext-datapreview)
A tabular data previewer that runs as part of CKAN and uses local archived data where it is available.

[ckanext-ga-report](https://github.com/datagovuk/ckanext-ga-report)
A graphical view of the collected google-analytics data as shown at [data.gov.uk site usage](http://data.gov.uk/data/site-usage)

[ckanext-issue](https://github.com/datagovuk/ckanext-issues)
A modification of the original OKFN ckanext-issues that allows reporting of data issues against resources and datasets.

[ckanext-os](https://github.com/datagovuk/ckanext-os)
Spatial widgets developed in mainly by Ordnance Survey (CKAN extension) to search by drawing a box on a map and a Spatial Ingester to automatically transfer spatial files to Geoserver to provide GIS APIs

[ckanext-hierarchy](https://github.com/datagovuk/ckanext-hierarchy)
Organization hierarchy for CKAN

### data.gc.ca

[ckanext-wet-boew](https://github.com/open-data/ckanext-wet-boew)
CKAN v2.0 templates updated to use the [Web Experience Toolkit](https://github.com/wet-boew/wet-boew) for improved accessibility and mobile-friendliness.

[ckanext-datatable](https://github.com/open-data/ckanext-datatable)
An implementation of CKAN's IResourcePreview interface that uses the WET datatables for data.gc.ca

[ckanext-recombinant](https://github.com/open-data/ckanext-recombinant)
Create per-organization datastore tables and provide combined output

[ckanext-scheming](https://github.com/open-data/ckanext-scheming)
Easy, shareable custom schemas for datasets and groups (in development)


### [KATA project](http://www.csc.fi/english/csc/news/news/KATA_pilot/)

[ckanext-oaipmh](https://github.com/kata-csc/ckanext-oaipmh)
Harvests datasets from an OAI-PMH data source, and presents an OAI-PMH interface to CKAN datasets and resources.

[ckanext-ddi](https://github.com/kata-csc/ckanext-ddi)
Extension to the CKAN harvester to parse and ingest DDI2/3 metadata.

[ckanext-shibboleth](https://github.com/kata-csc/ckanext-shibboleth)
Shibboleth identification plugin.

[ckanext-urn](https://github.com/kata-csc/ckanext-urn)
Automatically generates an ID from an URN source for a Resource data type.


### opendata.admin.ch

[ckanext-noregistration](https://github.com/ogdch/ckanext-noregistration)
Plugin to disable user registration on a CKAN instance


## Customisation Extensions

These extensions modify CKAN to meet the requirements of specific installations by changing the layout or metadata schema.
There may be some features in these that are applicable to your installation or they can just serve as inspiration for what is possible.

[ckanext-dgu](https://github.com/datagovuk/ckanext-dgu)
The core data.gov.uk extension for theme and modifications of package schema etc. Includes Drupal authentication and integration.

[ckanext-canada](https://github.com/open-data/ckanext-canada)
Government of Canada CKAN Extension - Extension à CKAN du Gouvernement du Canada including Forms and Validation for GoC Metadata Schema and tools for Batch import of data

[ckanext-ogdch](https://github.com/ogdch/ckanext-ogdch)
CKAN templates and translations for opendata.admin.ch

[ckanext-ecportal](https://github.com/okfn/ckanext-ecportal)
CKAN extension for the European Union Open Data Portal including word cloud

[ckanext-datahub](https://github.com/okfn/ckanext-datahub)
This plugin provides customisation of CKAN for The DataHub.