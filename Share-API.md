### Overview
The Share API is designed to manage the storage of shared items for the apps in ownCloud.

### Definitions

* **Item** - a resource e.g. test.txt (file), Birthdays (calendar), Coworkers (addressbook)
* **Item Type** - the type of item e.g. file, calendar, addressbook
* **Share With** - the person/people shared with e.g. user, group
* **Share Owner** - a user who owns the item
* **Share** - a connection between the share owner of an item and a share with the share owner wishes to share the item with
* **Share Type** - the type of share with e.g. user, group, link, email address
* **Source** - the identifier of the resource used by the app
* **Target** - the name of the resource for the share with
* **Reshare** - a share in which a recipient of a share shares that item to a different share with
* **Parent Share** - the share that is the parent of another share, used for reshares and special case group shares
* **CRUDS** - create, read, update, delete, share permissions defined in lib/public/constants.php
* **Collection** - an item type that can have children items to share e.g. folder (files), calendar (events)

### Classes
**Share**: Data holder for a share

Functions: getId(), getParentId(), getShareWith(), getShareType(), getShareOwner(), getPermissions(), setPermissions(), getItemSource(), getItemTarget(), getExpirationTime(), setExpirationTime()


**ShareType**: Abstract class that is responsible for inserting, updating, and deleting shares from the database. Extended by other share types to define their conditions for a valid share and additional custom handling. 

Functions:
* isValidShare(Share $share)
 * Checks if item is valid
 * Checks if this is a reshare
 * Checks if permissions are valid
 * Checks if expiration time is valid
* share(Share $share)
 * Checks isValidShare($share)
* getShares()
* getShare()
* unshare(Share $share)
 * Deletes share from database
 * Deletes all reshares from database
* setPermissions(Share $share)
 * Checks if permissions are valid
 * If permissions are removed, updates permissions of all reshares
 * If share permission is removed, either delete all reshares or look for duplicates to switch parent ids
* setExpirationTime(Share $share)
 * Checks if expiration time is valid
 * If time is decreased, either update time of all reshares or look for duplicates to switch parent ids
* searchForShareWith($pattern)
 * Returns a list of potential share with of this share type (for dropdown autocomplete)

**User** extends ShareType:
Overridden functions:
* isValidShare(Share $share)
 * Check if user exists
 * Check that share owner is not share with
 * Check admin sharing policy i.e. users in user's groups only
* searchForShareWith($pattern)
 * Return list of users matching $pattern


**Group** extends ShareType:
Overridden functions:
* isValidShare(Share $share)
 * Check if group exists
 * Check admin sharing policy i.e. user's groups only
* share(Share $share)
 * Check if target conflicts for users in the group, create extra row in database with different target if conflict exists
* searchForShareWith($pattern)
 * Return list of groups matching $pattern


**Link** extends ShareType:
Overridden functions:
* isValidShare(Share $share)
 * Check if admin allows sharing via links
 * Check if item supports sharing via links
* share(Share $share)
 * Generate token and save token, password in database with reference to share
* unshare(Share $share)
 * Delete token in database
* searchForShareWith($pattern)
 * Return null

**Cache**: Class responsible for performing queries under direction of share type classes. Only deals with specific type of item as defined in constructor.

Functions:
* getShare()
* getShares()
* searchForShares()
* getReshares($id)
 * Get all reshares of a share
* insert(array $data)
 * Insert row into database
* update($id, array $data)
 * Update row in database
* delete($id)
 * Delete row from database
