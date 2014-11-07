Tested with CKAN 2.3a.

This is based on the Ubuntu 10.04 source install instructions from [docs.ckan.org](http://docs.ckan.org).

1. Install [Homebrew](http://brew.sh/). Homebrew is a free third-party package manager for OS X that installs software packages into /usr/local. We'll use Homebrew to install some of CKAN's dependencies.

2. Install some CKAN dependencies:

    **Mercurial** `brew search mercurial` told me to install Mercurial using `pip install mercurial` or `sudo easy_install pip`, but those were crashing for me so I downloaded the latest package for OS X form the [Mercurial website](http://mercurial.selenic.com/) and installed it that way instead. It seems to have installed Mercurial to `/Library/Python/2.7/site-packages/mercurial`.

    **python-virtualenv** This isn't in Homebrew so I installed it using pip: `sudo pip install virtualenv`.

    **wget** Install with Homebrew: `brew install wget`

    **build-essential** This is an Ubuntu-specific package that doesn't exist for OS X. On OS X, just make sure you have an up to date version of Xcode installed.

    **git** You can install git with `brew install git` or using the OS X package from the [Git website](http://git-scm.com/). 

    **svn** Install it with `brew install svn`

    **libxml2-dev, libxslt-dev, python-dev, libpq, openjdk-6-jdk** These come preinstalled on OS X. 

    Info: Manual installation the **Postgresql, Solr, Jetty(Tomcat)**

3. Install CKAN into a Python virtual enviroment.
   
   [Recommend the official documents](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)

    `mkdir -p ~/ckan/lib`
    `sudo ln -s ~/ckan/lib /usr/lib/ckan`
    `mkdir -p ~/ckan/etc`
    `sudo ln -s ~/ckan/etc /etc/ckan`

    a. Create a Python [virtual environment](http://www.virtualenv.org)(virtualenv) to install CKAN into, and activate it:

    `sudo mkdir -p /usr/lib/ckan/default`
    `sudo chowm 'whoami' /usr/lib/ckan/default`
    `virtualenv --no-site-packages /usr/lib/ckan/default`
    `. /usr/lib/ckan/default/bin/activate`

    Important: avctivate virtualenv
    `. /usr/lib/ckan/default/bin/activate`
    `(default) $ _`

    b. Install the CKAN source code into your virtualenv. To install the latest stable release of CKAN(2.2.1), run:

    `pip install -e 'git+https://github.com/ckan/ckan.git@ckan-2.2.1#egg=ckan'`

    or latest:

    `pip install -e 'git+https://github.com/ckan/ckan.git#egg=ckan'`
   
    c. Install the Python modules that CKAN requires into your virtualenv:

        Changed in version 2.1: In CKAN 2.0 and earlier the requirement file was called `pip-requirements.txt` not `requirements.txt` as below.

        `pip install -r /usr/lib/ckan/default/src/ckan/requirements.txt`

    d. Deactivate and reactivate your virtualenv, to make sure you’re using the virtualenv’s copies of commands like `paster` rather than any system-wide installed copies:

        `deactivate`
        `. /usr/lib/ckan/default/bin/activate`