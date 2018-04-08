## Goal

* Prozess zwischen der Abgabe der Stimme bis hin zur Berichterstattung sichtbar machen
* Behind the Scences der Wahl aus Datensicht
* Den Verlauf der Ergebnisse am Wahltag rückverfolgbar machen
* Wahlergebnis darstellen: Gemeinde, Partei, Auszählungsgrad
* eine innovative, neue Darstellung entwickeln

## Features

### https

* [How to Setup a SSL Certificate on Nginx](https://simpleisbetterthancomplex.com/tutorial/2016/05/11/how-to-setup-ssl-certificate-on-nginx-for-django-application.html)

### Data enrichment

* Datenimport von BMI
  * Dichte-Daten hinzufügen
  * Gemeindekennzahlen checken
  * Diff abfragen vor Import

### Connect with MeineAbgeordneten

### Crowdsource base data

https://github.com/OKFNat/offenewahlen-api/issues/44

### Echtzeit Visualisierungen

* Import-Check Dashboard https://github.com/OKFNat/offenewahlen-api/issues/151
* https://github.com/OKFNat/offenewahlen-api/issues/29
* https://github.com/OKFNat/offenewahlen-api/issues/131
* https://github.com/OKFNat/offenewahlen-api/issues/72
* https://github.com/OKFNat/offenewahlen-api/issues/28
* https://github.com/OKFNat/offenewahlen-api/issues/90
* https://github.com/OKFNat/offenewahlen-api/issues/149
* https://github.com/OKFNat/offenewahlen-api/issues/182
* https://github.com/OKFNat/offenewahlen-api/issues/102
* https://github.com/OKFNat/offenewahlen-api/issues/110
* https://github.com/OKFNat/offenewahlen-api/issues/10
* https://github.com/OKFNat/offenewahlen-api/issues/189
* https://github.com/OKFNat/offenewahlen-api/issues/25
* https://github.com/OKFNat/offenewahlen-api/issues/41
* https://github.com/OKFNat/offenewahlen-api/issues/70
* https://github.com/OKFNat/offenewahlen-api/issues/69
* [ ] Konzept für Kampagne ausarbeiten ([#180](https://github.com/OKFNat/offenewahlen-nrw17/issues/180))
* [ ] Nach der Wahl einen Webcast organisieren
* MultiplikatorInnen: davor (2-3 Wochen) kontaktieren, damit sie am Wahlabend etwas teilen
* Blog Post, Tweets, Facebook Posts, Email, Newsletter für Launch vorbereiten
* Facebook Realtime zu Launch machen?
* Tease Visualisierungen: die Tage davor einen Teaser zu den zu erwartenden Visualisierungen aussenden, um Interesse zu wecken.
* Launch
  * nicht zu viel trara
  * relevante Akteure gezielt ansprechen
  * bestehende Community aktivieren
  * auch im Ausland bewerben: OK-DE, WM-DE, C3 Berlin, Zeitungen, auch englischsprachiger Raum
* Test-Wahl
  * Test-Datensatz BMI erstellen
  * Test-Wahl BMI durchführen
  * Test Import durchführen
  * umstellen auf ELECTION_config.json
  * nicht-municipalities auch in datenbank speichern
  * sollen die schritte ausgeführt werden und feler in log geschrieben werden, oder der ablauf unterbrochen und ein error geworfen werden?
    * anzahl gemeinden die nicht gefunden
    * liste an gemeinden die nicht gefunden wurden
    * summen falsch
    * zeitstempel nicht aufsteigend
    * partei fehlt (gibt es so etwas?)
* https://github.com/OKFNat/offenewahlen-api/issues/225
* View Koalitionsabkommen

### Connect with Offenes Parlament

### Caching

* [Memcached installieren](https://djangosteps.wordpress.com/2013/07/03/setup-memcache-for-django-in-a-development-environment/): beste, schnellste und einfachste Lösung fürs Caching bei Django. 
* Regelmässiges Neustarten des Python Prozesse via CRON-Job um Aufhängen zu vermeiden.

### Vorzugsstimmen

* Vorzugsstimmen hinzufügen

### Native App

* React native für web app: macht ausliefern einer web app für android und ios einfach

### Python Package

### Liste Parteien

- Erstellen und verwalten einer Liste mit **allen** Parteien. [#44](https://github.com/OKFNat/offenewahlen-nrw17/issues/44)
  - Inhalt soll kontinuierlich wachsen und sich komplettieren. Anfangen mit den aktuelle nötigen Parteien.
  - mit folgenden Attributen: 
    - Wikidata ID der Partei
    - Voller Name der Partei
    - Kürzel der Partei
    - Parteienfamilie auf europäischer Ebene: Historie erhalten.

### Liste Wahlen

- Erstellen und verwalten einer Liste mit **allen** Wahlen.
  - Inhalt soll kontinuierlich wachsen und sich komplettieren. Anfangen mit den aktuelle nötigen Wahlen.
  - mit folgenden Attributen: 
    - Wikidata ID der Wahl
    - Voller Name der Wahl
    - Kürzel der Wahl
    - Wahl-Typ: Bundespräsidentenwahl, Nationalratswahl, Gemeinderatswahl, Landtagswahl, etc.
    - administrativ-räumliche Ebene: Gemeinde, Bezirk, Bundesland, Staat

### Liste KandidatInnen

- Erstellen und verwalten einer Liste mit allen KandidatInnen.
  - Inhalt soll kontinuierlich wachsen und sich komplettieren. Anfangen mit den aktuelle nötigen KandidatInnen.
  - mit folgenden Attributen: 
    - Wikidata ID der KandidatIn
    - Vorname
    - Nachname: Historie soll erhalten bleiben.
    - Geburtsort
    - Parteizugehörigkeit: Historie soll erhalten bleiben.
- Erstellen und verwalten eine Liste mit den antretenden Listen zu einer Wahl.
  - mit folgenden Attributen: 
    - Wikidata ID
    - Zusammenstellung aus versch. Parteien falls vorhanden (Allianzen)
    - Name
    - adminstrative Einheiten in denen angetreten wird

### API Endpoint Add Election

* API Endpoint zum Pushen von Wahlen in standardisiertem JSON und mittels Authentifizierung; als zweite Option einen Ordner definieren, in dem nach JSON Files nachgesehen wird für mögliche Imports.
* https://github.com/evonove/django-oauth-toolkit
* Dokumentation aktualisieren

### Graph QL

* https://github.com/graphql-python/graphene
* graphQL

### Frontend Administration

* einfaches editieren, löschen und hinzufügen von Datenpunkten durch User ermöglichen, damit der Datenbestand up-to-date bleibt.
* Frontend Administration für Daten https://github.com/OKFNat/offenewahlen-api/issues/117
* Dokumentation aktualisieren

### Import Candidates

* KandidatInnen importieren https://github.com/OKFNat/offenewahlen-api/issues/192

### Social Sharing 

* Social Sharing Funktion https://github.com/OKFNat/offenewahlen-api/issues/142

### Complaints

* Beanstandungen in Datenmodell hinzufügen

### Geometries

* Geometrien in Datenmodell einbinden und via API anbieten

### Translations

* Mehrsprachigkeit
  * https://github.com/OKFNat/offenewahlen-api/issues/187
  * https://github.com/OKFNat/offenewahlen-api/issues/146
  * http://www.django-rest-framework.org/topics/internationalization/

### Accessability

* Barrierefreiheit

