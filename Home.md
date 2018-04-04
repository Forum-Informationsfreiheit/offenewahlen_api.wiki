**Willkommen zum Wiki zur Open Election Data API**

**[https://offenewahlen.at](http://offenewahlen.at)**

![Offene Wahlen](https://github.com/OKFNat/offenewahlen-at/blob/master/images/logos/ow-at.png)

## Ziel

Eine Open Data API mit sämtlichen historischen Wahlergebnisen aus Österreich. Technisch wird dazu eine Django-App mit postgresql-Datenbank auf Heroku aufgesetzt. Wichtig ist dabei natürlich der Open-Aspekt: Die App ist Open-Source ([MIT Lizenz](https://opensource.org/licenses/MIT)), soll kontinuierlich verbessert werden und in Zukunft die Ausgangsbasis für diverse Analysen und Visualisierungen zu den kommenden Wahlen dienen.

## Ressourcen

**Wiki**

* [1. Allgemein](https://github.com/OKFNat/offenewahlen-api/wiki/1.-Allgemein)
* [2. Backend](https://github.com/OKFNat/offenewahlen-api/wiki/2.-Backend)
  * [2.1 Data Import](https://github.com/OKFNat/offenewahlen-api/wiki/2.1-Data-Import)
  * [2.2 Data Export](https://github.com/OKFNat/offenewahlen-api/wiki/2.2-Data-Export)
* [3. Frontend](https://github.com/OKFNat/offenewahlen-api/wiki/3.-Frontend)
  * [3.1 Story und Design ausarbeiten](https://github.com/OKFNat/offenewahlen-api/wiki/3.1-Story-und-Design-ausarbeiten)
  * [3.2 Visualisierungen entwickeln](https://github.com/OKFNat/offenewahlen-api/wiki/3.2-Visualisierungen-entwickeln)
* [4. Kampagne](https://github.com/OKFNat/offenewahlen-api/wiki/4.-Kampagne)
* [5. Projekt Management](https://github.com/OKFNat/offenewahlen-api/wiki/5.-Projekt-Management)
* [6. Version 2.x](https://github.com/OKFNat/offenewahlen-api/wiki/6.-Version-2.x)
* [7. Deployment](https://github.com/OKFNat/offenewahlen-api/wiki/7.-Deployment)

**Projects**

1. [Backend](https://github.com/OKFNat/offenewahlen-api/projects/2)
2. [Frontend](https://github.com/OKFNat/offenewahlen-api/projects/1)
3. [Projekt Koordination](https://github.com/OKFNat/offenewahlen-api/projects/3)
4. [Deployement](https://github.com/OKFNat/offenewahlen-api/projects/4)
4. [Kampagne](https://github.com/OKFNat/offenewahlen-api/projects/6)

**Milestones**

1. [Alpha](https://github.com/OKFNat/offenewahlen-api/milestone/5)
2. [Interne Testwahl](https://github.com/OKFNat/offenewahlen-api/milestone/22)
3. [BMI Testwahl](https://github.com/OKFNat/offenewahlen-api/milestone/25)
4. [NRW17](https://github.com/OKFNat/offenewahlen-api/milestone/24)
5. [v2](https://github.com/OKFNat/offenewahlen-api/milestone/26)

## Die Nationalratswahl 2017

Die Nationalratswahl 2017 findet am 15. Oktober statt. Nach den Beanstandungen des VGH, werden dieses Mal die Ergebnisse allen Medien und einzelnen ausgewählten Akteuren zum ersten Mal erst ab 17 Uhr zur Verfügung gestellt. Wir sind zum ersten Mal mit dabei.

Es treten 16 Listen an, welche die KandidatInnen für die 183 Nationalrats-Sitze entsenden.

**Termine / Fristen**

* 25.07. Sammeln der Unterstützungserklärungen bis 18. August
* 18.08. Letzter Termin Landeswahlvorschläge
* 28.08. Letzter Termin Bundeswahlvorschläge
* 11.10. Letzter Termin Wahlkarten-Anträge schriftlich
* 13.10. Letzter Termin Wahlkarten-Anträge persönlich
* 15.10. Wahltag
* 16.10. Auszählung der Briefwahl
* 16-10. Auszählung Wahlkarten aus aus fremden Wahlkreisen - endgültiges Wahlergebnis
* 14.11. Letzer Termin Konstitutierung des Nationalrates

## Plan

**Projekt-Plan**

* [x] Warte-Seite online stellen
* [x] Menschen einladen: DesignerIn, Django-EntwicklerInnen, DatenjournalistInnen, Wahl-Nerds, Studierende, uvm. auf Mailingliste, Newsletter, Social Media, etc. einladen.
* [x] Datenimport Setup Basis-Daten
* [x] NRW13 Wahl importieren
* [x] Datenauslieferung an Client (JSON)
* [ ] Story und Design für Frontend überlegen
* [ ] Datenimport BMI: JSON
* [ ] Visualisierungen für Frontend entwickeln
* [ ] Kampagne für Launch erarbeiten 
* [ ] Launching-Prozesse entwickeln
* [ ] Test-Wahl durchführen: intern und BMI 
* [ ] Dokumentation abschliessen
* [ ] Nationalratswahl 2017 am 15. Oktober 2017
* [ ] Dokumentation

## Mitmachen

Nähere Infos, wie du mitmachen kannst sind in der [README.md](https://github.com/OKFNat/offenewahlen-nrw17#mitmachen) zu finden.

**Team**

* Stefan Kasberger: Projekt-Koordination
* Christopher Kittel: Deployment
* Flooh Perlot: Frontend-Visualisierungen
* Harald Reisinger: Frontend-Visualisierungen
* Tobias Schönberg: Django-Backend
* Michael Goldbeck: Story, Styling
* Valentin Klammer: Frontend-Visualisierungen

## Dokumentieren

### Daten 

siehe [DATA.md](https://github.com/OKFNat/offenewahlen-api/blob/master/DATA.md).

[Zeichnung](https://docs.google.com/drawings/d/13S5hheqQA5j5QTpuYwxhRAa7dUibvnCvPQbPAQbITtA/edit) zu Datenbank-Modell.

## Ressourcen

die meisten Ressourcen findest du in der [README.md](https://github.com/OKFNat/offenewahlen-api).

Weitere Ressourcen:
* [BMI - Nationalratswahlen](http://www.bmi.gv.at/cms/BMI_wahlen/nationalrat/kandidatur.aspx)
* [Wikipedia: Liste der politischen Parteien in Österreich](https://de.wikipedia.org/wiki/Liste_der_politischen_Parteien_in_%C3%96sterreich)
