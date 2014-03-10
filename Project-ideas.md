Note: you are welcome to email the mentors of the projects for more information, but please add in cc the full list of mentors and do not send distinct emails to each of them. 

## Coding
* [Read later app](#wiki-read-later-app-similar-to-pocketinstapaper)
* [Reference Management App](#wiki-reference-management-app-similar-to-zotero)
* [ownCloud as backend for web apps](#wiki-owncloud-as-backend-for-web-apps)
* [Music app: playlist functionality](#wiki-music-app-playlist-functionality)
* [Camera Backup Mobile App](#wiki-camera-backup-mobile-app)
* [Calendar app in angularJS](#wiki-calendar-app-in-angularjs)
* [Database Migration App/Script](#wiki-database-migration-appscript)

## Design

## Documentation

# Read later app (similar to [Pocket](http://getpocket.com)/[Instapaper](http://instapaper.com))

* **Brief description:** A combination of web and mobile apps which allow people to save websites and articles for later and to read offline. This should integrate with the already existing Bookmarks app, or supersede it. Also it should use the same API as the already existing open source [Wallabag](https://github.com/wallabag/wallabag/) – then we can also use their already existing Android app and browser extensions.

* **Expected results:** Modification of the Bookmarks app to also save and be able to view the content of webpages. Expose the same [API as Wallabag](https://github.com/wallabag/wallabag/issues/414) so that their apps can be reused.

* **Knowledge prerequisite:** Javascript, AngularJS, databases, APIs

* **Difficulty:** medium

* **Mentors:** [Jan-Christoph Borchardt (@jancborchardt, design)](http://github.com/jancborchardt), [Alessandro Cosentino (@cosenal)](http://github.com/cosenal)



# Reference Management App (similar to [Zotero](https://www.zotero.org/))

* **Brief description:** [Reference management software](https://en.wikipedia.org/wiki/Reference_management_software) helps researchers to keep their personal libraries organized.
One of the most used reference manager is [Zotero](https://www.zotero.org/).
Whereas it is already possible to keep the files stored by Zotero synced through ownCloud via webDAV, the sync of meta-data requires an Zotero server.
The ownCloud reference app will help the users to collect, handle and sync metadata of papers that are uploaded to ownCloud storage. For details see [this page](https://www.zotero.org/support/sync) the Zotero and [this discussion](https://mail.kde.org/pipermail/owncloud/2012-April/002838.html) on the ownCloud mailing list.

* **Expected results:** The project consists of implementing an ownCloud app to store metadata from research articles and, if time permits, a browser (Firefox/Chrome) plugin that interfaces the app.

* **Future development:** Interfacing this app with other existing reference manager (both desktop and mobile)

* **Knowledge prerequisite:** _minimal_: PHP and Javascript, _preferred_: AngularJS
it's definitely a plus if the student has experience with reference management software.

* **Difficulty:** medium

* **Mentors:** [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), others?



# ownCloud as backend for web apps

* **Brief description:** An [unhosted web app](https://unhosted.org/) is an application that runs entirely in the browser. Since unhosted web apps do not have a database or storage server of their own, they rely on the user to connect their own per-user storage at runtime. Also when an application does have a server, it can be more efficient to let the client-side code communicate directly with an API, instead of letting all traffic go via the application server as an extra hop. The idea of this GSoC project is to 1) add CORS headers to the API, 2) add support for the implicit-grant flow to ownCloud's OAuth dialog, and 3) publish a small javascript library that makes it easy to use the ownCloud API in an unhosted web app.
To get an idea of what this would look like, check out the JavaScript libraries provided by for instance [GoogleDrive](https://developers.google.com/api-client-library/javascript/) or [Dropbox](https://tech.dropbox.com/2012/08/some-love-for-javascript-applications-2/).

* **Expected results:** Support for cross-origin API access in ownCloud, a small JavaScript library, and some documentation, aimed at html5 app developers, describing how to use it. With this, it will be possible to "log in" to a website with your ownCloud instance as your personal data storage, and all user data on this website will come from, and be saved to, your ownCloud account.

* **Knowledge prerequisite:** JavaScript, PHP, basic understanding of HTTP debugging (browser developer tools as well as WireShark or similar), capacity to understand the complex request flows of both CORS and OAuth.

* **Difficulty:** medium/difficult

* **Mentors:** [@michielbdejong](https://github.com/michielbdejong), [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt/)

# Music app: playlist functionality

* **Brief description:** The [Music app](https://github.com/owncloud/music) currently just displays your whole music collection. It would be useful to organize this into playlists.

* **Expected results:** Management of playlist inside the Music app. The playlists should be displayed in a sidebar. Playlists consist of songs and need to have a list-like layout (similar to the Files app).

* **Knowledge prerequisite:** PHP, JavaScript, Useful: AngularJS

* **Difficulty:** medium

* **Mentors:** [Morris Jobke (@MorrisJobke)](https://github.com/MorrisJobke), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt)



# Camera Backup Mobile App

* **Brief description:** The aim of the project is to create a Firefox OS app that automatically uploads pictures and video taken by a Firefox OS device to ownCloud using the protocol WebDAV. This would be similar to the »Instant upload« feature on the Android ownCloud app.
The [Bitcasa Camera Backup app](https://marketplace.firefox.com/app/bitcasa-1) does a similar thing, but it's not open-source and it only allows to upload to the Bitcasa cloud. But it showcases how the automatic upload could work.

* **Expected results:** Enable people with a Firefox OS device to instantly upload their taken pictures. This should be fully automatic after the initial connection to the ownCloud server.
Note: the student doesn't need to own a Firefox OS device. Everything can be implemented by using the [Firefox OS simulator plug-in](https://addons.mozilla.org/en-US/firefox/addon/firefox-os-simulator/)

* **Knowledge prerequisite:** We don't require familiarity with Firefox OS or any other mobile platform, but the students needs to have a good knowledge of Javascript and ideally of some JS MVC framework like AngularJS.

* **Skill level:** medium-difficult

* **Mentors:** [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), [Jan-Christoph Borchardt (@jancborchardt)](http://github.com/jancborchardt)

# Calendar app in angularJS

* **Brief description**: The ownCloud [Calendar app](https://github.com/owncloud/calendar) is one of the most used apps we have. We need to rewrite the calendar app in angularJS in order to achieve a much better extensibility and maintainability. Combined with the JSON API, it will provide an rich and full-featured easy-to-use interface for our users.

* **Expected results**: 
  * rewrite calendar webinterface in angularJS (for events as well as calendars itself)
  * use JSON REST API
  * make things like attendees, reminders, timezone, etc. available for editing in the webinterface
  * better handling of recurring events (make it possible to edit only one of a series of events)

* **Knowledge Prerequisite**: PHP on server side and AngularJS on client side

* **Skill level:** medium

* **Mentors**: [Georg Ehrke (@georgehrke)](https://github.com/georgehrke), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt)

# Database Migration App/Script

* **Brief description**: People often start with the easiest database backend for ownCloud to evaluate if ownCloud in general fits their needs. Later, when they used ownCloud a bit, it would be good if it was easy to migrate to another database which better scales, for example from SQLite to MySQL/MariaDB. This project is about providing a convenient and secure way to migrate for administrators.

* **Expected results**: There should be a way to automatically migrate an existing ownCloud database to one of the other database types supported by ownCloud. There should be a suitable way to provide the needed information such as database names, passwords and such. Furthermore, before the program starts to modify anything, it should check that no existing data is deleted. It should do an automatic migration and after that is finished, the database should be verified if everything is fine. It would be nice to migrate from each of the ownCloud database types to each other, but a good start would already be to migrate from SQLite to MySQL and Postgres. In the best case, this is realised as ownCloud app, but a commandline script would also be feasible.

* **Knowledge Prerequisite**: Databases, a suitable script language or ownCloud App programming.

* **Mentors**: [Klaas Freitag (@dragotin)](http://github.com/dragotin), others?

