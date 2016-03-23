Check the [offical GSoC](https://summerofcode.withgoogle.com/) page for general information such as schedule and requirement to participate in the program.

## Tips
We will prefer students who have shown to have the skills needed to contribute to ownCloud. That means - if you've successfully managed to do a junior job, bugfix or other minor change to ownCloud and have gone through the process of integrating this at least once, we will know you've got a development setup and are capable of working with our process. We thus suggest to get started at https://owncloud.org/contribute/

## Project Ideas
Here is a list of projects we suggest (GSoC projects are restricted to coding): 

[**Ideas list for 2016**](https://github.com/owncloud/core/wiki/Google-Summer-of-Code#2016--current) (or you can pick a project from the list of [**ideas from previous years**](Project-ideas#wiki-coding))

**__However, students are encouraged to come up with their own project ideas and discuss them with potential mentors. Please join us on IRC or on our [mailing list](https://mailman.owncloud.org/mailman/listinfo/devel) to discuss ideas.__**

## ownCloud coordinators
* Jos Poortvliet ([@jospoortvliet](https://github.com/jospoortvliet))
* Lukas Reschke ([@LukasReschke](https://github.com/LukasReschke))
* Thomas Müller ([@DeepDiver1975](https://github.com/DeepDiver1975))
* Raghu Nayyar ([@raghunayyar](https://github.com/raghunayyar))
* Jan-Christoph Borchardt ([@jancborchardt](https://github.com/jancborchardt/))

### 2016  (current)
ownCloud has been accepted as project in GSOC 2016, some ideas which have mentors are:

| Title | Description | Required knowledge | Difficulty level | Potential mentors |
|-------|-------------|--------------------|------------------|-------------------|
|[implement incremental file sync in the desktop client](https://github.com/owncloud/client/issues/179)|  |  |  | Client team |
|Rewrite the Gallery app's frontend in ES6| The application's Javascript could do with a rewrite using proper Object Oriented techniques and using ES6 and a transpiler is the best way to succeed. See [gallery#173](https://github.com/owncloud/gallery/issues/173) for details | OOP, Javascript, ES6 | :eight: | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Create an ownCloud app which provides CRUD access to the meta data stored in images | Images can contain extra information embedded in the header. The goal is to extract that information at upload time and to store it in the database so that it can be used later for sorting or to give users more information about their files. See [gallery#550](https://github.com/owncloud/gallery/issues/550) for details. Stretch goal is to do the same for videos | PHP, AppFramework*, SQL | :keycap_ten: | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Flexible slideshow engines in Gallery| Make it possible to use different slideshow engines in Files and Gallery by making the launcher engine agnostic. Implement Photoswipe as an engine and make Bigshot compatible. This project includes a lot of investigative work and it could very well be that the solution is to stick to a single engine, in this case, Photoswipe. [Issue gallery#600](https://github.com/owncloud/gallery/issues/600) is about the Photoswipe implementation | Javascript, PHP, CSS | :seven: | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Create a picture editor which integrates with Gallery| There are 2 ways to reach the goal, depending on the candidate's knowledge of PHP or his or her willingness to learn the language. Either create a separate ownCloud app which would then make the *edit* action available to both Files and Gallery or create an editor from within Gallery. See [gallery#265](https://github.com/owncloud/gallery/issues/265) for details | Javascript, (PHP), (AppFramework*) | :five:-:keycap_ten: | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Make it possible to embed ownCloud galleries in another website| It should be possible to create a special link which just renders Gallery's photowall, including the controls, but without the header and footer. The best way to generate the content would be via the API. See [gallery#235](https://github.com/owncloud/gallery/issues/235) for details | HTTP, Javascript, PHP | :seven: | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Add grid view to files| Every file manager has a grid view which shows files using thumbnails. It's great for folders containing multimedia files. The rest of the UI (detailed view, navigation) doesn't change. The same actions are available. See [core#17357](https://github.com/owncloud/core/issues/17357) for details | Javascript, CSS, (PHP) | :six: | ??? |
|Add support for HSTS and Public Key Pinning to Desktop client|HSTS and Public Key Pinning harden the existing TLS layer. Our desktop client (and mobile clients) are however not supporting it.| C++ |  |[@LukasReschke](https://github.com/LukasReschke)|
|ownCloud Demo upgrade to one instance per user dynamically spun up in containers|The demo of ownCloud should be containerized in a way that each user gets their own installation to try out ownCloud.|  |  |[@LukasReschke](https://github.com/LukasReschke)|
| Update external storage apps to the new storage API | oC 9 [brought new capabilities](https://owncloud.org/blog/owncloud-9-0-for-developers/) with regard to integrating with underlying storage. Update the existing storage apps Dropbox and Google Drive to the new API. Perhaps as stretch goal, add new storage systems like iCloud or OneDrive. | It helps if you have some experience with the API's of Dropbox, Google Drive etc but otherwise it is a matter of reading documentation. | :seven: | [@icewind1991](https://github.com/icewind1991) |
| Improve Collabora Cloudsuite ownCloud app | code cleanup, add unit tests and improve usability like allowing to edit right from files app, returning to previous view when closing app etc | Most of the work is on the ownCloud side | :five: | [@kendy](https://github.com/kendy) and [@timar](https://github.com/timar) |
| Calendar/Contact/Mail integration | add invitations and contacts if received in mail; use mail to send out invitations & contacts; create appointments from mail with ppl in CC, autodetect subject and date/time etc |  | :five: | [@georgehrke](https://github.com/georgehrke) |
| import in Contacts app | supporting importing contacts in a variety of formats [246](https://github.com/owncloud/contacts/issues/246) |  | :six: | [@DeepDiver1975](https://github.com/DeepDiver1975) |
| Integrate Tasks with Notifications and Activity| integrate with Activity and Notifications [288](https://github.com/owncloud/tasks/issues/288) |  | :five: | [@raimund-schluessler](https://github.com/raimund-schluessler) |
| Create a public calendar | Allow public calendar, with settings like show details or only busy [411](https://github.com/owncloud/tasks/issues/411)  and [22735](https://github.com/owncloud/core/issues/22735)|  | :seven: | [@georgehrke](https://github.com/georgehrke) |
| Improve Spreed integration | Improve the integration with notifications and Activity and more |  | :eight: | [@longsleep](https://github.com/longsleep) |
| Add mail account management & alias support & signature management to the ownCloud Mail app. | Right now mail accounts can only be added or removed. It should be possible to edit mail accounts, maintain aliases and manage signatures. [625](https://github.com/owncloud/mail/issues/625) [122](https://github.com/owncloud/mail/issues/122) [654](https://github.com/owncloud/mail/issues/654)| PHP, AppFramework*, JS (Marionette) | :six: | [@ChristophWurst] (https://github.com/ChristophWurst) & [@Gomez] (https://github.com/Gomez) |
| Grouping of message threads (threading/conversations) in ownCloud Mail. | Messages in the same thread are grouped and displayed as such. This feature needs deep understanding of Backbone/MarionetteJS as some refacoring is needed to get started. [1314](https://github.com/owncloud/mail/issues/1314) [21](https://github.com/owncloud/mail/issues/21) [89](https://github.com/owncloud/mail/issues/89)| PHP, AppFramework*, SQL, JS (Marionette) | :eight: | [@ChristophWurst] (https://github.com/ChristophWurst) & [@Gomez] (https://github.com/Gomez) |
| Support for HTML messages in the Mail app | Make it possible to compose, draft, forward and answer HTML messages. For that feature, a rich editor has to be integrated into the existing client. [605](https://github.com/owncloud/mail/issues/605) [782](https://github.com/owncloud/mail/issues/782) | PHP, AppFramework*, JavaScript | :six: |[@ChristophWurst] (https://github.com/ChristophWurst) & [@Gomez] (https://github.com/Gomez) |
**Appframework is the tool on which ownCloud apps are built. It's not necessary to have used it before, but you will have to learn how it works, preferably by building a simple app before the GSoC starts.*

The difficulty level rises as the project requires more technologies to master, because it makes it more complex, not necessarily because it's harder to write code.

#### GNOME & ownCloud

We talked to Lasse ([@sils1297](https://github.com/sils1297)) from GNOME about cooperate and try to propose projects that integrate GNOME and ownCloud.

Current ideas for this integration (GNOME & ownCloud people):

* integrate GNOME Documents with ownCloud Documents (live collaboration also from desktop!): GNOME: Carlos? & ownCloud: [@VicDeo](https://github.com/VicDeo)/ [@PVince81](https://github.com/PVince81)?
* integrate GNOME Web | Bookmarks and History with ownCloud GNOME ? & ownCloud: [@blizzz](https://github.com/blizzz)
    * See this, obviously never happened: https://wiki.gnome.org/Apps/Web/DataSync
* ~~Mail (accounts via GOA): Debarshi? & [@DeepDiver1975](https://github.com/DeepDiver1975)/[@jancborchardt](https://github.com/jancborchardt)~~ (See GOA instead)
* ~~Chat (accounts via GOA): Debarshi? & ?~~ (See GOA instead)
* Gnome Online Accounts Integration
    * ownCloud could use a GOA like solution which lets the user enter their account details once and then sets up ownCloud Mail, Contacts, Calendar and more.
    * Step 1: Create/use a GOA-like API for ownCloud
    * Step 2: make some prominent ownCloud apps use this API
    * Step 3: Sync account info between GNOME GOA and ownCloud Accounts
* ~~Notes: Pierre-Yves & [@Raydiation](https://github.com/Raydiation)/[@Henni](https://github.com/Henni)~~
    * Already there. Bugfixing and markdown support needed according to Pierre-Yves. Not sure if it makes a collaborative GSoC Project.
* GNOME/ownCloud News: Vadim? & [@Raydiation](https://github.com/Raydiation)
* GNOME/ownCloud Music (Ampache streaming): Vadim/Bastien & [@MorrisJobke](https://github.com/MorrisJobke)
    * Music plans to do GOA integration as per [their wiki page](https://wiki.gnome.org/Apps/Music). GOA integration to ownCloud could be a project. Contact to Vadim/Bastien needed.
* GNOME/ownCloud Maps (favorites, routes, searches): Jonas & ?/[@jancborchardt](https://github.com/jancborchardt) and [@brandje](https://github.com/brandje)
    * Project proposed on https://wiki.gnome.org/Outreach/SummerOfCode/2016/Ideas.
* GNOME/ownCloud Tasks: Georges & [@raimund-schluessler](https://github.com/raimund-schluessler)/[@Henni](https://github.com/Henni)
* Use ownCloud key-value storage to store various settings from the GNOME desktop (GOA, desktop settings,...) [@schiesbn](https://github.com/schiesbn)

[GNOME wiki ideas page](https://wiki.gnome.org/Outreach/SummerOfCode/2016/Ideas)

### 2014 (*under openSUSE*)
* [Volkan Gezer](http://volkangezerr.scienceontheweb.net/?dil=en)
  * Playlist Functionality for ownCloud Music App.
  * Mentor: [Morris Jobke](http://morrisjobke.de)

* [Raghu Nayyar](http://raghunayyar.com)
  * ownCloud Calendar Application in angularJS.
  * Mentor: [Georg Ehrke](http://georgehrke.com/)

### 2013 (*under openSUSE*)
* [Morris Jobke](http://kabum.github.io/)
  * [Media app replacement - introduce a RESTful API for music.](https://www.google-melange.com/gsoc/proposal/public/google/gsoc2013/kabum/5727390428823552)
  * Mentor: [Jörn Friedrich Dreyer](http://www.butonic.de/)
* [Raghu Nayyar](http://raghunayyar.com)
  * [Improving the User Interface for the Files and User Management modules in ownCloud.](http://www.google-melange.com/gsoc/proposal/public/google/gsoc2013/raghunayyar/5747559595245568)
  * Mentor: [Jan-Christoph Borchardt](http://jancborchardt.net)

### 2012 (*under KDE*)
* [Alessandro Cosentino](http://algorithmsforthekitchen.com/)
  * [A feed aggregator for ownCloud.](http://www.google-melange.com/gsoc/proposal/public/google/gsoc2012/cosenal/5649050225344512)
  * Mentors: Jakob Sack (ownCloud), Frank Osterfeld (KDE)

### 2011 (*under KDE*)
* [Michael Gapczynski](http://gapinthecloud.com/)
  * [ownCloud Sharing.](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2011/mtgap/3001)
  * Mentor: Robin Appelman