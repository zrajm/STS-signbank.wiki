# How to Translate STS-Signbank

The signbank software is written in such a way that it is relatively easy to
translate the user interface/web page to a new language. The following are some
notes I've on translations collected while translating STS-signbank into
Swedish.

The below stuff assumes you already have an instance of STS-signbank (or
FinSL-signbank) up and running on a machine running Ubuntu Linux (see
[Installing STS-Signbank]). 

All commands below should be executed inside the Python virtual environment you
set up for your signbank during installation. To enter your `venv` run the
following:

    $ cd sts-signbank                  # your signbank directory
    $ source venv/bin/activate         # activate the venv


# Adding a New Language

The file [docs/translation.rst] in the [FinSL-signbank] Github repo contains
information relevant to this.

Add the relevant language to `LANGUAGES` in the `signbank/settings/base.py`
config file, then run:

    $ python bin/develop.py makemigrations
    $ python bin/develop.py migrate

If you now reload the signbank page you should have, and an extra language
button enabled.

This will have to be performed separately for the production environment:

    $ python bin/production.py makemigrations
    $ python bin/production.py migrate


# Updating Translations

Throughout the source code there are annotations specifying which text in the
source that is translatable. These can (automatically) assembled into a `.po`
file containing these messages, into which one may write translations. These
translations are thereafter compiled into something which the Django
application uses (a corresponding `.mo` file, if I understand correctly).

    locale/sv/LC_MESSAGES/django.po


## Creating a New `.po` File

To prepare or update `.po` file with all the messages currently existing in the
source code, run the following command ('-i venv' option ignores the python
virtual environment folder, and does not traverse code found there).

    $ python bin/develop.py makemessages -i venv


## Writing Actual Translations

After having updated the `.po` file, the new messages can be compiled using the
following command (the `--locale sv` option is optional, if not used then
*everything* is recompiled, and that just takes a bit longer).

    $ python bin/develop.py compilemessages --locale sv

NOTE: If you get the error 'CommandError: Can't find msgfmt. Make sure you have
GNU gettext tools 0.15 or newer installed.' when running the above command, run
`apt-get install gettext`.


## Start Locally (for Development)

If everything is configured correctly, you can start a local instance with
following commands:

    $ python bin/develop.py runserver localhost:8000

And then access it through: `http://localhost:8000/`.

This is fine for development, or testing that you've managed to set everything
up correctly (or at least well enough for it to run). If your plan is to set up
a proper FinSL-signbank server then continue reading.

(If you get the error "ModuleNotFoundError: No module named 'debug_toolbar'"
when trying to start, run the command, `pip install django-debug-toolbar`.
[https://stackoverflow.com/a/54514011/351162])

[https://finsl-signbank.readthedocs.io/en/latest/installation.html#database-migration]


## Start on Server (Production Environment)

The server is setup so that our Django web server talks to port 8080, but
externally we access it by going to `https://signbank.ling.su.se/`. (There's
some additional server setup which I wasn't responsible for, which moves web
traffic between the two.)

Or run in your network/internet by entering your IPaddress or your hostname
(you can change the port if needed).

    $ python bin/production.py runserver 0.0.0.0:8080

(See also FinSL-signbank [Database
Migration](https://finsl-signbank.readthedocs.io/en/latest/installation.html#database-migration).)


## Performing 'migrations' (If Needed)

Sometimes you can get the following error message on startup:

    $ python bin/production.py runserver 0.0.0.0:8080
    Performing system checks...

    System check identified no issues (0 silenced).
    You have 9 unapplied migration(s). Your project may not work properly until
      you apply the migrations for app(s): admin, auth, dictionary, guardian,
      notifications, video.
    Run 'python manage.py migrate' to apply them.

    August 20, 2020 - 12:00:19
    Django version 2.2.11, using settings 'signbank.settings.production'
    Starting development server at http://0.0.0.0:8080/
    Quit the server with CONTROL-C.

In these cases, press Ctrl-C and run:

    $ python bin/develop.py migrate

When its running you should see something like:

    Operations to perform:
    Apply all migrations: admin, auth, contenttypes, dictionary,
      django_comments, django_summernote, flatpages, guardian, notifications,
      reversion, sessions, sites, tagging, video
    Running migrations:
    Applying admin.0003_logentry_add_action_flag_choices... OK
    Applying auth.0009_alter_user_last_name_max_length... OK
    Applying auth.0010_alter_group_name_max_length... OK
    Applying auth.0011_update_proxy_permissions... OK
    Applying dictionary.0002_auto_20200125_1039... OK
    Applying guardian.0002_generic_permissions_index... OK
    Applying notifications.0007_add_timestamp_index... OK
    Applying notifications.0008_index_together_recipient_unread... OK
    Applying video.0002_auto_20200125_1039... OK

'migrations' are a Django-specific thing – One can think of them as version
control for the database schema. The are used to apply any changes to the
models (i.e. add or delete fields in the database schema).

Further documentation on migrations can be found in the Django documentation on
[Migrations](https://docs.djangoproject.com/en/3.1/topics/migrations/).


[signbank/settings/base.py]: https://github.com/zrajm/STS-signbank/blob/master/signbank/settings/base.py

[docs/translation.rst]: https://github.com/Signbank/FinSL-signbank/blob/master/docs/translation.rst

[STS-signbank]: https://github.com/zrajm/STS-signbank

[FinSL-signbank]: https://github.com/Signbank/FinSL-signbank

<!--[eof]-->
