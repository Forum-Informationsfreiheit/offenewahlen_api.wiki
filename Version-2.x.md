Sammeln von Features für die nächste Version der App nach der #NRW17.

## Daten importieren

### Anforderungen
- Ausliefern der Daten via restfull-API. Trennung des Zugangs zwischen Open und Closed Data mittels Authentifizierung.
- Erstellen und verwalten einer Liste mit **allen** Parteien. [#44](https://github.com/OKFNat/offenewahlen-nrw17/issues/44)
  - Inhalt soll kontinuierlich wachsen und sich komplettieren. Anfangen mit den aktuelle nötigen Parteien.
  - mit folgenden Attributen: 
    - Wikidata ID der Partei
    - Voller Name der Partei
    - Kürzel der Partei
    - Parteienfamilie auf europäischer Ebene: Historie erhalten.
- Erstellen und verwalten einer Liste mit **allen** Wahlen.
  - Inhalt soll kontinuierlich wachsen und sich komplettieren. Anfangen mit den aktuelle nötigen Wahlen.
  - mit folgenden Attributen: 
    - Wikidata ID der Wahl
    - Voller Name der Wahl
    - Kürzel der Wahl
    - Wahl-Typ: Bundespräsidentenwahl, Nationalratswahl, Gemeinderatswahl, Landtagswahl, etc.
    - administrativ-räumliche Ebene: Gemeinde, Bezirk, Bundesland, Staat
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
