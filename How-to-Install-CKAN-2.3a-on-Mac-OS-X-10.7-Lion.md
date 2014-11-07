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