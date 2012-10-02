- Demo sites are installed on `s082.okserver.org` and `s083.okserver.org`

- Each server has multiple sites running off one CKAN installation and one set of CKAN extensions

- CKAN and dependencies are all installed in a python virtualenv at `/usr/lib/ckan`

- This means that all sites on a given server must be upgraded at the same time

- Demo sites' CKAN configuration files are in `/etc/ckan/{SITE}/production.ini`,  
  and their Apache config files are in the usual place: `/etc/apache2/sites-available/{SITE}`  

## SOLR and PostGres

Each instance has its own postgres database and solr index, named after the instance name.  
Solr and postgres are both on s085.  
Each server has two active network devices: one with an internal IP address, and one
with an external IP address. Communication between the servers is always done over the internal network.

## Datastore

- All sites on s082 and s083 use databases on `s085.okserver.org`
  (but check a site's `production.ini` file for the database setting if in doubt)
- There are two databases, one for the normal CKAN metadata and one for the datastore
- There are two postgresql database users, a readwrite user who can access both databases
  and a readonly user who can only access the datastore

## Setting Up a New Demo Site

Since all demo sites are pretty much the same, it's best to use an existing demo site as a template for the new one.

You will need to:

Create a new config directory:

    cd /etc/ckan
    cp -r ./greebo ./${instance-name}

Edit `/etc/ckan/{demo-name}/production.ini`:
   
- Remove references to the old site
- Edit the site description

Copy the apache configuration:

    cd /etc/apache2/sites-available
    cp ./aerc ./${demo-name}

and edit it appropriately.

Create the new site's database. Login to the database server associated with the frontend box the new instance is being installed on:

    cd ~/ckanbuild/bin
    ./dbserver createdb ${instance-name}

This will generate a password for you, which you'll need to copy into the new .ini file on the frontend server.

Enable the new site. Back on the front-end server:

    sudo a2ensite ${demo-name}

## Running Paster Commands

There's a ckan command at `/usr/bin/ckan` (which is on `$PATH`) that lets you run paster commands without having to give all the options manually, e.g. you can just do `ckan -i ghana db upgrade`.  
_seanh: But this command seems to run off a copy of ckanbuild at `/home/okfn/build/ckanbuild` that uses its own copy of the ckan source code that's different from the code the sites are running off, so it might be best to avoid using it?_

To run a paster command on a site manually you have to:

1. Use the paster executable from the ckan virtualenv
2. Pass the `--plugin=ckan` option to paster
3. Pass the `-c /path/to/ini_file` option to the paster subcommand

For example:

    /usr/lib/ckan/bin/paster --plugin=ckan sysadmin -c /etc/ckan/ghana/production.ini add seanh

## ckanext-hosted

Some of the sites use a ckanext-hosted extension from a private git repo: <https://github.com/okfn/ckanext-hosted>. Look in `/etc/ckan/{SITE}/production.ini` to see whether a site is using this extension.

## Other CKAN Extensions

Some of the sites have their own extensions, e.g. ckanext-colombia, ckanext-ghana, etc. This extensions are kept in private repos in the okfn organization on github. Look in `/etc/ckan/{SITE}/production.ini` to see whether a site is using an extension.