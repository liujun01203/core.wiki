# Maintainers

- [Core](#Core)
    - [Files](#Files)
    - [User management](#user-management)
    - [Settings](#Settings)
    - [External storage](#external-storage)
    - [Web servers](#web-servers)
    - [Databases](#Databases)
- [Apps repo](#apps-repo)
- [Other repos](#other-repos)

## Core

Repository: https://github.com/owncloud/core

| Component | Contact person | Github label |
|-----------|-----------------|--------|
| Base/core, routing, etc... |  [@icewind1991] | [comp:core](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Acore) |
| Hook/proxy/event system |  [@icewind1991] | [comp:core](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Acore) |
| Authentication |  [@LukasReschke] | [comp:core](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Acore) |
| Background jobs / cron |  [@icewind1991] | [comp:core](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Acore) |
| JS unit test framework |  [@PVince81] | [dev:js-tests](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adev%3Ajs-tests) |
| PHP unit test framework |  [@DeepDiver1975] | [dev:phpunit-tests](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adev%3Aphpunit-tests) |
| App loading |  [@icewind1991] | [comp:apps](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Aapps) |
| App framework |  [@LukasReschke] [@BernhardPosselt] | [dev:appframework](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adev%3Aappframework) |
| Security |  [@LukasReschke] | [security](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asecurity) |
| Themeing |  [@jancborchardt] | [feature:themeing](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Athemeing) |
| Setup process |  [@jancborchardt] | [settings:installation](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Ainstallation) |
| Update process |  [@VicDeo] | [feature:update](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Aupdate) |
| Localization |  [@DeepDiver1975] | [l10n](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Al10n) |
| Comments |  [@blizzz] | [feature:comments](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Acomments) |
| Tags |  [@PVince81] | [feature:tags](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Atags) |
| Convert DB script |  **needs maintainer** |  |

### Files
| Component | Contact person | Github label | URL |
|-----------|-----------------|--------|----|
| Files GUI |  [@PVince81] | [app:files](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles) | [files] |
| Filesystem (backend, cache, scanner, etags) |  [@icewind1991] | [comp:filesystem](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Acomp%3Afilesystem) | [core] |
| Transactional file locking |  [@icewind1991] | [feature:locking](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Alocking) | [core] |
| Encryption |  [@schiesbn] | [app:encryption](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Aencryption) | [encryption] |
| Sharing |  [@rullzer] | [feature:sharing](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Asharing) | [core], [files_sharing] |
| Federated Cloud Sharing |  [@schiesbn] | [feature:federated-cloud-sharing](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Afederated-cloud-sharing) | [federation] |
| Deleted files / trashbin |  [@schiesbn] | [app:files_trashbin](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_trashbin) | [files_trashbin] |
| Versions |  [@schiesbn] | [app:files_versions](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_versions) | [files_versions] |
| Thumbnails / Previews |  [@icewind1991], [@oparoz], [@georgehrke] | [feature:previews](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Apreviews) | [core] |
| Quota |  [@PVince81] | [feature:quota](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Aquota) | [core] |
| File chunking |  [@DeepDiver1975] | [app:dav](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Adav) | [dav] |
| Webdav/Sabredav interface |  [@DeepDiver1975] | [app:dav](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Adav) | [dav] |
| Avatars |  [@rullzer] | [feature:avatars](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Afeature%3Aavatars) | [core] |

### User management
| Component | Contact person | Github label | URL |
|-----------|-----------------|--------|----|
| User/groups GUI |  [@blizzz] | [settings:users](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Ausers) | [settings] |
| LDAP |  [@blizzz] | [app:user_ldap](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Auser_ldap) | [user_ldap] |

### Settings
| Component | Contact person | Github label | URL |
|-----------|-----------------|--------|----|
| Admin page |  [@jancborchardt] | [settings:admin](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Aadmin) | [settings] |
| Personal page |  [@jancborchardt] | [settings:personal](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Apersonal) | [settings] |
| Apps page |  [@jancborchardt] | [settings:apps](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Aapps) | [settings] |
| Login page |  [@jancborchardt] | [settings:login](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Asettings%3Alogin) | [settings] |
| Help page |  [@carlaschroeder] | [documentation](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adocumentation) | [documentation] |

### External storage

URL: [files_external]

| Component | Contact person | Github label |
|-----------|-----------------|--------|
| Base/architecture |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Configuration |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| SMB |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Webdav/ownCloud |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| SFTP |  [@PVince81], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| FTP |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Amazon S3 |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Openstack/Swift |  [@icewind1991], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Dropbox |  [@PVince81], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Google Drive |  [@PVince81], [@Xenopathic] | [app:files_external](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Afiles_external) |
| Home object store (SWIFT) |  [@icewind1991], [@butonic] | [app:objectstore](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Aapp%3Aobjectstore) | [core] |

### Web servers
| Web server | Contact person | Github label |
|-----------|-----------------|--------|
| Apache |  [@DeepDiver1975] | |
| nginx |  [@icewind1991] | [nginx](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Anginx) |

### Databases
| Database | Contact person | Github label |
|-----------|-----------------|--------|
| SQLite |  [@icewind1991] | [db:sqlite](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adb%3Asqlite) |
| MySQL |  [@icewind1991] | [db:mysql](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adb%3Amysql) |
| MariaDB |  [@icewind1991] | [db:mariadb](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adb%3Amariadb) |
| PostgreSQL |  [@icewind1991] | [db:postgresql](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adb%3Apostgresql) |
| Oracle |  [@DeepDiver1975] | [db:oracle](https://github.com/owncloud/core/issues?q=is%3Aopen+is%3Aissue+label%3Adb%3Aoracle) |


# Apps repo

URL: https://github.com/owncloud/apps

| App | Maintainer |
|-----|------------|
| admin_migrate | *Thomas Schmidt*, [@tomneedham]
| apptemplate | [@karlitschek]
| carddavmate | [@CBiX], *Ján Máté*
| django_auth | [@flreinhard]
| external | [@karlitschek]
| files_archive | [@icewind1991]
| files_odfviewer | [@DeepDiver1975], **New maintainer needed**
| files_sgfviewer | [@nilsja]
| files_svgedit | [@CBiX]
| files_videoviewer | [@VicDeo]
| firstrunwizard | [@karlitschek]
| fluxx_compensator | [@arkascha], **New maintainer needed**
| impress | [@karlitschek]
| imprint | [@arkascha], **New maintainer needed**
| ownpad_lite | [@VicDeo]
| reader | [@priyanka-m]
| search | [@andrewsbrown]
| tattoo | [@ldidry]
| user_external | [@icewind1991]
| user_migrate | [@tomneedham]
| user_oauth | [@karlitschek]
| user_openid_provider | [@florianjacob]
| user_pwauth | *Clément Véret*
| user_saml | [@pitbulk]
| user_vd | [@ZUNbado]
| user_webfinger | [@michielbdejong], [@CBiX]


# Other repos


| Location | App | Maintainer |
|----------|-----|------------|
| /[core] | files | [@icewind1991], [@PVince81]
| /[core] | files_encryption | [@schiesbn]
| /[core] | files_external | [@icewind1991], [@PVince81]
| /[core] | files_sharing | [@schiesbn]
| /[core] | files_trashbin | [@schiesbn]
| /[core] | files_versions | [@karlitschek], [@schiesbn]
| /[core] | user_ldap | [@blizzz], [@dschmidt]
| /[core] | user_webdavauth | [@karlitschek]
| /[activity] | activity | [@nickvergessen]
| /[appframework] | appframework | [@Raydiation]
| [bookmarks](https://github.com/owncloud/bookmarks) | bookmarks | [@eMerzh]
| /[calendar] | calendar | [@georgehrke]
| /[contacts] | contacts | **New maintainer needed**
| [files_antivirus](https://github.com/owncloud/files_antivirus) | files_antivirus | [@valarauco], [@bartv2], [@VicDeo]
| [files_pdfviewer](https://github.com/owncloud/files_pdfviewer) | files_pdfviewer | [@LukasReschke]
| /[files_texteditor] | files_texteditor | [@tomneedham]
| /[gallery] | gallery | [@oparoz]
| /[mail] | mail | [@ChristophWurst], [@Gomez], [@jancborchardt]
| /[mozilla_sync] | mozilla_sync | [@ogasser]
| /[music] | music | [@MorrisJobke]
| /[news] | news | [@cosenal], [@Raydiation], [@jancborchardt]
| /[notes] | notes | [@icewind1991], [@jancborchardt], [@caco3]
| /[apps-playground] | movies | [@karlitschek]
| [search_lucene](https://github.com/owncloud/search_lucene) | search_lucene | [@butonic]
| /[shorty] | shorty | [@arkascha], **New maintainer needed**
| /[shorty] | shorty_tracking | [@arkascha], **New maintainer needed**
| [tasks](https://github.com/owncloud/tasks) | tasks | [@bartv2]
| [updater](https://github.com/owncloud/updater) | updater | [@VicDeo]
| [vm](https://github.com/owncloud/vm) | The community VM for ownCloud | [@enoch85], [@jnweiger]


[owncloud]: https://github.com/owncloud
[core]: https://github.com/owncloud/core/tree/master/apps
[dav]: https://github.com/owncloud/core/tree/master/apps/dav
[settings]: https://github.com/owncloud/core/tree/master/settings
[files]: https://github.com/owncloud/core/tree/master/apps/files
[files_external]: https://github.com/owncloud/core/tree/master/apps/files_external
[files_sharing]: https://github.com/owncloud/core/tree/master/apps/files_sharing
[files_trashbin]: https://github.com/owncloud/core/tree/master/apps/files_trashbin
[files_versions]: https://github.com/owncloud/core/tree/master/apps/files_versions
[user_ldap]: https://github.com/owncloud/core/tree/master/apps/user_ldap
[encryption]: https://github.com/owncloud/core/tree/master/apps/encryption
[federation]: https://github.com/owncloud/core/tree/master/apps/federation
[activity]: https://github.com/owncloud/activity
[appframework]: https://github.com/owncloud/appframework
[apptemplateadvanced]: https://github.com/owncloud/apptemplateadvanced
[calendar]: https://github.com/owncloud/calendar
[contacts]: https://github.com/owncloud/contacts
[documentation]: https://github.com/owncloud/documentation
[files_texteditor]: https://github.com/owncloud/files_texteditor
[mail]: https://github.com/owncloud/mail
[mozilla_sync]: https://github.com/owncloud/mozilla_sync
[music]: https://github.com/owncloud/music
[news]: https://github.com/owncloud/news
[notes]: https://github.com/owncloud/notes
[apps-playground]: https://github.com/owncloud/apps-playground
[shorty]: https://github.com/owncloud/shorty



[@alysisLeonis]: https://github.com/alysisLeonis
[@andrewsbrown]: https://github.com/andrewsbrown
[@arkascha]: https://github.com/arkascha
[@bartv2]: https://github.com/bartv2
[@blizzz]: https://github.com/blizzz
[@butonic]: https://github.com/butonic
[@caco3]: https://github.com/caco3
[@carlaschroeder]: https://github.com/carlaschroeder
[@CBiX]: https://github.com/CBiX
[@ChristophWurst]: https://github.com/christophwurst
[@DeepDiver1975]: https://github.com/DeepDiver1975
[@dschmidt]: https://github.com/dschmidt
[@eMerzh]: https://github.com/eMerzh
[@florianjacob]: https://github.com/florianjacob
[@flreinhard]: https://github.com/flreinhard
[@georgehrke]: https://github.com/georgehrke
[@Gomez]: https://github.com/gomez
[@icewind1991]: https://github.com/icewind1991
[@jancborchardt]: https://github.com/jancborchardt
[@MorrisJobke]: https://github.com/MorrisJobke
[@karlitschek]: https://github.com/karlitschek
[@ldidry]: https://github.com/ldidry
[@LukasReschke]: https://github.com/LukasReschke
[@michielbdejong]: https://github.com/michielbdejong
[@MTGap]: https://github.com/MTGap
[@nilsja]: https://github.com/nilsja
[@ogasser]: https://github.com/ogasser
[@oparoz]: https://github.com/oparoz
[@pitbulk]: https://github.com/pitbulk
[@priyanka-m]: https://github.com/priyanka-m
[@PVince81]: https://github.com/PVince81
[@raghunayyar]: https://github.com/raghunayyar
[@Raydiation]: https://github.com/BernhardPosselt
[@BernhardPosselt]: https://github.com/BernhardPosselt
[@rullzer]: https://github.com/rullzer
[@samtuke]: https://github.com/samtuke
[@schiesbn]: https://github.com/schiesbn
[@tomneedham]: https://github.com/tomneedham
[@valarauco]: https://github.com/valarauco
[@VicDeo]: https://github.com/VicDeo]
[@cosenal]: https://github.com/cosenal
[@ZUNbado]: https://github.com/ZUNbado
[@nickvergessen]: https://github.com/nickvergessen
[@enoch85]: https://github.com/enoch85
[@jnweiger]: https://github.com/jnweiger
[@Xenopathic]: https://github.com/Xenopathic
