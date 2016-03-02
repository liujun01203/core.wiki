Check the [offical GSoC](https://summerofcode.withgoogle.com/) page for general information such as schedule and requirement to participate in the program.

## Project Ideas
Here is a list of projects we suggest (GSoC projects are restricted to coding): 

[**Ideas list for 2016**](https://github.com/owncloud/core/wiki/Google-Summer-of-Code#2016--current) (or you can pick a project from the list of [**ideas from previous years**](Project-ideas#wiki-coding))

However, students are encouraged to come up with their own project ideas and discuss them with potential mentors. Please join us on IRC or on our [mailing list](https://mailman.owncloud.org/mailman/listinfo/devel) to discuss ideas.

## ownCloud coordinators
* Jan-Christoph Borchardt ([@jancborchardt](https://github.com/jancborchardt/))
* Alessandro Cosentino ([@cosenal](https://github.com/cosenal))
* Thomas Müller ([@DeepDiver](https://github.com/DeepDiver1975))
* Jos Poortvliet ([@jospoortvliet](https://github.com/jospoortvliet))
* Raghu Nayyar ([@raghunayyar](https://github.com/raghunayyar))

### 2016  (current)
ownCloud has been accepted as project in GSOC 2016, some ideas which have mentors are:

| Title | Description | Required knowledge | Potential mentors |
|-------|-------------|--------------------|-------------------|
|[implement incremental file sync in the desktop client](https://github.com/owncloud/client/issues/179)|  |  |  |
|Rewrite the Gallery app's frontend in ES6| The application's Javascript could do with a rewrite using proper Object Oriented techniques and using ES6 and a transpiler is the best way to succeed. See [gallery#173](https://github.com/owncloud/gallery/issues/173) for details | OOP, Javascript, ES6 | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Create an app to manage the meta data stored in images | Images can contain extra information embedded in the header. The goal is to extract that information at upload time and to store it in the database so that it can be used later for sorting or to give users more information about their files. See [gallery#550](https://github.com/owncloud/gallery/issues/550) for details. Stretch goal is to do the same for videos | PHP, AppFramework*, SQL | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Flexible slideshow engines in Gallery| Make it possible to use different slideshow engines in Files and Gallery by making the launcher engine agnostic. Implement Photoswipe as an engine and make Bigshot compatible. This project includes a lot of investigative work and it could very well be that the solution is to stick to a single engine, in this case, Photoswipe. [Issue gallery#158](https://github.com/owncloud/gallery/issues/158) is about the Photoswipe implementation | Javascript, PHP, CSS | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Create a picture editor app which would integrate with Gallery| There are 2 ways to reach the goal, depending on the candidate's knowledge of PHP or his or her willingness to learn the language. Either create a separate ownCloud app which would then make the *edit* action available to both Files and Gallery or create an editor from within Gallery. See [gallery#265](https://github.com/owncloud/gallery/issues/265) for details | Javascript, (PHP), (AppFramework*) | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Make it possible to embed ownCloud galleries in another HTML page| It should be possible to create a special link which just renders Gallery's photowall, including the controls, but without the header and footer. The best way to generate the content would be via the API. See [gallery#235](https://github.com/owncloud/gallery/issues/235) for details | HTTP, Javascript, PHP | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Show 3D pictures in 3D in Gallery| 3D pictures are currently being shown in 2D, but it's possible to display them in anaglyph 3D and users would be able to easily switch mode. See [gallery#104](https://github.com/owncloud/gallery/issues/104) for details | Javascript, (PHP), CSS | [Olivier Paroz (@oparoz)](https://github.com/oparoz) |
|Add grid view to files| Every file manager has a grid view which shows files using thumbnails. It's great for folders containing multimedia files. The rest of the UI (detailed view, navigation) doesn't change. The same actions are available. See [core#17357](https://github.com/owncloud/gallery/issues/17357) for details | Javascript, CSS, (PHP) | ??? |
|Write Swagger API clients|ownCloud uses some different APIs such as OCS for sharing, WebDAV for file access, etc. This task consist of using Swagger to write an API definition that can be used to generate clients for the supported programming languages.|–|[@LukasReschke](https://github.com/LukasReschke)|
|Inline CSS and CSP|ownCloud is using a very strict Content-Security-Policy to prevent XSS vulnerabilities. To make ownCloud even more secure we would need to forbid the execution of inline CSS. This would include adjusting the CSP policy, porting existing code etc.|PHP / Javascript / CSS|[@LukasReschke](https://github.com/LukasReschke)|
|Add support for CORS on useful endpoints|To make it possible for external web services to integrate with us in adding CORS on useful endpoints is required. Securely implementing this also involves sorting out and implementing a secure authentication mechanism so that not the regular user credentials are given to third-parties as well as ways to manage the credentials.|PHP / Javascript|[@LukasReschke](https://github.com/LukasReschke)|
|Add support for HSTS and Public Key Pinning to Desktop client|HSTS and Public Key Pinning harden the existing TLS layer. Our desktop client (and mobile clients) are however not supporting it.|C++|[@LukasReschke](https://github.com/LukasReschke)|
|ownCloud Demo upgrade to one instance per user dynamically spun up in containers|The demo of ownCloud should be containerized in a way that each user gets their own installation to try out ownCloud.||[@LukasReschke](https://github.com/LukasReschke)|

*Appframework is the tool on which ownCloud apps are built. It's not necessary to have used it before to take part in the project, but you will have to learn how it works.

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