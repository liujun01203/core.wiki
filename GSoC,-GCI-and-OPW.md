GSoC = [Google Summer of Code](https://developers.google.com/open-source/soc/), GCI = [Google Code-In](https://developers.google.com/open-source/gci/), OPW = [Outreach Program for Women](http://gnome.org/opw/)

Why this page? Read [this](http://en.flossmanuals.net/GSoCMentoring/making-your-ideas-page/).

# Useful links
* [Contribution guidelines](http://owncloud.org/contribute/)
* Junior Jobs: [core](https://github.com/owncloud/core/issues?labels=Junior+Job&page=1&state=open), [news app](https://github.com/owncloud/news/issues?labels=Junior+Job&page=1&state=open),
[calendar](https://github.com/owncloud/calendar/issues?labels=Junior+Job&page=1&state=open), ...

# Project ideas

If you are a student interested in any of the ideas below, please contact the mentor assigned to the idea.
If there is no mentor assigned, or you have a generic question, please send an email to the mailing list (user@owncloud.org) or pop by our IRC channel (#owncloud-dev on Freenode).

## GSoC 

Note: The scope of GSoC projects is limited to *coding*.

### Title_of_the_project here ###

* Brief description:
* Expected results: 
* Knowledge Prerequisite:
* Mentors:
* Skill level: (easy | medium | difficult) -- difficult tasks may be split among two or more students

### A library for accessing ownCloud's API from (unhosted) JavaScript applications ###

* Brief description: An [unhosted web app](https://unhosted.org/) is an application that runs entirely in the browser. Since unhosted web apps do not have a database or storage server of their own, they rely on the user to connect their own per-user storage at runtime. Also when an application does have a server, it can be more efficient to let the client-side code communicate directly with an API, instead of letting all traffic go via the application server as an extra hop. The idea of this GSoC project is to 1) add CORS headers to the API, 2) add support for the implicit-grant flow to ownCloud's OAuth dialog, and 3) publish a small javascript library that makes it easy to use the ownCloud API in an unhosted web app.

To get an idea of what this would look like, check out the JavaScript libraries provided by for instance [GoogleDrive](https://developers.google.com/api-client-library/javascript/) or [Dropbox](https://tech.dropbox.com/2012/08/some-love-for-javascript-applications-2/).

* Expected results: Support for cross-origin API access in ownCloud, a small JavaScript library, and some documentation, aimed at html5 app developers, describing how to use it. With this, it will be possible to "log in" to a website with your ownCloud instance as your personal data storage, and all user data on this website will come from, and be saved to, your ownCloud account.

* Knowledge Prerequisite: JavaScript, PHP, basic understanding of HTTP debugging (browser developer tools as well as WireShark or similar), capacity to understand the complex request flows of both CORS and OAuth.

* Mentors: [@michielbdejong](https://github.com/michielbdejong), [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt/)

* Skill level: medium/difficult

### Reference Management App (Zotero-like) ###

* Brief description: [Reference management software](https://en.wikipedia.org/wiki/Reference_management_software) helps researchers to keep their personal libraries organized.
One of the most used reference manager is [Zotero](https://www.zotero.org/).
Whereas it is already possible to keep the files stored by Zotero synced through ownCloud via webDAV, the sync of meta-data requires an Zotero server.
The ownCloud reference app will help the users to collect, handle and sync metadata of papers that are uploaded to ownCloud storage.

For details see [this page](https://www.zotero.org/support/sync) the Zotero and [this discussion](https://mail.kde.org/pipermail/owncloud/2012-April/002838.html) on the ownCloud mailing list.

* Expected results: The project consists of implementing an ownCloud app to store metadata from research articles and, if time permits, a browser (Firefox/Chrome) plugin that interfaces the app.

* Future development: Interfacing this app with other existing reference manager (both desktop and mobile)

* Knowledge Prerequisite: _minimal_: PHP and Javascript, _preferred_: AngularJS
it's definitely a plus if the student has experience with reference management software.

* Mentors: [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), others?
* Skill level: medium

### Task app ###

* Brief description: The app shall allow management of tasks and task lists. Task lists and tasks are to be synchronized via CalDAV. Basic ideas are written together on the github repo: https://github.com/owncloud/tasks/issues - the code in the is more or less playground and to be wiped out.
 
* Expected results: The Tasks app on the ownCloud app store at http://apps.owncloud.com :wink:
The user shall have the capability to create new task lists and create new tasks within these lists.
On the server side implementation a task list should be implemented as a Calendar which will allow synchronization via CalDAV. Sharing of task lists would be awesome - but most probably out of scope for the
GSoC project.

* Knowledge Prerequisite: PHP on server side and AngularJS on client side 

* Mentors: [Thomas Müller (@DeepDiver1975)](http://github.com/DeepDiver1975), [Jan-Christoph Borchardt (@jancborchardt, design)](http://github.com/jancborchardt)

* Skill level: medium

### Mail app ###

* Brief description: The ownCloud mail app shall be an IMAP client supporting multiple accounts. We have a rudimentary starting point here https://github.com/owncloud/mail 

Due to the amount of work it would be great to have two students on this: one on the server and another one on the client side if possible.

* Expected results: The mail app on the ownCloud app store at http://apps.owncloud.com :wink:
On the server side the interaction with the imap servers will be handled using the Horde IMAP client(http://dev.horde.org/imap_client/). We have enough knowledge about this library to give a smooth starting point to the student. 
We will establish some REST interfaces to access the IMAP accounts which can then be consumed by the client side.
Within the scope of this GSoC project a basic functionality to manage multiple accounts shall be delivered together with browsing the IMAP folders, displaying the mails and basic interaction with ownCloud core like:
 - add email to existing contact
 - get contact information for an email (avatar, full name ...) 
 - save attachments to the file storage

On composing of an email message the integration with ownCloud should be like:
 - read email addresses from the contacts app
 - generate a public link for sharing a file/folder and inject this information into the body

Out of scope will be:
 - threaded mail view
 - html messages (reading and composing)
 - calendar integration

* Knowledge Prerequisite: PHP on server side and AngularJS on client side 

* Mentors: @DeepDiver1975, @Raydiation, [Jan-Christoph Borchardt (@jancborchardt, design)](http://github.com/jancborchardt)

* Skill level: difficult

### Music app: add external sources ###

* Brief description: The [Music app](https://github.com/owncloud/music) allows the user to play audio files stored in his ownCloud account. Nowadays there are more sources for music than just your local files. The idea is to include those external sources (YouTube, Soundcloud, Jamendo, Spotify, Rdio, TuneUp, LastFM, ...) into the Music app in order to be able to play artists and songs coming from these external sources. Like http://youtify.com where you can make a playlist of youtube videos right from a search.

* Expected results: Integration of external music providers. Seamlessly so searching through the music app also searches through these providers. Ideally it should be possible to also add individual songs to playlists which include songs on the ownCloud. (See also the task about playlists)

* Knowledge Prerequisite: PHP, JavaScript, Useful: AngularJS

* Mentors: [Morris Jobke (@kabum)](https://github.com/kabum)

* Skill level: medium

### Music app: playlist functionality ###

* Brief description: The [Music app](https://github.com/owncloud/music) currently just displays your whole music collection. It would be useful to organize this into playlists. 

* Expected results: Management of playlist inside the Music app. The playlists should be displayed in a sidebar. Playlists consist of songs and need to have a list-like layout (similar to the Files app).

* Knowledge Prerequisite: PHP, JavaScript, Useful: AngularJS

* Mentors: [Morris Jobke (@kabum)](https://github.com/kabum), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt)

* Skill level: medium

### Acceptance tests ###

* Brief description: The [acceptance test suite](https://github.com/owncloud/acceptance-testing) which tests the ownCloud UI is currently very slim. To improve quality and prevent regressions, the acceptance test suite is to be extended to cover the following features:

  * Sharing
  * Trashbin
  * Calendar
  * Contacts
  * Admin interface
  * User management
  * Profile interface

* Expected results: Full coverage of the most important core use cases

* Knowledge Prerequisite: Basic Ruby. [Capybara](https://github.com/jnicklas/capybara), [Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin) and [Cucumber](https://github.com/cucumber/cucumber/wiki) would also be nice but are not required, they are easy to learn and your mentor will support you if you have problems.

* Mentors: @Raydiation

* Skill level: difficult

### Rewrite Calendar app in angularJS ###

* Brief description: The ownCloud calendar app is one of the most used apps we have. We need support there. https://github.com/owncloud/calendar

* Expected results: 
  * rewrite calendar webinterface in angularJS (for events as well as calendars itself)
  * use JSON REST API
  * make things like attendees, reminders, timezone, etc. available for editing in the webinterface
  * better handling of recurring events (make it possible to edit only one of a series of events)

* Knowledge Prerequisite: PHP on server side and AngularJS on client side

* Mentors: [Georg Ehrke (@georgehrke)](https://github.com/georgehrke), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt)


### Collaborative editing of spreadsheets ###

* Brief description: OC6 introduced collaborative editing of ODF text documents. Spreadsheet support has been requested as well by users. Maybe we can join forces on this project with the guys of http://webodf.org/ or http://phpoffice.github.io (https://github.com/PHPOffice/PHPExcel)

* Expected results: 

* Knowledge Prerequisite: JavaScript, PHP

* Mentors: @kossebau


### Mobile style for core app frontend

* Brief description: The ownCloud web interface currently is targeted for desktop use. While it is also quite usable on tablets, it definitely is not on smartphones. We need to improve that so people can use the ownCloud web interface even when they don’t have the mobile app – or when they are on a smartphone system without ownCloud app. This should be realized using CSS media queries which adapt to the screen size. Also see the issue: https://github.com/owncloud/core/issues/176

* Expected results: The ownCloud web interface should be usable on mobile devices such as smartphones and tablets. Ideally this includes the core app styles so that apps such as Contacts, News and more are readily usable as well.

* Knowledge Prerequisite: CSS media queries, responsive design, JavaScript, HTML

* Mentors: [Jan-Christoph Borchardt (@jancborchardt, design)](http://github.com/jancborchardt), [Bernhard Posselt (@Raydiation)](http://github.com/Raydiation)

* Skill level: medium



### Database Migration App/Script ###

* Brief description: People often start with the easiest database backend for ownCloud to evaluate if ownCloud in general fits their needs. Later, when they used ownCloud a bit, it would be good if it was easy to migrate to another database which better scales, for example from SQLite to MySQL/MariaDB. This project is about providing a convenient and secure way to migrate for administrators.

* Expected results: There should be a way to automatically migrate an existing ownCloud database to one of the other database types supported by ownCloud. There should be a suitable way to provide the needed information such as database names, passwords and such. Furthermore, before the program starts to modify anything, it should check that no existing data is deleted. It should do an automatic migration and after that is finished, the database should be verified if everything is fine. It would be nice to migrate from each of the ownCloud database types to each other, but a good start would already be to migrate from SQLite to MySQL and Postgres. In the best case, this is realised as ownCloud app, but a commandline script would also be feasible.

* Knowledge Prerequisite: Databases, a suitable script language or ownCloud App programming.

* Mentors: [Klaas Freitag (@dragotin)](http://github.com/dragotin), others?


### Read later app (similar to Pocket / Instapaper / Readability), collaboration with [Wallabag](http://www.wallabag.org/)

A combination of web and mobile apps which allow people to save websites and articles for later and to read offline. This should integrate with the already existing Bookmarks app, or supersede it. Also it should use the same API as the already existing open source [Wallabag](https://github.com/wallabag/wallabag/) – then we can also use their already existing Android app and browser extensions.

* Expected results: Modification of the Bookmarks app to also save and be able to view the content of webpages. Expose the same [API as Wallabag](https://github.com/wallabag/wallabag/issues/414) so that their apps can be reused.

* Knowledge Prerequisite: Javascript, AngularJS, databases

* Mentors: [Jan-Christoph Borchardt (@jancborchardt, design)](http://github.com/jancborchardt), [Alessandro Cosentino (@cosenal)](http://github.com/cosenal)

### Integrate CalDAV scheduling into SabreDAV ###

* Brief description: SabreDAV is an important component for owncloud. It supplies 
  CardDAV, CalDAV and WebDAV for Addressbook, Calendar and File syncing respectively.
  An extension of CalDAV [rfc6638](http://tools.ietf.org/html/rfc6638) is not _yet_ a part of SabreDAV.
  Integrating this will greatly improve the user experience, especially in relation to creating events 
  with attendees.
* Expected results: rfc6638 should be fully implemented, and as a result events with attendees will work as
  expected. Invitation emails should automatically be sent out. Event organizers get native updates about
  everybody's attendance status.
* Knowledge Prerequisite: Strong PHP or Java background. Understands HTTP well. Strong reading comprehension (rfc's are elaborate and plentiful).
* Mentors [Evert Pot](http://github.com/evert).

### Write a better DAV client for PHP ###

* Brief description: The DAV client for SabreDAV is very simplistic. We'd like to build the ultimate DAV client for PHP, with an easy to use API for Cal-, Card- and WebDAV and related standards. The focus for a project like this is on a convenient API. Some work has started here: <https://github.com/fruux/sabre-davclient>
* Expected results: A great library for interacting with any DAV server.
* Knowledge Prerequisite: Decent PHP background. Understands HTTP well.
* Mentors [Evert Pot](http://github.com/evert).

### Camera Backup Mobile App ###

* Brief description:
The aim of the project is to create a Firefox OS app that automatically uploads pictures and video taken by a Firefox OS device to ownCloud using the protocol WebDAV. This would be similar to the »Instant upload« feature on the Android ownCloud app.

The [Bitcasa Camera Backup app](https://marketplace.firefox.com/app/bitcasa-1) does a similar thing, but it's not open-source and it only allows to upload to the Bitcasa cloud. But it showcases how the automatic upload could work.

* Expected results: Enable people with a Firefox OS device to instantly upload their taken pictures. This should be fully automatic after the initial connection to the ownCloud server.

Note: the student doesn't need to own a Firefox OS device. Everything can be implemented by using the [Firefox OS simulator plug-in](https://addons.mozilla.org/en-US/firefox/addon/firefox-os-simulator/)

* Knowledge Prerequisite: We don't require familiarity with Firefox OS or any other mobile platform, but the students needs to have a good knowledge of Javascript and ideally of some JS MVC framework like AngularJS.

* Mentors: [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), [Jan-Christoph Borchardt (@jancborchardt)](http://github.com/jancborchardt)

*Skill level: easy

### User registration app ###

* Brief description: User registration. New user will be able to sign up, verify his/her email address, enter account credentials and information by himself/herself. Then the new account will be created by the system.

Based on https://github.com/Takuto88/owncloud-app-invite , which is an invitation app. Reuse its structure and partial code to achieve registration feature.

Registration flow:
- new user enters his/her email
- sends verification link to that email address (to verify that it is valid)
- new user clicks on link, sets up display name, password, etc
- ownCloud creates new account

Additional features that can be added:
- user must enter email address with specific domain in order to receive verification link
- admin panel to view/approve/deny registration requests


* Expected results: Enable new users to create account by themselves, without having to be added manually by admins.
* Knowledge Prerequisite: PHP

* Mentors: @DeepDiver1975

* Skill level: easy

***
(collaboration with other FOSS organizations)


### [KDE] Akonadi ownCloud RSS resource ###

* Brief description: http://techbase.kde.org/Projects/PIM/Akregator_port
[Frank is not willing to mentor this year, let's propose this next year]

* Expected results: 

* Knowledge Prerequisite: C++, Qt

* Mentors: Alessandro Cosentino, Frank Osterfeld 

### [KDE] Akonadi ownCloud notes sync resource ###

* Brief description: The ownCloud Notes application provides an API which has been used in several stand alone notes applications for Android and Sailfish OS. However, there seems to be no desktop integration (KDE Plasma Workspaces or otherwise) with ownCloud Notes. Developing an akonadi / ownCloud notes synchronization resource will immediately provide desktop/tablet integration for the notes app via applications used in KDE Plasma Workspaces including KJots and KNotes. A side benefit of such a resource is mobile device notes synchronization via akonadi/syncevolution.

* Expected results: Be able to sync ownCloud Notes app with akonadi / KJots

* Knowledge Prerequisite: C++, Qt

* Mentors: 


## OPW

Projects are *not* limited to coding, but include user experience design, graphic design, documentation, web development, marketing, translation, etc. .

### Update developer documentation ###

* Brief description: The current [app documentation](http://doc.owncloud.org/server/5.0/developer_manual/app/index.html) is not not up to date for ownCloud 6.0 yet. Since the App Framework has been merged into 6.0 it needs to be updated to include the newest namespace and naming changes. It would also be nice if the documentation could be improved in terms of size and readability so it's even easier to understand and get started. Feedback and other improvements in general are also appreciated.

* Expected results: Up to date app development documentation

* Knowledge Prerequisite: PHP, everything regarding app developement will be taught by the mentor, work will be done in tight collaboration

* Mentors: @Raydiation

## GCI

# Past Projects

## GSoC 

### 2013 (openSUSE)
* [Morris Jobke](http://kabum.github.io/)
  * [Media app replacement - introduce a RESTful API for music.](https://google-melange.appspot.com/gsoc/proposal/review/google/gsoc2013/kabum/9001)
  * Mentor: [Jörn Friedrich Dreyer](http://www.butonic.de/)
* [Raghu Nayyar](http://raghunayyar.com)
  * [Improving the User Interface for the Files and User Management modules in ownCloud.](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/raghunayyar/1)
  * Mentor: [Jan-Christoph Borchardt](http://jancborchardt.net)

### 2012 (KDE)
* [Alessandro Cosentino](http://algorithmsforthekitchen.com/)
  * [A feed aggregator for ownCloud.](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2012/cosenal/1)
  * Mentors: Jakob Sack (ownCloud), Frank Osterfeld (KDE)

### 2011 (KDE)
* [Michael Gapczynski](http://gapinthecloud.com/)
  * [ownCloud Sharing.](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2011/mtgap/3001)
  * Mentor: Robin Appelman

## GCI