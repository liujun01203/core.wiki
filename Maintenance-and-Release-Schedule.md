
## Overview

         | release date   | end of life | current minor version | next minor version
:-------:|---------------:|------------:|----------------------:|---------------------:
*8.1* | *2015-07-07*   | *2017-..*    | *-*                   | *8.1.0 (2015-07-07)*
**8.0**  | 2015-02-09     | 2016-10     | 8.0.4 (2015-06-09)    | *8.0.5 (2015-07-07)*
**7.0**  | 2014-06-23     | 2016-01     | 7.0.6 (2015-06-09)    | *7.0.7 (2015-07-07)*
**6.0**  | 2013-12-11     | 2015-09     | 6.0.8 (2015-06-09)    | *6.0.9 (2015-07-07)*
**5.0**  | 2013-03-14     | 2015-03     | 5.0.19 (2015-03-11)   | **End of Life**

## Releases

With the release of ownCloud 8.0, new releases will be time based. Therefore a new **major** version of ownCloud will be released **every 3 months**. As this will result in a significant version number increase, ownCloud has moved to a dot release schedule where the first number of a version is x.y.z. In general, the x version number will change once a year, y will change every quarter, and z will change when patch and security releases are necessary. 

Each year there will be four major ownCloud versions: x.0 will be released in Q1 (~ End of January), x.1 in Q2 (~ End of April), x.2 in Q3 (~ End of July) and x.3 in Q4 (~ End of October).

The **feature freeze** of each version will be one month before the release dates. For example the x.1 release will have feature freeze at the end of March.

In 2015 these version will be in the 8.-series, 2016 in the 9.-series, ... but keep in mind that every release is a major upgrade.

### Upgrades between releases

Starting with ownCloud 8.0, any-to-any major version upgrades will be supported. Prior to ownCloud 8.0, it was necessary to upgrade one major version at a time (e.g. ownCloud 5 -> 6 -> 7 -> 8). With ownCloud 8, it will be possible to upgrade from 8.0 to 8.3 or 9.1 directly.

### End of Life

To get a rough estimation of the End of Life of an ownCloud version: Go to the beginning of the next quarter after the release of a version and add 18 months.

Example: ownCloud 8.0 was released in the beginning of February 2015. The next quarter starts in April 2015 and adding 18 months result in October 2016.

## Minor releases

Minor releases (versions that increase the third digit in the number) are planned in 4 week time slots. This means that roughly once a month a minor release is created for each supported version.

* Day 14 - last day of week 2
   * beta is released (zip files, tar balls and packages)
   * stable branches are locked
   * unfinished issues will go in next cycle
   * testing packages are provided from now on
* Day 21 - last day of week 3
   * rc1 is released (zip files, tar balls and packages)
* Day 28 - last day of week 4
   * final release (zip files, tar balls and packages)
* Day 29 == Day 1 of next release cycle

## Maintenance

Each ownCloud version will be **maintained for 18 months**. In the first 6 months minor updates, bug fixes and security fixes will be included. In the next 6 months only bug fixes and security fixes will be included in the maintenance releases and in the last 6 months only security fixes will be shipped.

Release | Q4/2014 & Q1/2015      | Q2 & Q3/2015 | Q4/2015 & Q1/2016 | Q2/2016 
:------:|------------------------|--------------|-------------------|--------------
 **5**  | Security               | *End of Life*
 **6**  | Bug & Security         | Security     | *End of Life*
 **7**  | Update, Bug & Security | Bug & Security    | Security     | *End of Life*

Release | Q1/2015 | Q2 | Q3 | Q4 | Q1/2016 | Q2 | Q3 | Q4 | Q1/2017 | Q2 | Q3 | Q4 
:------:|---------|----|----|----|---------|----|----|----|---------|----|----|----
 **8.0**| *Release* | U,B&S | U,B&S | B&S | B&S | S | S | *EoL*
 **8.1**|  | *Release* | U,B&S | U,B&S | B&S | B&S | S | S | *EoL*
 **8.2**| | | *Release* | U,B&S | U,B&S | B&S | B&S | S | S | *EoL*
 **8.3**| | | | *Release* | U,B&S | U,B&S | B&S | B&S | S | S | *EoL*
 **9.0**| | | | | *Release* | U,B&S | U,B&S | B&S | B&S | S | S | *EoL*

_Legend_:
* **U,B&S** - Update, Bug & Security fixes
* **B&S** - Bug & Security fixes
* **S** - Only Security fixes
* **EoL** - End of Life

## Schedules

### Major versions

* **Feature freeze** All new features have to be merged by then. Please submit your pull requests as soon as possible so that the reviewers have time to review and to give you feedback. If you are working on bigger features please inform Frank as soon as possible.
* **Beta release** Only important bugfixes are allowed from now on.
* **RC release** Only showstopper bugfixes are allowed from now on. stable branches are created.

#### ownCloud 8.1

Version                     | Date
----------------------------|-----------
Feature freeze              | 2015-04-09
8.1.0alpha1                 | 2015-04-15
8.1.0alpha2                 | 2015-04-23
8.1.0alpha3                 | 2015-05-04
8.1.0beta1                  | 2015-05-08
8.1.0beta2                  | 2015-05-19
8.1.0rc1                    | 2015-06-16
8.1.0 (final packages)      | 2015-06-30
8.1.0 (public announcement) | 2015-07-07

#### ownCloud 8.0

Version                     | Date
----------------------------|-----------
Feature freeze              | 2014-12-31
8.0.0alpha1                 | 2015-01-01
8.0.0alpha2                 | 2015-01-11
8.0.0beta1                  | 2015-01-18
8.0.0beta2                  | 2015-01-26
8.0.0rc1                    | 2015-01-28
8.0.0 (final packages)      | 2015-02-06 
8.0.0 (public announcement) | 2015-02-09 


### Minor versions

#### ownCloud 8.0.3

Version                     | Date
----------------------------|-----------
Freeze                      | 2015-03-27
8.0.3rc                     | 2015-03-30
8.0.3 (final packages)      | 2015-04-06 
8.0.3 (public announcement) | 2015-04-12

#### ownCloud 5.0.19, 6.0.7, 7.0.5, 8.0.2

Version                | Release Date | RC         | tarball    |
-----------------------|--------------|------------|------------|
8.0.2                  | 2015-03-11   | 2015-02-27 | 2015-03-03 |
7.0.5                  | 2015-03-11
6.0.7                  | 2015-03-11
5.0.19                 | 2015-03-11
