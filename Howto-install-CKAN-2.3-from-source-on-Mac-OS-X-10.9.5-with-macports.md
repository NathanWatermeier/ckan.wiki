**NOTE** This page is WIP and not yet completely updated.

Tested with CKAN 2.3

This is based on the Ubuntu 10.04 source install instructions from [docs.ckan.org](http://docs.ckan.org).

1. Install [Macports](https://www.macports.org/install.php). Macports is a free third-party package manager for OS X that installs software packages into `/opt/local`. We'll use Macports to install some of CKAN's dependencies.

2. Install CKAN dependencies:

    **postgresql** `sudo port install postgresql94 postgresql94-server`
    **solr** `sudo port install solr4`
    **npm and node** `sudo port install npm node`

3. Install CKAN into a Python virtual environment.
   
   [Recommend the official documents](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)

    a. Create a Python [virtual environment] to install CKAN into, and activate it:

    **python [virtualenv](http://www.virtualenv.org) and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org)** `sudo pip install virtualenv virtualenvwrapper`

    ```shell
    sudo easy_install pip
    sudo pip install virtualenv virtualenvwrapper
    mkvirtualenv --no-site-packages ckan
    workon ckan
    pip install ckan==2.3
    ```

    b. Install the CKAN source code into your virtualenv. To install the latest stable release of CKAN(2.3), run:

    >`pip install ckan==2.3`

    or latest:

    >`pip install ckan'`

    **c. Starting PostgreSQL on Mac OS X:** -- important

    >`sudo su postgres`<br>
    >`pg_ctl start`<br>
    >[or] `pg_ctl -D /Library/Postgresql/9.3/data start|stop|restart|status`<br>

    Check the server is running:
    
    >`lsof -i:5432`

    **TODO** How to make PostgreSQL automatically?

5. Setup a PostgreSQL database: [See the Official Document(step 3)](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html) 

    List existing databases:
    >`sudo -u postgres psql -l`

    a. Create a database user.
    >`sudo -u postgres createuser -S -D -R -P ckan_default`

    b. Create a new PostgreSQL database.
    >`sudo -u postgres createdb -O ckan_default ckan_default -E utf-8`

    It's OK.

6. Create a CKAN config file

    Create a directory to contain the site's config files:
    >`sudo mkdir -p /etc/ckan/default`<br>
    >`sudo chown -R 'whoami' /etc/ckan/`<br>

    Change to the `ckan` directory and create a CKAN config file:
    >`(default): cd /usr/lib/ckan/default/src/ckan`<br>
    >`(default): paster make-config ckan /etc/ckan/default/development.ini`<br>

    Edit the `development.ini`
    >`vi /etc/ckan/default/development.ini`<br>
    >`sqlalchemy.url = postgresql://ckan_default:<pass>@localhost/ckan_default`<br>

7. Create database tables

   >`(default): cd /usr/lib/ckan/default/src/ckan`<br>
   >`(default): paster db init -c /etc/ckan/default/development.ini`<br>

    You should see **`Initialising DB: SUCCESS`**

8. Link to `who.ini`

    >`ln -s /usr/lib/ckan/default/src/ckan/who.ini /etc/ckan/default/who.ini`

9. Install, configure and start Solr:

    >`# brew tap homebrew/versions`<br>
    >`brew install solr14`<br>
    >`# brew untap homebrew/versions`<br>

    Info: You can download [Solr](http://lucene.apache.org/solr/) other versions and configure it .
   
    Now you need to set solr's `schema.xml` file:

    >`cd /usr/local/Cellar/solr14/1.4.1/libexec/example`<br>
    >`sudo mv solr/conf/schema.xml solr/conf/schema.xml.backup`<br>
    >`sudo ln -s /usr/lib/ckan/default/src/ckan/ckan/config/solr/schema.xml solr/conf/schema.xml`<br>

9. Install Tomcat(Using it replace Jetty)

    _If you are familiar with `solr-jetty` configuration, recommend use the Jetty._

    a. Download [Apache Tomcat(apache-tomcat-7.0.56.tar.gz)](http://tomcat.apache.org/download-70.cgi)

    >`tar -zxvf apache-tomcat-7.0.56.tar.gz`<br>
    >`mv apache-tomcat-7.0.56/ /usr/local/apache-tomcat(your path)`<br>

    b. Configure Apache Tomcat:
    
    1) Copy `solr.war` to tomcat `webapp/` directory: 

    >`sudo cp /usr/local/Cellar/solr14/1.4.1/libexec/example/webapp/solr.war /usr/local/apache-tomcat/webapp/solr.war`

    2) Starting apache-tomcat, unzip the `solr.war`:

    >`/usr/local/apache-tomcat/bin/startup.sh` 

    3) Closing apache-tomcat: 
    
    >`/usr/local/apache-tomcat/bin/shutdown.sh` 

    4) Configure: 

    >`cd /usr/local/apache-tomcat/webapp/solr/WEB-INF`<br>
    >`vi web.xml`<br>

    5) Add the following code:

    >`<env-entry>`<br>
    >    `<env-entry-name>solr/home</env-entry-name>`<br>
    >    `<env-entry-value>/usr/local/Cellar/solr14/1.4.1/libexec/example/solr</env-entry-value>`<br>
    >    `<env-entry-type>java.lang.String</env-entry-type>`<br>
    >`</env-entry>`<br>

    **Warning**: the `env-entry-value` is solr related configuration and index. (e.g. `schema.xml`)

    6) Set the apache-tomcat port(default: 8080): -- (optional)

    >`cd /usr/local/apache-tomcat/conf`<br>
    >`vi server.xml`<br>

    >`<Connector port="8983" protocol="HTTP/1.1"  -- set:8983`<br>
    >    `connectionTimeout="20000" `<br>
    >    `redirectPort="8443" />`<br>

    7) Running Apache Tomcat:

    >`/usr/local/apache-tomcat/bin/startup.sh`

    Open [http://127.0.0.1:8983/solr](http://127.0.0.1:8983/solr) in a web browser, it does work.

    **TODO** How to make Tomcat start automatically?

10. You're done!

    >`(default):cd /usr/lib/ckan/default/src/ckan`<br>
    >`(default):paster serve /etc/ckan/default/development.ini`<br>

    Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in a web browser, and you should see the CKAN front page.

Reference: 
* [How to Install CKAN 1.7 on OS X 10.7 Lion](https://github.com/ckan/ckan/wiki/How-to-Install-CKAN-1.7-on-OS-X-10.7-Lion)
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)
* [Apache Solr](http://lucene.apache.org/solr/)