

Decide, if Feature should be in the first release 1.0 or forward it to 2.0 (implemented in 1.x).

## Features

### JSON Schema

* JSON Schema für die diversen Files definieren.

### ansible

Production ready ansible version.

https://github.com/okfde/fragdenstaat.de-ansible
Ansible to deploy FragDenStaat.de - a Django app with Postgres database, ElasticSearch search engine, Celery+RabbitMQ background queue and a full email server with postfix and dovecot on Ubuntu Xenial.

https://github.com/jcalazan/ansible-django-stack

### Docker

* App als Docker Container ausliefern
* Dokumentation aktualisieren
* standard python container verwenden https://github.com/docker-library/docs/tree/master/python
  * ist da postgresql schon dabei?
  * wer könnte das erstellen des docker containers übernehmen.

### Documentation

* documentation should be available online (in one page for easy search of the whole documentatoin) and in the downloadable distribution.
* do research about proper documentation method
* docs badge (passing)
* research about documentation options
* define documentation workflow and conventions.

### SEO

* SEO: Sitemap, Google Search Console, ...
* Sitemap https://github.com/OKFNat/offenewahlen-api/issues/40
* https://djangopackages.org/packages/p/django-seo/
* https://docs.djangoproject.com/en/2.0/ref/contrib/sitemaps/
* Dokumentation aktualisieren

### API Endpoint Aggregated Metrics

* API Endpoint: Aggregierte Metriken (Gesamtergebnis) 
  * https://github.com/OKFNat/offenewahlen-api/issues/177
  * https://github.com/OKFNat/offenewahlen-api/issues/51
  * https://github.com/OKFNat/offenewahlen-api/issues/66
  - Gesamtergebnisse der Parteien
  - Ergebnisse der Parteien auf Bundesländer-Ebene
  - Ergebnisse der Parteien auf Bezirks-Ebene
  - Wahlbeteiligung auf Bundes-, Bundesländer- und Bezirks-Ebene
* Dokumentation aktualisieren

### File-Export

* Datenformat definieren: results.json, meta.json, aggregated.json
* Daten als Files exportieren https://github.com/OKFNat/offenewahlen-api/issues/108
  * https://github.com/OKFNat/offenewahlen-api/issues/208
  * https://github.com/OKFNat/offenewahlen-api/issues/179


