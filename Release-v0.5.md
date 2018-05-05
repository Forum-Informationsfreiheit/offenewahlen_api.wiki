Name: grillitsch

Proximate release date: 2018


## To Prepare

* write ANNOUNCEMENT-v0.5.md

## Release

### New Features

* flexible deployment:
  * Rootserver, Heroku Setup
  * Settings Prozess fixieren
  * Environmnent Tests
* add CI via Travis
* loader.io file
* https https://github.com/OKFNat/offenewahlen-api/issues/14
* add test, if app was correctly installed and is running properly: both, app and database setup needs to be tested. add results to documentation (README.md and DEVELOPMENT.md)
* look at [coverage](http://coverage.readthedocs.io/en/latest/install.html) 
* [Video: Testing Django with Travis CI](https://www.youtube.com/watch?v=uFRJsbV8W_4)
* [Weitere Test-Umgebungen](https://docs.djangoproject.com/en/2.0/topics/testing/advanced/#other-testing-frameworks)
* add sphinx documentation build badge: http://flask-forecaster.readthedocs.io/en/latest/?badge=latest

**Research**

* [Django mit Apache und mod_wsgi](https://docs.djangoproject.com/en/dev/howto/deployment/wsgi/modwsgi/)
  * [mod_wsgi und Virtual Environments](https://modwsgi.readthedocs.io/en/develop/user-guides/virtual-environments.html)
  * [How To Serve Django Applications with Apache and mod_wsgi on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04)
  * [Stackoverflow: multiple django sites with apache & mod_wsgi](https://stackoverflow.com/questions/1553165/multiple-django-sites-with-apache-mod-wsgi#answer-1553751)
  * [Configure mod_wgsi](http://blog.dscpl.com.au/2012/10/requests-running-in-wrong-django.html)
* [vhost Beispiele](http://httpd.apache.org/docs/current/vhosts/examples.html)
* [Django Book: Deploying Django](https://djangobook.com/deploying-django/)
* [Apache mod_python](http://modpython.org/)
* [Djangofriendly](http://djangofriendly.com/hosts/): one-click Hosting.pi
* [Scaleway](https://www.scaleway.com/docs/deploy-your-django-application-with-the-python-instant-apps/)
* [How To Set Up Django with Postgres, Nginx, and Gunicorn on Ubuntu 16.04 ](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04): hab an sich alles mit der Anleitung geschafft.
* [Django und Gunicorn](https://docs.djangoproject.com/en/dev/howto/deployment/wsgi/gunicorn/)
* [Gunicorn und Nginx](http://docs.gunicorn.org/en/latest/deploy.html)
* [Serving multiple Django applications with Nginx and Gunicorn](http://michal.karzynski.pl/blog/2013/10/29/serving-multiple-django-applications-with-nginx-gunicorn-supervisor/): schon sehr alt (2013)
* [Digital Ocean: How To Install and Configure Django with Postgres, Nginx, and Gunicorn ](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-django-with-postgres-nginx-and-gunicorn)
* [Django Apps auf Heroku](https://devcenter.heroku.com/articles/django-app-configuration)
* [Heroku Django Template](https://github.com/heroku/heroku-django-template)
* [Django Tutorial Part 11: Deploying Django to production](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Deployment)


### Improvements


### Bugs


