# Bootstrap Klone 2.x/3.x on Linux (any distro)

Create the top-level Makefile in an empty directory:

    $ mkdir klone2
    $ cd klone2
    $ vi Makefile
    ... (Makefile follows) ...
    KLONE_VERSION = 2.0.0
    WEBAPP_DIR = $(CURDIR)/webapp 
    include klapp.mk
    klapp.mk: ; wget -O $@ -c http://koanlogic.com/klone/klapp-2.0.0.mk

Build all:

    $ make

Run Klone and fetch the index page:

    $ ./kloned
    $ wget http://localhost:8080/