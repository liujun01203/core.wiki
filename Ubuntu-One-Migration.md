Hello Ubuntu One users!

Canonical is shutting down Ubuntu One. We hope we can offer you a great cloud solution under your control, either self-hosted or at [one of our providers](http://owncloud.org/providers/).

For self hosting, there is a [Juju Charm for ownCloud](https://manage.jujucharms.com/charms/precise/owncloud). Just run

```
juju deploy owncloud
juju expose owncloud
```
For larger instances (anything more than a gigabyte or two of medium and small files), it is recommended to use mysql:

```
juju deploy mysql
juju add-relation mysql owncloud
```

and you might want nfs, too: 

```
juju deploy nfs
juju add-relation nfs owncloud
``` 

If you prefer normal packaging, you can get packages for a [series of different distributions here](http://software.opensuse.org/download/package?project=isv:ownCloud:community&package=owncloud).

Below is a list of the functionality offered by Ubuntu One vs ownCloud.

| Ubuntu One                               | ownCloud      
| ---------------------------------------- |:-------------:
| provider hosted                          | [your choice of providers](http://owncloud.org/providers/)
| File syncing clients                     | [desktop and mobile clients](http://owncloud.org/install/)
| Calendar syncing                         | Calendar app with syncing
| Contacts syncing                         | Contact app with syncing
| Music                                    | Browser based [music app](http://apps.owncloud.com/content/show.php/Music?content=160485) with ampache API support
| Video                                    | Browser based video player
| WebDAV access                            | WebDAV access
| Bookmarks sync                           | [Mozilla Sync app](http://apps.owncloud.com/content/show.php/Mozilla+Sync?content=161793)
| Notes                                    | [notes app](https://github.com/owncloud/notes) sync via apps and desktop client
| More                                     | Please add...

| Not in Ubuntu One
| ---------------------------------------- |:-------------:
| Self hosted                              | [The Code Is Free](http://owncloud.org/install/)
| Collaborative editing                    | [A new feature!](http://owncloud.org/six/)
| More                                     | Please add...

And since ownCloud is all open source, you can [contribute](http://owncloud.org/contribute/)!
