# Reference Management App (Zotero-like)

* **Brief description:** [Reference management software](https://en.wikipedia.org/wiki/Reference_management_software) helps researchers to keep their personal libraries organized.
One of the most used reference manager is [Zotero](https://www.zotero.org/).
Whereas it is already possible to keep the files stored by Zotero synced through ownCloud via webDAV, the sync of meta-data requires an Zotero server.
The ownCloud reference app will help the users to collect, handle and sync metadata of papers that are uploaded to ownCloud storage. For details see [this page](https://www.zotero.org/support/sync) the Zotero and [this discussion](https://mail.kde.org/pipermail/owncloud/2012-April/002838.html) on the ownCloud mailing list.

* **Expected results:** The project consists of implementing an ownCloud app to store metadata from research articles and, if time permits, a browser (Firefox/Chrome) plugin that interfaces the app.

* **Future development:** Interfacing this app with other existing reference manager (both desktop and mobile)

* **Knowledge prerequisite:** _minimal_: PHP and Javascript, _preferred_: AngularJS
it's definitely a plus if the student has experience with reference management software.

* **Skill level:** medium

* **Mentors:** [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), others?



# ownCloud as backend for web apps

* **Brief description:** An [unhosted web app](https://unhosted.org/) is an application that runs entirely in the browser. Since unhosted web apps do not have a database or storage server of their own, they rely on the user to connect their own per-user storage at runtime. Also when an application does have a server, it can be more efficient to let the client-side code communicate directly with an API, instead of letting all traffic go via the application server as an extra hop. The idea of this GSoC project is to 1) add CORS headers to the API, 2) add support for the implicit-grant flow to ownCloud's OAuth dialog, and 3) publish a small javascript library that makes it easy to use the ownCloud API in an unhosted web app.
To get an idea of what this would look like, check out the JavaScript libraries provided by for instance [GoogleDrive](https://developers.google.com/api-client-library/javascript/) or [Dropbox](https://tech.dropbox.com/2012/08/some-love-for-javascript-applications-2/).

* **Expected results:** Support for cross-origin API access in ownCloud, a small JavaScript library, and some documentation, aimed at html5 app developers, describing how to use it. With this, it will be possible to "log in" to a website with your ownCloud instance as your personal data storage, and all user data on this website will come from, and be saved to, your ownCloud account.

* **Knowledge prerequisite:** JavaScript, PHP, basic understanding of HTTP debugging (browser developer tools as well as WireShark or similar), capacity to understand the complex request flows of both CORS and OAuth.

* **Skill level:** medium/difficult

* **Mentors:** [@michielbdejong](https://github.com/michielbdejong), [Alessandro Cosentino (@cosenal)](http://github.com/cosenal), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt/)

# Music app: playlist functionality #

* **Brief description**: The [Music app](https://github.com/owncloud/music) currently just displays your whole music collection. It would be useful to organize this into playlists. 

* **Expected results**: Management of playlist inside the Music app. The playlists should be displayed in a sidebar. Playlists consist of songs and need to have a list-like layout (similar to the Files app).

* **Knowledge Prerequisite**: PHP, JavaScript, Useful: AngularJS

* **Skill level**: medium

* **Mentors**: [Morris Jobke (@MorrisJobke)](https://github.com/MorrisJobke), [Jan-Christoph Borchardt (@jancborchardt, design)](https://github.com/jancborchardt)

