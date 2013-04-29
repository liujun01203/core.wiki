# Shiva integration for ownCloud - media app replacement

**This is the proposal of Morris Jobke for this GSoC project**

 * Mentor: [@butonic](https://github.com/butonic)
 * Student: [@kabum](https://github.com/kabum)


## Scope and goal

This project should result in a maintainable media app using the new [appframework](https://github.com/owncloud/appframework) by ownCloud. This step also enables better testing and quality assurance. Besides this, the media app turns to a collector of media metadata and to consume those media data (player app). The communication between the ownCloud instance and the player app should based on the [shiva API](https://github.com/tooxie/shiva-server#resources), which is a RESTful API especially for music in the web.

Currently the media app provides an Ampache API, which should be outsourced to a separate app, which depends on the metadata collected by the media app and therefore depends on the media app.

### Drawbacks of the current and benefits of the resulting implementation

The frontend of the current implementation is mostly so called spaghetti code and therefore hard to read, maintain and extend. An example of this is, that the logic is hard wired to the DOM of the templates and thus not easy to understand and track down sources of errors. The features of AngularJS help to improve this, by separating data, logic and view and combine logical related code to modules. That makes it easy to introduce tests for the frontend, which are currently not available.

Another benefit will be that is then easier to extend the frontend to match the feature requests, (i.e. [playlist support owncloud/apps#57](https://github.com/owncloud/apps/issues/57) or [filters owncloud/apps#57](https://github.com/owncloud/apps/issues/57)).

Some further issues:

 * [owncloud/apps#437](https://github.com/owncloud/apps/issues/437)
 * [owncloud/apps#729](https://github.com/owncloud/apps/issues/729) 


## Feature list

 * Implementation of RESTful API (shiva) (i.e. *apps/media/ajax/shiva.php*)
   * this provides all resources specified in https://github.com/tooxie/shiva-server#resources (artists, albums, tracks, ...) with additional features like fulltree, pagination, slugs or random
   * this seems to fit in this task best: [ownCloud external API](http://doc.owncloud.org/server/5.0/developer_manual/app/appframework/externalapi.html), [mailing list topic](https://mail.kde.org/pipermail/owncloud/2013-April/008687.html)
 * Implementation of a new client with AngularJS, which uses the RESTful API
   * should support play, pause, stop, skip, browsing, playlists, etc.
   * ownCloud wide playable (maybe located in app icon or a separate icon right beside search - discuss with @jancborchardt and @raghunayyar for further details)
 * Re-implementation/Adaptation of collector with appframework
   * scans the files for media and extracts the metadata
 * Adaptation of Ampache API to the new media app and provide API for other apps to use the meta data (i.e.  [subphonic](http://apps.owncloud.com/content/show.php/Subphonic?content=149572))
 * **[optional]** implement [wish-list items](https://github.com/tooxie/shiva-server#wish-list)
   * i.e. shiva-2-shiva communication, radio mode, collaborative

## Timeline

 * **Week -2 to 0** Community Bonding Period(May 27th - June 16th)
   * start a new app, which results in the end as the new media app
   * implement RESTful API, which provide dummy data (no meta data extracted yet)
   * test this with [prototype](https://github.com/tooxie/shiva-client) provided by the original shiva project to fulfill API requirements
   * end of this term: result is fulfilling the API requirements and fully tested (in context of unittesting) - **API implementation completed** 
 * **Week 1 to 3** (June 17th - July 7th)
   * implementation of frontend player
   * end of this term: working frontend player (status of a release candidate) - keep dummy data in mind
 * **Week 4 to 6** (July 8th - 28th)
   * begin implementation of meta data scanner (see *critical weeks* below)
 * **Week 7 to 9** (July 29th - August 18th)
   * *Google: mid-term evaluation (til August 2nd)*
   * complete meta data scanner
   * replace dummy data with real data
   * end of this term: working meta data scanner (status of a release candidate)
 * **Week 10 to 12** (August 19th - September 8th)
   * end of August: ready to test in the wild (API, frontend, scanner)
   * Implementation of interface for other APIs (Ampache, Subphonic, etc.)
   * Provide Ampache API
 * **Week 13** (September 9th - 15th)
   * vacation - see *critical weeks*
 * **Pencils down** (September 16th - 23rd)
   * final touch for documentation and issues
   * *Google: final evaluation (til September 27th)*


**critical weeks**
 * [exam period](http://www.tu-chemnitz.de/verwaltung/studentenamt/abt12/_Studentenservice/termine.php.en) July 22nd til August 10th - exact exam dates are announced after June 3rd
   * work starts in the weeks before official start (weeks -2 til 0) - i already bonded to the great ownCloud community
 * vacation between September 7th and 14th 

## Issues

Currently this part is just for summarize issues, which should keep in mind:

 * [owncloud/apps#57](https://github.com/owncloud/apps/issues/57)
 * [owncloud/apps#130](https://github.com/owncloud/apps/issues/130)
 * [owncloud/apps#437](https://github.com/owncloud/apps/issues/437)
 * [owncloud/apps#729](https://github.com/owncloud/apps/issues/729)

## Contact information

 * IRC: mjob - #owncloud-dev and #owncloud-design
 * Jabber/E-Mail: ...

## Why me?

Since end of 2009 I've a student job to implement and maintain a new web interface and backend for filesystem at my university. This project has started in coworking with another student. Base of this is the university's OpenAFS filesystem. The implementation is a PHP backend with an ExtJS frontend.

I get in touch with the ownCloud community and have already started to contribute to the core.

I will of course maintain the resulting app and plan to longterm contribute to it.