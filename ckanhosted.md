## Deployment

Each server has multiple sites running off one CKAN installation (inc. extensions).  
CKAN and dependencies are all installed in a python virtualenv at `/usr/lib/ckan`.  
This means that all sites on a given server must be upgraded at the same time.  

## Demo Instances

_How much of this applies to all CKAN sites on our servers, not just to s082? - seanh_

Demo instances are installed on `s082.okserver.org`.

### Config Files

Demo instances' configurations are in `/etc/ckan/{demo-name}/production.ini`,  
and their corresponding apache configs are in the usual place: `/etc/apache2/sites-available/{demo-name}`.  

### SOLR and PostGres

Each instance has its own postgres database and solr index, named after the instance name.  
Solr and postgres are both on s085.  
Each server has two active network devices: one with an internal IP address, and one
with an external IP address. Communication between the servers is always done over the internal network.

### Setting Up a New Demo Site

Since all demo sites are pretty much the same, it's best to use an existing demo site as a template for the new one.

You will need to:

Create a new config directory:

    cd /etc/ckan
    cp -r ./greebo ./${instance-name}

Edit `/etc/ckan/{demo-name}/production.ini`:
   
- Remove references to the old site
- Edit the site description
- **TODO:** check what else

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

### Custom extensions

There are some custom extensions (ckanext-aerc, ckanext-ghana, ...) installed in the pyenv.  
Follow that if you need further customization of an instance.

### Running Paster Commands

To run a paster command on a site you have to:

1. Use the paster executable from the ckan virtualenv
2. Pass the `--plugin=ckan` option to paster
3. Pass the `-c /path/to/ini_file` option to the paster subcommand

For example:

    /usr/lib/ckan/bin/paster --plugin=ckan sysadmin -c /etc/ckan/ghana/production.ini add seanh
