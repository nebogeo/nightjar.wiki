# Migrating the server

## General structure

The nightjar site is based on django, a web framework written in python. The text content and site structure is stored in mysql while images and everything else is on the file system. The games are built with Racket (a dialect of the lisp programming language which matches the client side game language we use which gets compiled to javascript). Racket provides it's own web server for each game, running on a local IP address. These are reverse proxied by Apache in order to connect them to an external URL, and in some cases are also load balanced too.

The Apache setup on the main site server (nightjar1) configures the django site, the nest hunting and nightjar games as well as the class egglab version which are all running here.

The secondary server (nightjar2) only contains the main egglab game.

## First steps

Update everything on the destination server:

    $ sudo apt-get update
    $ sudo apt-get upgrade

chmod the www directory temporarily to a+wr:

    $ chmod a+wr /var/www

In the original server scp the directory contents over:

    $ scp -r /var/www/nightjar xx.xx.xx.xx:/var/www/

## Setting up mysql

In the original server, dump the database:

    $ sqldump -u root -p nightjar > dump.sql

On the destination server, set mysql root password if required:

    sudo /etc/init.d/mysql stop
    sudo mysqld_safe --skip-grant-tables &
    mysql -u root mysql

    > SET authentication_string = PASSWORD('MyNewPass') WHERE User = 'root'

exit, kill mysqld_safe and restart it:

    $ sudo /etc/init.d/mysql start

Now log back in as root:

    $ mysql -u root 

Now we create an empty nightjar db an user with access - check in
nightjar/settings.py for the database user/password etc that the site
uses.

    > create database nightjar
    > CREATE USER 'nightjar'@'localhost' IDENTIFIED BY 'password';
    > GRANT ALL PRIVILEGES ON nightjar.* TO 'nighjar'@'localhost';
    > FLUSH PRIVILEGES;

Now scp dump.sql from the original server, and restore it in mysql
command line via:

    > source dump.sql

Now we have the database set up ready for django to read it.

## Installing django

Find out the django version used on the original server:

    $ python
    >>> import django
    >>>  django.VERSION
    (1, 3, 1, 'final', 0)

Install django on the destination via pip so we can have a specific
version:

    $ sudo pip install django==1.3.1

Install python mysql library:

    $ sudo install python-mysql

Test django - if all the versions match then it should run ok:

    $ python manage.py runserver
    Validating models...

    0 errors found
    Django version 1.3.1, using settings 'nightjar.settings'
    Development server is running at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.

## Setting up apache to host the django site

On the original server, scp /etc/apache2/sites-available/nightjar to
the same place in the destination server.

Activate the site by creating a symbolic link:

    $ cd /etc/apache2/sites-enabled/
    $ sudo ln -s ../sites-available/nightjar nightjar
    $ sudo apache2ctl restart

Set up apache modules we need:

    $ sudo apt-get install libapache2-mod-wsgi
    $ sudo a2enmod headers proxy proxy_http rewrite

Test the site by putting the IP address in your browser.
Any errors go to /var/log/apache2/nightjar-error.log

## Moving the games

scp the directory(s) in www to the destination server.

Install racket:

    $ sudo apt-get install racket

Test the game server:

    $ cd /var/www/where-is-that-nest
    $ ./run
    unit testing filter-string.ss
    open existing db
    opened log: log.txt
    Started server at: Friday, November 4th, 2016
    server is running...

The first time it takes a while as it silently installs the sqlite library.

Install daemon tools - used to manage the game server processes:

    $ sudo apt-get install daemontools

Start the game server:

    $ nohup supervise . &

Run this in each of the game directories. The IP address used is
specified in the 'run' shell script.

Remember to chmod the www directory back to it's correct permissions:
$ sudo chmod 755 /var/www

