This guide assumes `python3` unless stating otherwise. It details how to
install STS-signbank inside a Python virtual environment. Before running any of
the commands below you need to enter the `venv` you [set up during
installation](#create-python-virtual-environment) using the following:

    $ cd sts-signbank                  # your signbank directory
    $ source venv/bin/activate         # activate the venv


# Contents

- [Download from GitHub](#download-from-github)
- [Create Python Virtual Environment](#create-python-virtual-environment)
- [Install Required Python Modules](#install-required-python-modules)
- [Setting up Django Admin Pages (Static Files)](#setting-up-django-admin-pages-static-files)
- [Configuring Signbank](#configuring-signbank)
  * [1. `signbank/settings/base.py`](#1-signbanksettingsbasepy)
  * [2. `signbank/settings/production.py`](#2-signbanksettingsproductionpy)
  * [3. `signbank/settings/settings_secret.py`](#3-signbanksettingssettings_secretpy)
- [Setting Up the Database](#setting-up-the-database)
  * [Set Home Page Name in Database](#set-home-page-name-in-database)
- [Create Admin User](#create-admin-user)
- [Production Server Configuration](#production-server-configuration)


# Download from GitHub

(Section updated: 2021-04-19)

Zrajm's fork (with some modifications like an added Swedish translation).

    $ git clone https://github.com/zrajm/STS-signbank.git sts-signbank

The original Finnish signbank:

    $ git clone https://github.com/Signbank/FinSL-signbank.git finsl-signbank


# Create Python Virtual Environment

(Section updated: 2021-04-19)

First off, we create a Python virtual environment, later on we use this
environment to install all the required Python modules in this directory,
rather than install it globally as root.

In order to use this environment we need to make sure that it is always
activated in later steps. This is done with `cd sts-signbank && source
venv/bin/activate`. When the environment is active the command prompt in the
shell always show '(venv)'. To remind you of this all below code snippets will
include the activation command, even though, if you're already in the virtual
environment you will not need to execute it again.

    $ cd sts-signbank
    $ python3 -m venv venv            # or 'virtualenv -ppython3 venv'
    $ source venv/bin/activate

For me, `python3 -mvenv venv` failed with an error message suggesting I should
install `python3-venv`, but I'm not root on the production server so I couldn't
do that there. Creating the virtual environment with the above suggested
`virtualenv` command seems to work fine, though. (That `virtualenv` command
also makes sure that `python` is linked to `python3` within the virtual
environment.)


# Install Required Python Modules

(Section updated: 2021-04-21)

    $ #pip install wheel                        # if install fails
    $ pip install -r requirements.txt
    $ pip install django-debug-toolbar          # need for db later
    $ pip install docutils

(If you get the error "error: invalid command 'bdist_wheel'" when installing
the requirements, this is solved by first installing the Python module `wheel`
with the above commented out command.)

The above commands will install all the Python modules specified in
`requirements.txt` in the virtual environment directory
`venv/lib/python3.VERSION/site-packages` and a few commands in `venv/bin`.
(Most notably the `django-admin` command, but also commands called
`confusable_homoglyphs`, and `sqlformat`.)

The `django-debug-toolbar` will be needed later for the `createsuperuser` and
`makemigrations` commands, so you might as well install it now.

The `docutils` package is needed for the admin documentation (found by clicking
the 'DOCUMENTATION' link in the top right corner of the admin pages
[https://signbank.ling.su.se/admin/]). If you forget to add it at the
installation phase, you can install it later, but then you'll have to restart
the Django server with `python bin/production.py runserver 0.0.0.0:8080` (it
automatically detects page changes, but installation of new modules does not
seem to be autodetected).

# Setting up Django Admin Pages (Static Files)

Upon installing and loading the Django admin interface i noticed that
stylesheets etc. weren't loaded. In the server config we had set up the
directory to be served statically as `sts-signbank/signbank/static/` and the
CSS file the frontend was trying to load could be found in one of the
site-package directories created during the pip installation. In the end I did
the following to resolve the situation:

    $ cd sts-signbank/signbank/static/
    $ ln -s ../../venv/lib/python3.5/site-packages/django/contrib/*/static/* .

This symlinks from the static directory for the relevant packages (which were
only two, namely `gis` and `admin`). After this the admin pages loaded just
fine. https://signbank.ling.su.se/admin/


# Configuring Signbank

The following files need to be edited:

    $ signbank/settings/base.py           # Not on SU install
    $ signbank/settings/production.py
    $ signbank/settings/settings_secret.py


## 1. `signbank/settings/base.py`

(Section updated: 2021-04-19)

NOTE: Skip this section, if setting up the Stockholm University signbank. (The
default settings in my github repo, https://github.com/zrajm/STS-signbank.git,
already contain the correct settings.)

Modified settings in `signbank/settings/base.py`:

     #: A string representing the time zone for this installation.
    -TIME_ZONE = 'Europe/Helsinki'
    +TIME_ZONE = 'Europe/Stockholm'

     #: A string representing the language code for this installation. This should be in standard language ID format.
     #: For example, U.S. English is "en-us".
    -LANGUAGE_CODE = 'fi'
    +LANGUAGE_CODE = 'en-us'

    +# FIXME: change this? Or WSGI_FILE? (see https://finsl-signbank.readthedocs.io/en/latest/installation.html)
     # The full Python path of the WSGI application object that Django's built-in servers (e.g. runserver) will use.
     WSGI_APPLICATION = 'signbank.wsgi.application'


## 2. `signbank/settings/production.py`

(Section updated: 2021-04-19)

Settings changed in `signbank/settings/production.py`:

     #: IMPORTANT: The hostname that this signbank runs on, this prevents HTTP Host header attacks
    -ALLOWED_HOSTS = ['signbank.csc.fi']
    +ALLOWED_HOSTS = ['signbank.ling.su.se']

NOTE: The `ALLOWED_HOSTS` settings should NOT CONTAIN PORT NUMBER. If you're
accessing your server using e.g. `http://stssignbank.webtrick.se:8080/`, then
the correct setting to allow that is `ALLOWED_HOSTS =
['stssignbank.webtrick.se']`.

If you mistakenly do add a port number to this setting, then django will
happily start for you, but when trying to loading the corresponding web page
you will a `ERROR 400: Bad Request.` error

     # A list of directories where Django looks for translation files.
     LOCALE_PATHS = (
    -    '/home/signbank/signbank-fi/locale',
    +    '/home/stsbank/sts-signbank/locale',
     )

     #: The absolute path to the directory where collectstatic will collect static files for deployment.
     #: Example: "/var/www/example.com/static/"
    -STATIC_ROOT = '/var/www/signbank/static/'
    +STATIC_ROOT = '/home/stsbank/sts-signbank/signbank/static/'

     #: Absolute filesystem path to the directory that will hold user-uploaded files.
    -MEDIA_ROOT = '/var/www/signbank/media/'
    +MEDIA_ROOT = '/home/stsbank/sts-signbank/media/'
     # URL that handles the media served from MEDIA_ROOT, used for managing stored files.
     # It must end in a slash if set to a non-empty value.
    -MEDIA_URL = '/media/'
    +MEDIA_URL = '//teckensprakslexikon.su.se/movies/'

On a new install in April 2021 I suddenly got an error when starting the
server, saying that `STATICFILES_DIRS` cannot contain `STATIC_ROOT`, I
therefore commented out the `STATICFILES_DIRS` settings, and after that I
didn't get an error message when starting the server (with `python3
bin/develop.py runserver 0.0.0.0:8000`).

     STATICFILES_DIRS = (
    -    os.path.join(PROJECT_DIR, "signbank", "static"),
    +    #os.path.join(PROJECT_DIR, "signbank", "static"),
     )


## 3. `signbank/settings/settings_secret.py`

(Section updated: 2021-04-19)

Then I copied the secret settings template:

    $ cp -a signbank/settings/settings_secret.py.template signbank/settings/settings_secret.py

Modified settings in `signbank/settings/settings_secret.py` (to generate a
secret key use https://miniwebtool.com/django-secret-key-generator/):

     #: Make this unique, and don't share it with anybody. This is used to provide cryptographic signing.
    -SECRET_KEY = 'INSERT_$$$$_YOUR_%%%%_SECRET_@@@@_KEY_%%%%%%_HERE'
    +SECRET_KEY = '<SOMETHING ELSE>'

     #: A list of all the people who get code error notifications. When DEBUG=False and a view raises an exception,
     #: Django will email these people with the full exception information.
     ADMINS = (
    -    ('Firstname Lastname', 'your.email@address.com'),
    +    ('zrajm', 'sts-signbank@klingonska.org')
     )

     DATABASES = {
         'default': {
             'ENGINE': 'django.db.backends.sqlite3',
    -        'NAME': '/path/to/signbank.db',
    +        'NAME': '/home/stsbank/sts-signbank/signbank/dictionary/signbank.db',
         }
     }


# Setting Up the Database

From what I understand this is used to populate, or at least build up the
structure of the database. I'll just quote the docs on [Database migration] in
this section:

“First create migrations for django flatpages app to add translation fields
with django-modeltranslation:”

    $ pip install -r requirements.txt      # if you haven't already
    $ pip install django-debug-toolbar     # required by following command
    $ python bin/develop.py makemigrations

“Then migrate and load fixture for flatpages:”

    $ python bin/develop.py migrate
    $ python bin/develop.py loaddata flatpages_initial_data

[Database migration]: https://finsl-signbank.readthedocs.io/en/latest/installation.html#database-migration


## Set Home Page Name in Database

The database contains the name of site.

If this is not set properly then links to comments will not work, but you'll
instead get redirected to whatever site is set in the database. (There might be
other effects as well, but this is the only thing I've seen so far.) In my case
this meant that when I clicked on a comment (top right, on the "Home" page) I
was redirected to:

    https://example.com/comments/cr/9/6/#c1

Instead of the expected:

    https://signbank.ling.su.se/comments/cr/9/6/#c1

Which was pretty useless.

One way to fix this problem is to dump the database to a text file, then change
the value in the dump and restore the database from the dumped file.

    $ sqlite3 signbank.db .dump >signbank.db.dump.txt

Thereafter, open the file `signbank.db.dump.txt` in your favorite editor and
find the following line (where <domain> is whatever your current configuration
is, by default it is `example.com`).

    INSERT INTO django_site VALUES(1,'<domain>','<domain>');

Replace <domain> with your site's domain name (that could be `localhost:8000`
if you're running it locally, or `signbank.ling.su.se` if your running a server
installation of your own, or anywhere in between).

Restoring the database from the dump is achieved using:

     $ sqlite3 signbank.db <signbank.db.dump.txt


# Create Admin User

    $ python bin/develop.py createsuperuser

Now you should be able to login through the Django admin interface using the
username and password specified for the `createsuperuser` command.

    http://localhost:8000/admin/


# Production Server Configuration

(Section added: 2021-04-28)

When running a signbank system on a development machine, it is usually
convenient to let Django serve all the files, but when setting up a production
server it might be sensible to let some other system serve static and media
files.

In the Stockholm university setup, our server use nginx to serve these files,
and a couple of extra steps needs to be performed inside the Django setup to
make this work.

When serving files using Django, all the packages installed in your `venv` seem
to get their respective `static` directory automatically served, however, the
external nginx system we use only serve static files from one directory (namely
the `signbank/static/` directory inside the repository). We thus need to make
sure all static files can be reached from here.

The easiest way to achieve this is to:

    $ cd signbank/static
    $ ln -s ../../venv/lib/python*/site-packages/*/static/* .

This will add symlinks from `signbank/static` to all the relevant package
static directories.

If this is not done, then some parts (e.g. the loading editing of pages) of the
signbank will not load properly, and if you open the console you'll see error
messages indicating 404 errors.

Hmm. Apparently the right way to handle this is actually to use the following.

    $ python bin/production.py collectstatic

    You have requested to collect static files at the destination
    location as specified in your settings:

        /home/stsbank/sts-signbank/signbank/static

    This will overwrite existing files!
    Are you sure you want to do this?

    Type 'yes' to continue, or 'no' to cancel: yes

    231 static files copied to '/home/stsbank/sts-signbank/signbank/static'.

For some further information on how Django handles statics files:
https://stackoverflow.com/a/48776397/351162


<!--[eof]-->
