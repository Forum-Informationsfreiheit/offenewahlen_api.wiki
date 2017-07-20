Lead: Stefan

Verschiedenste Daten müssen zuerst in die postgreSQL der Django-App geladen werden. Vor allem die Ergebnisse, die als XML vom BMI ausgeliefert werden, müssen runtergeladen und dann in die Datenbank importiert werden. Weiters braucht es auch eine Schnittstelle für das TXT-Format, sowie JSON-Files mit Parteien und Gemeinden. Der Import muss gescheduled sowie manuell gestartet werden können.

Beachten: Die Daten zu einem Wahlsprengel können aktualisiert werden, es sind also mehrere Eintragungen zu ein und der selben spatial_id möglich. Bei DB-Design bedenken!

## Anforderungen

- Scheduling des XML-Imports via `config.json` sowie direkt via Function-Call
- Download der Rohdaten (XML, TXT) via Web-Request
- Importieren von Daten aus JSON und CSV Files (Ergebnisse, Geometrien, Parteien, Gemeindein)
- Speichern der Rohdaten (XML, TXT, JSON) in postgresql-DB
- Importieren der Ergebnisse (XML + TXT) in die postgreSQL-Datenbank. Speichern der Ergebnisse der Checks.
- Test-Datensatz für BMI XML ausarbeiten und online stellen
- Datenmodelle für Rohdaten (XML + TXT) und postgresql-Datenbank
- Import einer alten Wahl zum Testen
- Import des alten TXT-Fileformats als Fallback
- Import von Partei-Listen
- Import von Gemeinde-Listen
- Importieren einer vergangenen Wahl zum Testen
- Sparsames Aktualisieren der postgresql-Eintragungen: schauen, Datei neu ist und dann Gemeindeergebnis für Gemeindeergebnis abfragen, vergleichen und wenn nötig neue Werte abspeichern
- Testen der Datenimporte auf Konsistenz, Korrektheit und Komplettheit der Daten
  - Dateitypen
  - Summe valide Stimmen und invalide Stimmen gleich Stimmen
  - Summe Stimmen der Parteien gleich valide Stimmen
  - Stimmen kleiner gleich Zahl der Wahlberechtigten

## Validierung
