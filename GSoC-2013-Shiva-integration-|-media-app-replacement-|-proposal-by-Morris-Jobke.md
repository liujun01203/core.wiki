# Shiva integration for ownCloud - media app replacement

**This is the proposal of Morris Jobke for this GSoC project**

 * Mentor: [@butonic](https://github.com/butonic)
 * Student: [@kabum](https://github.com/kabum)


## Scope and goal

This project should result in a maintainable media app using the new [appframework](https://github.com/owncloud/appframework) by ownCloud. This step also enables better testing and quality assurance. Besides this, the media app turns to a collector of media metadata and a ownCloud app to consume those media data (player app). The communication between the ownCloud instance and the player app should based on the [shiva API](https://github.com/tooxie/shiva-server#resources), which is a RESTful API especially for music via web techniques.

Currently the media app provides an Ampache API, which should be outsourced to a separate app, which depends on the metadata collected by the media app and therefore depends on the media app.

## Feature list

 * Implementation of RESTful API (shiva) (i.e. *apps/media/ajax/shiva.php*)
   * this provides all resources specified in https://github.com/tooxie/shiva-server#resources (artists, albums, tracks, ...) with additional features like fulltree, pagination, slugs or random
 * Implementation of a new client with AngularJS, which uses the RESTful API
   * should support play, pause, stop, skip, browsing, playlists, etc.
   * ownCloud wide playable (maybe located in app icon or a separate icon right beside search - discuss with @jancborchardt and @raghunayyar for further details)
 * Re-implementation/Adaptation of collector with appframework
   * scans the files for media and extracts the metadata
 * Adaptation of Ampache API to the new media app and provide API for other apps to use the meta data (i.e.  [subphonic](http://apps.owncloud.com/content/show.php/Subphonic?content=149572))
 * **[optional]** implement [wish-list items](https://github.com/tooxie/shiva-server#wish-list)
   * i.e. shiva-2-shiva communication, radio mode, collaborative

## Timeline

 * Community Bonding - Week -2 - 0(May 27th - June 16th)
   * start a new app, which results in the end as the new media app
   * implement RESTful API, which provide dummy data (no meta data extracted yet)
   * test this with [prototype](https://github.com/tooxie/shiva-client) provided by the original shiva project to fulfill API requirements
   * end of this term: result is fulfilling the API requirements and fully tested (in context of unittesting) - **API implementation completed** 
 * Week 1-3 (June 17th - July 7th)
   * implementation of frontend player
 * Week 4-6 (July 8th - 28th)
   * implementation of meta data scanner
 * Week 7-9 (July 29th - August 18th)
   * mid-term evaluation (til August 2nd)
 * Week 10-12 (August 19th - September 8th)
   * Implementation of interface for other APIs (Ampache, Subphonic, etc.)
   * Provide Ampache API
 * Week 13 (September 9th - 15th)
 * Pencils down (September 16th - 23rd)
   * final evaluation (til September 27th)


**critical weeks**
 * [exam period](http://www.tu-chemnitz.de/verwaltung/studentenamt/abt12/_Studentenservice/termine.php.en) July 22nd til August 10th - exact exam dates are announced after June 3rd
   * work could be done in weeks before official start (weeks -2 til 0)
 * vacation between September 7th and 14th


## Implementation steps

 * documentation & testing are implied by each step and so not listed
 * **preparation**: getting familiar with ownClouds API, code, appframework, AngularJS, etc.

### Core features

 * write **apps/media/ajax/shiva.php**with the basic REST api (artists, albums, tracks) with dummy data (no DB access)
 * try shiva client (https://github.com/tooxie/shiva-client) to work with this dummy api
 * evalute "shiva client vs self written client" to integrate in owncloud
 * implement own client/customize existing client
 * replace dummy data with database calls (maybe extend existing meta info extraction, ie. for bitrate)