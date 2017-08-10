Willkommen zum Wiki zu offenewahlen-nrw17 - einer Web-Visualisierung für die Ergebnisse der Nationalratswahl 2017 am 15. Oktober.

**[http://nrw17.offenewahlen.at](http://nrw17.offenewahlen.at)**

![Offene Wahlen](https://github.com/OKFNat/offenewahlen-at/blob/master/images/logos/ow-at.png)

## Ziel

Da wir Zugang zu den Ergebnis-Daten des BMI bei der Nationalratswahl am 15. Oktober ab 17 Uhr versprochen bekommen haben, wollen wir die Daten nutzen und datenjournalistisch im Web eine interessante Geschichte aufbereiten. Technisch wird dazu eine Django-App mit postgresql-Datenbank auf Heroku aufgesetzt, die Visualisierungen am Frontend werden mit D3.js erzeugt. Wichtig ist dabei natürlich der Open-Aspekt: Die App ist Open-Source ([MIT Lizenz](https://opensource.org/licenses/MIT)), soll kontinuierlich verbessert werden und in Zukunft die Ausgangsbasis für diverse Analysen und Visualisierungen zu den kommenden Wahlen dienen.

## Inhalt

- [1. Daten importieren](https://github.com/OKFNat/offenewahlen-nrw17/wiki/1.-Daten-importieren)
- [2. Daten ausliefern](https://github.com/OKFNat/offenewahlen-nrw17/wiki/2.-Daten-ausliefern)
- [3. Daten visualisieren](https://github.com/OKFNat/offenewahlen-nrw17/wiki/3.-Daten-visualisieren)
- [4. Qualitätssicherung](https://github.com/OKFNat/offenewahlen-nrw17/wiki/4.-Qualit%C3%A4tssicherung)
- [5. App launchen](https://github.com/OKFNat/offenewahlen-nrw17/wiki/5.-App-launchen)
- [Dokumentieren](https://github.com/OKFNat/offenewahlen-nrw17/wiki/Dokumentieren)
- [Projekt Management](https://github.com/OKFNat/offenewahlen-nrw17/wiki/Projekt-Management)

## Mitmachen

Wir suchen vor allem **Frontend-Developer (UX/UI)**, **Django-EntwicklerInnen** und **D3.js Coder**, aber auch Menschen die gerne **Kommunikation** machen. Wenn du dich angesprochen fühlst und das Projekt gerne ehrenamtlich unterstützen mächtest, melde dich ganz einfach [hier](http://offenewahlen.at/kontakt). Wir freuen uns über jeden noch so kleinen Beitrag. Folgend ein paar Tätigkeiten wie man sich einbringen kann:
- **Fehler melden**: Erstelle einfach ein [Issue](https://github.com/OKFNat/offenewahlen-nrw17/issues/new).
- **Fehler beheben**: Schliesse eines der [Issue](https://github.com/OKFNat/offenewahlen-nrw17/issues).
- **Web-Design / Grafik**: bei der Daten-Visualisierungen mithelfen, grafische Elemente gestalten oder sich bei Design und Layout einbringen.
- **Web-Entwicklung, UX/UI**: alles was mit klassicher Website-Entwicklung zu tun hat. Frontend UX/UI, HTML5/CSS3, JavaScript, jQuery, Bootstrap, etc.
- **Django EntwicklerIn**: Django-Features implementieren, Datenbank-Abfragen schreiben, Datenimport-Scripts entwickeln,
- **Wahlen**: die Story zur Visualisierung mit entwickeln, spannende Fragestellungen ausarbeiten, Dokumentation helfen, Expertise einbringen.
- **Übersetzungen**: wir wollen die App in möglichst vielen österr. Minderheitensprachen zur verfügung stellen.
- **Dokumentation**: verbessern, übersetzen (zB Englisch), 
- **[Newsletter](http://offenewahlen.at/newsletter)** abonnieren
- **Funding**: Wir suchen nach passenden Funding-Möglichkeiten, um das Projekt kontinuierlich weiter wachsen zu lassen und zu verbessern.
- **[Spenden](http://offenewahlen.at/spenden)**: Du kannst uns auch finanziell unterstützen, indem du eine kleine Spende da lässt. Das Geld wird Projekt-bezogen verwendet und dient zum Verbessern der verschiedenen Aktivitäten von Offene Wahlen Österreich - von der #NRW17-App über den Datenstandard bis hin zum Abhalten von Coding-Workshops.

## Kommunikation + Projekt-Abwicklung

- **GitHub Wiki**: zentrale Wissensplattform rund um die Visualisierung zur NRW17
- GitHub [Issues](https://github.com/OKFNat/offenewahlen-nrw17/issues): Tracken von Bugs und organisieren von Tasks.
- Slack Channel: Kommunizieren. Bitte melden, wenn du zum Channel eingeladen werden möchtest ([Kontakt](http://offenewahlen.at/kontakt)).

## Team

- Stefan Kasberger: Django-Backend, PM, Frontend UX/UI, Comms
- Christopher Kittel: kümmert sich um Deployment auf Heroku
- Flooh Perlot: Frontend
- Harald Reisinger: Frontend
- Tobias Schönberg: vor allem Django-Backend

## Ressourcen

- [Materialien](https://github.com/OKFNat/offenewahlen-at): Logos, etc.
- [Wiki](https://github.com/OKFNat/offenewahlen-at/wiki): von Wahlrecht über Wahlforschung bis hin zu Open Data
- [Website](http://offenewahlen.at/)
- [BMI - Nationalratswahlen](http://www.bmi.gv.at/cms/BMI_wahlen/nationalrat/kandidatur.aspx)
- [Wikipedia: Liste der politischen Parteien in Österreich](https://de.wikipedia.org/wiki/Liste_der_politischen_Parteien_in_%C3%96sterreich)

## Die Nationalratswahl 2017

Die Nationalratswahl 2017 findet am 15. Oktober statt. Nach den Beanstandungen des VGH, werden dieses Mal die Ergebnisse allen Medien und einzelnen ausgewählten Akteuren zum ersten Mal erst ab 17 Uhr zur Verfügung gestellt. Wir sind mit dabei.

Es ist mit 10+ Parteien zu rechnen, welche die KandidatInnen für die 183 Nationalrats-Sitze aussenden.

**Termine / Fristen**
- 25.07. Sammeln der Unterstützungserklärungen bis 18. August
- 18.08. Letzter Termin Landeswahlvorschläge
- 28.08. Letzter Termin Bundeswahlvorschläge
- 11.10. Letzter Termin Wahlkarten-Anträge schriftlich
- 13.10. Letzter Termin Wahlkarten-Anträge persönlich
- 15.10. Wahltag
- 16.10. Auszählung der Briefwahl
- 16-10. Auszählung Wahlkarten aus aus fremden Wahlkreisen - endgültiges Wahlergebnis
- 14.11. Letzer Termin Konstitutierung des Nationalrates

## Plan

**Projekt-Plan**
* [x] Warte-Seite online stellen
* [ ] Menschen einladen: DesignerIn, Django-EntwicklerInnen, DatenjournalistInnen, Wahl-Nerds, Studierende, uvm. auf Mailingliste, Newsletter, Social Media, etc. einladen.
* [ ] Datenimport Setup Basis-Daten
* [ ] NRW13 Wahl importieren
* [ ] Datenimport BMI: TXT und XML
* [ ] Datenauslieferung an Client (JSON)
* [ ] Story und Design für Frontend überlegen
* [ ] Visualisierung für Frontend entwickeln
* [ ] Launch-Ablauf ausarbeiten und Setup aufsetzen: Stats, Viz, Computing und Waiting Screens
* [ ] Test-Wahl durchführen: intern und BMI 
* [ ] Dokumentation abschliessen
* [ ] Nationalratswahl 2017 am 15. Oktober 2017

Die konkreten Aktivitäten um den Plan umzusetzen sind als [Issues](https://github.com/OKFNat/offenewahlen-nrw17/issues) zu finden.
