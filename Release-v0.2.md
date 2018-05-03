Name: woeber

Proximate release date: 2018

## To prepare

* is there a pre-release tag ( -> alpha) right?
* work out [announcement procedure](https://github.com/OKFNat/offenewahlen-api/wiki/4.-Releases#procedure)
* define naming convention of release
* setup social norms
  * create and communicate code of conduct
  * communicate code review
* define [testing workflow](https://github.com/OKFNat/offenewahlen-api/wiki/1.-Application#testing)
* write ANNOUNCEMENT-v0.2.md
* define url structure of wikis and link from the repos to the proper pages.
* [project](https://github.com/OKFNat/offenewahlen-at/wiki/Releases#api-v02)
* [website](https://github.com/OKFNat/offenewahlen-website/wiki/Releases#api-v02)

## Release

### New Features

* develop data pipeline and model: sketches of data processing, define relations and attributes, document datamodel and pipeline, 
  * define unique IDs for entities: e. g. e000001 for first election. fixed char-length, fixed prefix for all relevant entities: elections, candidates, lists, Wahlsprengel, Wahlkreis, district, municipality, state, party, 
  * Die Einträge in PollingStation() auch einer oder mehreren Wahlen zuordnen. So sollten die zur jeweiligen Wahl gültigen räumlichen Einheiten erhalten und rückwirkend genutzt werden können. Im Idealfall sollte man auch die Geometrie so versionieren. [#176](https://github.com/OKFNat/offenewahlen-api/issues/176)
* write ORM model from data model
* create rudimentary homepage
  * content: open data and open source, owner, logo, title, 
  * link: github repo, 
  * newsletter form
  * impressum
  * data protection declaration
* developer guidelines (Status should always reflect reality. It's better when the software is more stable then expected than the other way around)
  * pointers to forums for interaction with other developers.
  * write bug reporting instructions
  * write instructions on how to contribute patches
  * list and document comitters and administrators (GitHub)
  * some indicators for how development is normally done and how decisions are made
  * pointer to interaction/communication: slack, ML, etc.
  * progress of software: gap between reality and goal
  * state the maturity of the project: how active is the maintanance, how often are releases happening, how is the handling of bugs, 
  * state relevant information: 
    * time-near goals and needs (e. g. look for certain qualified persons)
    * history of past releases with feature-list and link to release announcements
    * roadmap of past (date happened) and future (date expected) events. 
    * counter for issues, forks, releases, own indicators)
    * comm channels: Twitter, Blog, Hashtag, Mailinglist/Forum Aktivität, Bug Tracker Aktivität, formale und non-formale Aktivitäten (Social Status).
  * is there an active community? if yes, where to find.
  * tell how development is done and decisions are made.
  * tell clearly, how much technical expertise is expected from ??
  * describe clearly and thouroughly how to set up the software and how to run some diagnostic test if the installation worked and the software runs properly. Do this right on top.
  * give a tutorial style example of how to do a common task
  * tell clearly, how much technical expertise is expected from her/him
  * research: 
    * [LibreOffice Development](https://wiki.documentfoundation.org/Development)
    * [Subversion Community Guide](https://subversion.apache.org/docs/community-guide/)
    * Apache Software Foundation [governance documents](https://www.apache.org/foundation/how-it-works.html) and [voting](https://www.apache.org/foundation/voting.html).
* add piwik http://piwikapi.readthedocs.io/en/latest/index.html
* get Zenodo DOI and add badge
* add FAQ: FAQ.md?
* add [Imposter Syndrom Disclaimer](https://github.com/adriennefriend/imposter-syndrome-disclaimer)
* create list with municipal id's, which are not municipalities [#175](Liste mit Gemeindekennzahlen die keine Gemeinden sind sammeln)
* add documentation with sphinx
* update testing pipeline: travis, coverage, coveralls.io

### Improvements

* re-factor existing code: remove functionalities not necessary; add documentation to classes.
* update README.md
* update app design: backend, frontend, database, application server, file server. Define functionalities, limitations, relations and requirements. Document outcome (Drawing, Text -> Wiki)
* upgrade python packages to latest releases. update requirements.txt.
* properly license the repo and documentation [How to license a repo in GitHub](https://help.github.com/articles/licensing-a-repository/)
* README.md: describe how to set up the software.
* label documentation areas which are incomplete
* add [license badges](https://gist.github.com/lukas-h/2a5d00690736b4c3a7ba): Software, Content, etc.
* list features in README.md
* list requirements in README.md
* add contribute section: link to other places -> in README.md
* add Mission Statement: work out, share on website + repo; concrete, limited, short, online. Transform you vision into a public one. Decide what the project is really about - that is, decide its limitations, what it won't do as well as what it will. -> README.md or new file?
