One of the great things about ownCloud is that it’s cross-platform, and more and more apps support it. Much of this is achieved through being open source and using open standards or defining open APIs.

There are many apps available for the web interface to be installed with only some clicks in Apps Management page in your ownCloud instance or on [ownCloud App Store](http://apps.owncloud.com/). The following apps are the other apps utilizable with ownCloud.

* **whole System**
  * [GNOME Online Accounts](https://wiki.gnome.org/ThreePointSeven/Features/Owncloud) allows you to connect your ownCloud to your GNOME desktop to integrate Files, Contacts, Calendars, Documents and more. See the [blog post by Debarshi](https://debarshiray.wordpress.com/category/gnome/online-accounts/)
  * [KDE WebAccounts](http://www.afiestas.org/webaccounts-making-socialcloud-easier/) is a similar effort to GNOME Online Accounts (is this already working?)
  * [Ubuntu Online Accounts](https://wiki.ubuntu.com/OnlineAccounts) as of Ubuntu 15.04, it does NOT support ownCloud
* **[Files](http://github.com/owncloud/core)** (WebDAV)
  * [ownCloud iOS app](https://itunes.apple.com/us/app/owncloud/id543672169) [(branded version)](https://owncloud.com/products/enterprise/)
  * [ownCloud Android app](https://play.google.com/store/apps/details?id=com.owncloud.android) [(branded version)](https://owncloud.com/products/enterprise/)
  * [ownCloud desktop client](http://owncloud.org/sync-clients/) [(branded version)](https://owncloud.com/products/enterprise/)
  * [pyOwnCloud](https://github.com/csawyerYumaed/pyOwnCloud) for the command line
  * [ownDrop (OS X)](http://dev.arvid-g.de/ownDrop/), [open source](https://github.com/Leandros/ownDrop), for quick drag&drop upload and link sharing
  * [Syncany](https://www.syncany.org/), [open source](https://github.com/syncany/syncany), encrypts your files before uploading, works with WebDAV
  * [Cargo Dock (Sailfish OS)](http://talk.maemo.org/showthread.php?t=92140), [open source](https://github.com/pycage/cargodock), File Manager
  * [ShareX (Windows)](http://getsharex.com/): screenshot and screencast recording + quick upload.
* **[Documents](https://github.com/owncloud/documents)** (WebDAV)
  * can be accessed through the Files clients as well
  * we’re working on deeper integration with GNOME Documents to allow collaborative editing from the desktop, see [the related issue](https://github.com/owncloud/documents/issues/318)
* **[Gallery](https://github.com/owncloud/gallery)** (replaces [Pictures](https://github.com/owncloud/gallery-old)) ([API](https://github.com/owncloud/gallery/wiki/RESTful-API))
  * offers a slideshow which can be accessed through the Files app as well
* **[Music](http://github.com/owncloud/music)** (WebDAV, Shiva, Ampache)
  * can be accessed through the Files clients as well, or using Ampache apps
  * [oMP - ownCloud MusicPlayer (desktop)](http://www.pcdimmer.de/downloads/oMP.zip) is a Windows-application to play encrypted music-content over the ampache-connection of the music-app (Screenshot: http://www.pcdimmer.de/downloads/oMP.png)
  * [Tomahawk (desktop)](http://www.tomahawk-player.org/) ([open source](https://github.com/tomahawk-player)) has resolvers for Ampache/ownCloud
  * [Amarok (desktop)](https://amarok.kde.org/) has Ampache support
  * [Ampdroid for ownCloud (Android v4.0.3 and above)](https://github.com/xn--nding-jua/Ampdroid/blob/master/app/app-release.apk?raw=true) ([open source](https://github.com/xn--nding-jua/Ampdroid)) is an ownCloud-optimized version of the original Ampdroid ampache-client written by Daniel Schrühl. It is able to play encrypted content, too.
  * [Just Player (Android)](https://play.google.com/store/apps/details?id=jp.co.kayo.android.localplayer) ([open source](https://bitbucket.org/yokmama/just-player/wiki/Home)) is a music player which has an Ampache extension to connect to ownCloud
  * GNOME Music is about to support Ampache (related issues in their [Bugzilla](https://bugzilla.gnome.org/show_bug.cgi?id=708937) and [Github](https://github.com/gnome-prototypes-team/gnome-music/issues/204))
* **[Videos](http://github.com/owncloud/apps)** (WebDAV)
  * can be accessed through the Files clients as well
* **[Mail](http://github.com/owncloud/mail)** (IMAP)
  * is only a client itself
  * we plan to also integrate with [Mailpile](http://mailpile.is)
* **[Contacts](http://github.com/owncloud/contacts)** (CardDAV)
  * works with native Contacts app on iOS and GNOME
  * Thunderbird needs [SoGo connector](http://www.sogo.nu/english/downloads/frontends.html), follow the [manual](http://doc.owncloud.org/server/6.0/user_manual/pim/sync_thunderbird.html)
  * [CardDAV-Sync (Android)](https://play.google.com/store/apps/details?id=org.dmfs.carddav.Sync), proprietary
  * [DAVdroid (Android)](https://play.google.com/store/apps/details?id=at.bitfire.davdroid), [open source](https://davdroid.bitfire.at)
  * [Outlook DAV Client (Windows)](http://www.outlookdav.com/), proprietary
* **[Calendar](http://github.com/owncloud/calendar)** (CalDAV)
  * works with native Calendar apps on iOS, Sailfish OS (Jolla), Firefox OS and GNOME
  * Thunderbird needs the [Lightning calendar addon](https://addons.mozilla.org/en-US/thunderbird/addon/lightning/)
  * [CalDAV-Sync (Android)](https://play.google.com/store/apps/details?id=org.dmfs.caldav.lib), proprietary
  * [DAVdroid (Android)](https://play.google.com/store/apps/details?id=at.bitfire.davdroid), [open source](https://davdroid.bitfire.at)
  * [Outlook DAV Client (Windows)](http://www.outlookdav.com/), proprietary
* **[Tasks](http://github.com/owncloud/tasks)** (CalDAV)
  * works with the native iOS Reminders app
  * [Task Sync - To-Do List (Android)](https://play.google.com/store/apps/details?id=de.luhmer.tasksync)
  * [Tasks (Android)](https://play.google.com/store/apps/details?id=org.dmfs.tasks) (works with CalDAV-Sync and DAVdroid)
  * [Outlook DAV Client (Windows)](http://www.outlookdav.com/), proprietary
  * [QOwnNotes (Linux, OS X, Windows)](http://www.qownnotes.org), plain-text file notepad and todo-list manager with markdown support and ownCloud integration, [open source](https://github.com/pbek/QOwnNotes)
* **[Notes](http://github.com/owncloud/notes)** (WebDAV, [API](https://github.com/owncloud/notes/wiki/API-0.2))
  * Notes are stored in the »Notes« subfolder, so you can simply use the sync apps to access and edit them on mobile and desktop
  * [CloudNotes (OS X)](http://peterandlinda.com/cloudnotes/), [open source](https://github.com/owncloud/notes-OSX-App)
  * [CloudNotes (iOS)](https://itunes.apple.com/app/cloudnotes-owncloud-notes/id813973264), [open source](https://github.com/owncloud/notes-iOS-App)
  * [My Own Notes (iOS)](https://itunes.apple.com/us/app/my-own-notes/id860148412), [open source](https://github.com/aykit/myownnotes-ios)
  * [My Own Notes (Android)](https://play.google.com/store/apps/details?id=org.aykit.MyOwnNotes), [open source](https://github.com/aykit/myownnotes-android)
  * [Notes/Bijiben (GNOME)](https://wiki.gnome.org/Apps/Bijiben), [does not work offline yet](http://worldofgnome.org/bijiben-3-11-5-and-owncloud/) but [it’s being worked on](https://bugzilla.gnome.org/show_bug.cgi?id=733906)
  * [Sticky Notes View (GNOME)](https://extensions.gnome.org/extension/568/notes/)
  * [ownNotes (Sailfish OS)](https://openrepos.net/content/khertan/ownnotes), [open source](https://github.com/khertan/ownNotes)
  * App for Windows 8 in development.
  * [QOwnNotes (Linux, OS X, Windows)](http://www.qownnotes.org), plain-text file notepad and todo-list manager with markdown support and ownCloud integration, [open source](https://github.com/pbek/QOwnNotes)
* **[Maps](http://github.com/owncloud/maps)** (geojson?)
  * sync favorites, history
  * we’re trying to collaborate with GNOME Maps, Marble, OsmAnd – see [Collaboration of open source maps apps](https://github.com/owncloud/maps/issues)
* **[News](http://github.com/owncloud/news)** ([API](https://github.com/owncloud/news/wiki/API-1.2))
  * [RSS Guard (Windows, Linux, OS/2, Mac OS)](https://bitbucket.org/skunkos/rssguard), [open source](https://bitbucket.org/skunkos/rssguard/src)
  * [ownCloud News Reader (Android)](https://play.google.com/store/apps/details?id=de.luhmer.owncloudnewsreader), [open source](https://github.com/owncloud/news-android-app)
  * [OCReader (Android)](https://f-droid.org/repository/browse/?fdid=email.schaal.ocreader), [open source](https://github.com/schaal/ocreader)
  * [CloudNews (iOS)](https://itunes.apple.com/app/cloudnews-owncloud-news-reader/id683859706), [open source](https://github.com/owncloud/news-ios-app)
  * [News Checker (Chrome extension)](https://chrome.google.com/webstore/detail/owncloud-news-checker/hnmagnmdnfdhabdlicankfbfhcdgbfhe)
  * [own News (BlackBerry)](http://appworld.blackberry.com/webstore/content/32767887/)
  * [ocNews (Sailfish OS)](http://www.buschmann23.de/entwicklung/anwendungen/ocnews/), [open source](https://github.com/Buschtrommel/ocNews)
  * [MyWebRSS (Firefox OS)](https://marketplace.firefox.com/app/mywebrss), [open source](https://github.com/ybulach/MyWebRSS), also works as [web app](http://html5.mywebrss.net/)
  * [FeedSpider (Firefox OS, WebOS, LuneOS)](http://www.feedspider.net/), [open source](https://github.com/OthelloVentures/feedspider)
  * [FeedMonkey (Firefox OS)](https://marketplace.firefox.com/app/feedmonkey), [open source](https://github.com/jeena/feedmonkey)
  * [fastReader (Windows Phone)](http://www.windowsphone.com/en-us/store/app/fastreader/e55e696d-aa45-4a49-bb1c-a1fc7fdabec1), closed source
  * [OwnCloud News Reader (WebOS)](http://www.webosnation.com/owncloud-news-reader), [open source](https://bitbucket.org/andpeters/webos-owncloud-news-reader)
  * a Windows 8 app is in development
  * [FeedReader (Linux desktop)](http://jangernert.github.io/FeedReader/), [open source](https://github.com/jangernert/FeedReader)
* **[Bookmarks](http://github.com/owncloud/bookmarks)** (API?)
  * [ownCloud Bookmarks (Android)](https://play.google.com/store/apps/details?id=cz.nethar.owncloudbookmarks) – unfortunately closed source as of now
  * [ownCloud Bookmarks (Chrome extension)](https://chrome.google.com/webstore/detail/owncloud-bookmarks/eomolhpeokmbnincelpkagpapjpeeckc), [open source](https://github.com/qBicon/ChromeExt)
  * we’re trying to integrate with the GNOME browser (Web/Epiphany), see issue in [their Bugzilla](https://bugzilla.gnome.org/show_bug.cgi?id=708081) and [our Github issues](https://github.com/owncloud/bookmarks/issues/35)
* **Other**
  * [Folder Sync (Android)](https://portknox.net/en/tutorials/use-the-android-app-foldersync-with-owncloud) can keep complete folders in sync
  * [Calibre Cloud (Android)](https://play.google.com/store/apps/details?id=com.intrepidlogic.calibrecloud) can sync your Calibre ebook library with ownCloud
  * [File Explorer (Android)](https://play.google.com/store/apps/details?id=nextapp.fx) (proprietary) is a file manager for multiple cloud services
  * [Cloudii (Android)](https://play.google.com/store/apps/details?id=com.getcloudii.android) (proprietary) is also a file manager for multiple cloud services
  * [ShiftEdit](https://shiftedit.net/) (proprietary) is an online IDE which can connect to your files via WebDAV
  * [AWD (Android)](https://play.google.com/store/apps/details?id=org.kidinov.awd) (proprietary) is an Android IDE which can also connect to your files via WebDAV


Find ownCloud apps for [iOS](http://uquery.com/search?locale=en&q=ownCloud&commit=Search), [Android](https://play.google.com/store/search?q=ownCloud), [Chrome](https://chrome.google.com/webstore/search/ownCloud), [Firefox OS](https://marketplace.firefox.com/search?q=ownCloud), [Firefox](https://addons.mozilla.org/en-US/firefox/search/?q=ownCloud&appver=&platform=) and [BlackBerry](http://appworld.blackberry.com/webstore/search/owncloud/)


## Integration efforts
* **Better docs** for how web app developers can interact with Files using WebDAV than the user manual https://github.com/owncloud/documentation/blob/stable6/user_manual/files/files.rst – there is a [JS WebDAV library](https://github.com/sara-nl/js-webdav-client) for example
* **Share API**: https://github.com/owncloud/documentation/blob/stable6/developer_manual/core/ocs-share-api.rst
* **OAuth support** so apps can connect to ownCloud without people needing to put in their credentials all the time: https://github.com/owncloud/core/issues/10400
* **Make ownCloud be accessible cross-origin** (use [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)) so other web apps can more easily access it. Like [Dropbox.js](https://www.dropbox.com/developers/datastore/sdks/js). See https://github.com/owncloud/core/issues/10415
* **Provide a »Save to ownCloud« button.** Similar to »[Save to Dropbox](https://www.dropbox.com/developers/dropins/saver)«
* **Provide a »Choose from ownCloud« function.** Similar to »[Choose from Dropbox](https://www.dropbox.com/developers/dropins/chooser/js)«

## External apps to integrate with

We should enable other apps (web and desktop) to sync with ownCloud. It’s best to integrate with existing widely used apps because they most likely are actively developed, and people are not forced to use a dedicated ownCloud app.

* **[Litewrite](http://litewrite.net)**: simple writing and notes app. Web-based but installable on lots of platforms. Works offline and mobile. Currently uses [remoteStorage](http://remotestorage.io) for sync. Tracked at https://github.com/litewrite/litewrite/issues/184
* **[Wallabag](https://wallabag.org)**: read-later project, has apps for Android, browsers. Currently only works with dedicated Wallabag server. Tracked at https://github.com/wallabag/wallabag/issues/408
* **[StackEdit](https://stackedit.io/)**: Markdown editor, [Chrome app](https://chrome.google.com/webstore/detail/stackedit/iiooodelglhkcpgbajoejffhijaclcdg) used by many. Currently syncs with Dropbox and Google Drive. Tracked at https://github.com/benweet/stackedit/issues/122
* **[Zed](http://zedapp.org/)**: code editor, offline-capable, packaged as [Chrome app](https://chrome.google.com/webstore/detail/zed-code-editor/pfmjnmeipppmcebplngmhfkleiinphhp). Currently possible to open folders from local machine and from Dropbox. Tracked at https://github.com/zedapp/zed/issues/298
* **[Liferea](http://lzone.de/liferea/)**: feed reader for Linux. Currently syncs with The Old Reader and Tiny Tiny RSS. Tracked at https://github.com/lwindolf/liferea/issues/18
* **[Nitro](http://nitrotasks.com/)**: tasks app for Ubuntu and Chrome. Currently syncs with Dropbox and Ubuntu One. Tracked at https://github.com/CaffeinatedCode/nitro/issues/62
* **[Springseed](http://getspringseed.com/)**: notes app for Ubuntu. Currently syncs with Dropbox. Tracked at https://github.com/michealharker/springseed/issues/7
* **[Tagspaces](http://www.tagspaces.org/)**: file manager with tagging support. Currently usable with local files. Tracked at https://github.com/uggrock/tagspaces/issues/52
* **[MindMup](http://www.mindmup.com/)**: mind mapping app. Currently syncs with MindMup storage or Google Drive. You can [vote for ownCloud sync](https://mindmup.uservoice.com/forums/200447-what-should-we-focus-on-next/suggestions/4288847-i-d-like-to-store-my-mindmaps-in-owncloud).
* **[Open Explorer (Android)](https://play.google.com/store/apps/details?id=org.brandroid.openmanager)**: [open source](https://github.com/BrandroidTools/OpenExplorer), a multi-cloud file manager. Tracked at https://github.com/BrandroidTools/OpenExplorer/issues/113
* **[Firetext (Firefox OS)](https://marketplace.firefox.com/app/firetext)**: [open source](https://github.com/codexa/firetext) word processor. Tracked at https://github.com/codexa/firetext/issues/169

### Proprietary apps

While we love and prefer open source, it’s also important to connect to the existing apps people use. That enables them to use a cool app while still being in control of their data:

* **[Jolicloud](http://www.jolicloud.com/)**: integrating all cloud services into one platform. They did support Ubuntu One. Asked them via Twitter https://twitter.com/ownClouders/status/464065448535789568
* **[CatchApp/Hojoki](https://getcatchapp.com/hojoki/)**: not asked yet
* **[Writer](https://writer.bighugelabs.com/help/support)**: not asked yet
* **[Writebox](http://www.writeboxapps.com/)**: not asked yet
* **[Airmail](http://airmailapp.com/)**: https://airmailapp.uservoice.com/forums/209001-airmail-mac-os/suggestions/5344350-owncloud-support and https://airmailapp.uservoice.com/forums/260803-airmail-ios/suggestions/6317235-owncloud-webdav-storage-support for upcoming iOS version
* **[1Password (iOS)](https://agilebits.com/onepassword/ios)**: https://discussions.agilebits.com/discussion/23755/feature-requst-sync-with-private-cloud-e-g-via-webdav