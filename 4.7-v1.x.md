## Goal

* Prozess zwischen der Abgabe der Stimme bis hin zur Berichterstattung sichtbar machen
* Behind the Scences der Wahl aus Datensicht
* Den Verlauf der Ergebnisse am Wahltag rückverfolgbar machen
* Wahlergebnis darstellen: Gemeinde, Partei, Auszählungsgrad
* eine innovative, neue Darstellung entwickeln

## Features

### Data enrichment

* Datenimport von BMI
  * Dichte-Daten hinzufügen
  * Gemeindekennzahlen checken
  * Diff abfragen vor Import

### Connect with MeineAbgeordneten

### Connect with Offenes Parlament

### Caching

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

