NOTE: These instructions are not properly fleshed out yet. (I.e. I tried this
once, and haven't gotten up and running yet, so more work is needed here.)


# Installing Global-signbank

(Section added: 2021-04-25)

In trying to get global-signbank working, I tried first using python3, but that
gave me a 'x86_64-linux-gnu-gcc' related error, I couldn't fix (something
abouth the wrong number of args to Python function).

I therefore tried installing global-signbank using python2, with the following
commands:

    apt-get install python3-venv               # Python virtualenv
    apt-get install libxml2-dev libxslt-dev python-dev
    aptitude install python3-virtualenv
    virtualenv -p /usr/bin/python2.7 venv
    source venv/bin/activate
    pip install -r requirements.txt

This seemed to fare better (ie installation worked without a hitch), except
that I still couldn't start the signbank web Django server with:

    python bin/develop.py runserver localhost:8000


Tried installing Global-signbank (https://github.com/Signbank/Global-signbank)
and got a couple of new (exciting!) error messages. One of them was:

    *********************************************************************************
    Could not find function xmlCheckVersion in library libxml2. Is libxml2 installed?
    *********************************************************************************
    error: command 'x86_64-linux-gnu-gcc' failed with exit status 1

But this I managed to solve by running:

    apt-get install libxml2-dev libxslt-dev python-dev

<!--[eof]-->
