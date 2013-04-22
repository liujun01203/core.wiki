# Shiva integration for ownCloud - media app replacement

**This is the proposal of Morris Jobke for this GSoC project**

 * Mentor: [@butonic](https://github.com/butonic)
 * Student: [@kabum](https://github.com/kabum)


## Scope and goal

This project should result in a maintainable media app using the new [appframework](https://github.com/owncloud/appframework) by ownCloud. This step also enables better testing and quality assurance. Besides this, the media app turns to a collector of media metadata and a ownCloud app to consume those media data (player app). The communication between the ownCloud instance and the player app should based on the [shiva API](https://github.com/tooxie/shiva-server#resources), which is a RESTful API especially for music via web techniques.

Currently the media app provides an Ampache API, which should be outsourced to a separate app, which depends on the metadata collected by the media app and therefore depends on the media app.

## Feature list

 * Implementation of RESTful API (shiva) at **apps/media/ajax/shiva.php**
   * this provides all resources specified in **https://github.com/tooxie/shiva-server#resources** (artists, albums, tracks, ...) with additional features like fulltree, pagination, slugs or random
 * Implementation of a new client with AngularJS, which uses the RESTful API
   * should support play, pause, stop, skip, browsing, playlists, etc.
 * Re-implementation/Adaptation of collector with appframework
   * scans the files for media and extracts the metadata
 * Adaptation of Ampache API to the new media app and provide API for other apps to use the meta data (i.e.  [subphonic](http://apps.owncloud.com/content/show.php/Subphonic?content=149572))

## Advanced Features

These are optional features and aren't essential for a operative media app.

 * from time to time have a look at the initial project - see https://github.com/tooxie/shiva-server#wish-list
   * i.e. shiva-2-shiva communication, radio mode, collaborative

## Implementation steps

 * documentation & testing are implied by each step and so not listed
 * **preparation**: getting familiar with ownClouds API, code, appframework, AngularJS, etc.

### Core features

 * write **apps/media/ajax/shiva.php**with the basic REST api (artists, albums, tracks) with dummy data (no DB access)
 * try shiva client (https://github.com/tooxie/shiva-client) to work with this dummy api
 * evalute "shiva client vs self written client" to integrate in owncloud
 * implement own client/customize existing client
 * replace dummy data with database calls (maybe extend existing meta info extraction, ie. for bitrate)