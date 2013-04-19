| Test#         | Short/Long    |  Action           |  Test            |  Expected Result               |
| ------------- |:-------------:| -----------------:|:-----------------|:-------------------------------|
| 1.1             | Short         | Login             | Case sensitive   | It is possible to login        | 
| 1.2             | Short         | Login             | Wrong credentials| An alert message is displayed  | 
| 1.3             | Short         | Login             |Change of passwords|We can log in with the new one |
| 1.4             | Short         | Login             |Passwords that include special characters |We can log in |
| 2.1             | Short         | Upload            | Upload a file     | File gets uploaded to OC        |
| 2.2             | Short         | Upload            | Drag and drop     | File gets uploaded to OC        |
| 2.3             | Short         | Upload            | Upload more than 1 | Files get uploaded to OC       |
| 2.4             | Short         | Upload            | Upload a file that already exists | An alert message is displayed | 
|2.5              | Short         | Upload            | Upload a file that already exists, select suggest name |The file gets upload with a new name |
| 2.6             | Short         | Upload            | Upload a file that already exists, selec cancel | The file is not upload |
| 2.7            | Short         | Upload            | Upload a file taht already exists, select replace | The file available on the server is replaced with the new one |
| 2.8            | Short         | Upload            | File size        | After uploading a new file, its size is shown on MB |
| 2.9            | Short         | Upload            | Files whose names include special characters | Files get uploaded |
| 2.10           | Short          | Upload            | Upload files to a subfolder | Files get uploaded |
| 2.11           | Short          | Upload            | Progress bar is visible | When uploading files, progress bar is visible |
| 2.12           | Short          | Upload            | Upload finishes     | When an upload finishes, the loading icon disappears |
| 2.13           | Short          | Upload            | Create a folder     | It is automatically displayed |
| 2.14           | Short          | Upload            | Cancel upload       | The upload stops              |
| 2.15           | Short          | Upload            | Cancel the creation of a new file/folder | By clicking the outside the submenu, the file/folder is not created |
| 2.16           | Short          | Upload             | Upload a single document with a long name (100 characters) | File gets uploaded |
| 2.17           | Short          | Upload            | Create a folder with a long name (100 characters) | Folder is created |
| 2.18           | Short          | Upload            | Create a folder whose name is Shared | Not possible, an alert message is shown |
| 2.19           | Short          | Upload            | Having reached the maximum storage capacity, upload a file | An alert message is shown |
| 2.20           | Short          | Upload            | Upload a file whose size is larger than the maximum available size | An alert message is shown |
| 2.21           | Short           | Upload          |  Set maximum upload to 1 Gb | upload a file of 1 Gb|
| 2.22           | Short           | Upload        | Lots of documents | Upload 100 documents, 1 G |
| 3.1           | Short           | Txt           | Create a txt       | The new txt file is shown on the file directory |
| 3.2           | Short           | Txt           | Edit a txt         | It is possible to edit a txt within ownCloud web |
| 3.3           | Short           | Txt           | Changes are saved  | After editting a file and saving the changes, we check that changes are correctly saved, special care with spaces and special characters | 
| 3.4         | Short             | Txt           | Add modifications to a file from different sources |  Single Document upload a single document in the web client, modify the same document on PC and sync with pc client, modify the same document on web and sync with pc client, modify the same document again |
| 4        | Short              | Delete         | Delete a non-empty folder | Folder gets deleted |
| 31        | Short              | Delete         | Delete a folder whose name includes special characters | Folder gets deleted |
| 32        | Short              | Delete         | Delete a file that has been shared with us, with privileges | It is deleted on both accounts |
| 33        | Short              | Delete         | Delete a large file, 1 Gb | File gets deleted  |
| 34        | Short              | Delete         | Delete a folder that contains several files, 1500 | Folder gets deleted  |
| 35        | Short              | Delete         | Delete a subfolder | The subfolder gets deleted  |
| 36        | Short              | Delete         | Delete a folder while from other client files are being uploaded on it  | pending  |
| 37        | Short              | Trash bin         | Restore a folder that has been deleted | The folder and its content is restored  |
| 38        | Short              | Trash bin         | Restore an empty folder | The folder is restored  |
| 39        | Short              | Trash bin         | Restore a file  | The file is restored  |
| 40        | Short              | Trash bin         | Having reached the maximun storage capacity if we delete a file or folder | They are not stored on the trash bin |
| 41        | Short              | Trash bin         | Restore a shared folder that has been deleted | The folder is restored   |
| 42        | Short              | Trash bin         | Restore a file whose name is currently in use  | An alert message should be shown  |
| 43        | Short              | Trash bin         | Restore a folder whose name is currently in use | An alert message should be shown  |
| 44        | Short              | Trash bin         | Restore a folder whose name includes special characters  | The folder is restored  |
| 45        | Short              | Trash bin         | Restore a file that has been shared  | The file is restored and the shared info keeps (this is an enhancement |
| 46        | Short              | Rename         | Rename a file | File gets renamed  |
| 47        | Short              | Rename         | Rename a folder | Folder gets renamed  |
| 48        | Short              | Rename         | Rename using special characters | File/Folder gets renamed  |
| 49        | Short              | Rename         | Rename by leaving empty the field | An alert message is shown  |
| 50        | Short              | Rename         | Rename by taking off the file extension | The file gets renamed  |
| 51        | Short              | Rename         | Rename a folder/file using a name that is already in use | An alert message is shown |
| 52        | Short              | Rename         | Rename a folder/file using a name that is already in use, selects cancel | The folder/file is not renamed  |
| 53        | Short              | Rename         | Rename a folder/file using a name that is already in use, select replace | The folder/file is replaced |
| 54        | Short              | Rename         | Rename a file on the mobile client and on the web client at the same time | An alert message is shown |
| 55        | Short              | Rename         | Rename a folder that is not longer exist, has been deleted with another client | An alert message is shown  |
| 56        | Short              | Rename         | Rename a subfolder | The subfolder gets renamed  |
| 57        | Short              | Rename         | Rename a folder/file using forbidden characters | An alert message is shown  |
| 58        | Short              | Preview         | Preview png | The file is displayed   |
| 59        | Short              | Preview         | Preview gif | The file is displayed  |
| 60        | Short              | Preview         | Preview pdf | The file is displayed  |
| 61        | Short              | Share           |Share a file with a colleague(s)  |  Colleague(s) has access to the file  |
| 612        | Short              | Share           |Share a folder with a colleague(s)  |  Colleague(s) has access to the folder including any subfolder and files  |
| 63        | Short              | Share           | Having a shared folder we include a new file on it | Colleague can access to it   |
| 64        | Short              | Share           | Having a shared folder we include a new folder on it | Colleague can access to it   |
| 65        | Short              | Share           | Having a shared folder we delete it | The folder is deleted too   |
| 66        | Short              | Share           | Having a shared file, we delete it  |  The file is deleted |
| 67        | Short              | Share            | Having a shared folder, from the other user we select to to stop sharing it  | The folder is not shared   |
| 68        | Short              | Share            |  Shared a folder whose name includes special characters | The folder is shared   |
| 69        | Short              | Share            | Shared a folder and set it as not "shared"  | Resharing is not possible    |
| 70        | Short              | Share            | Shared a folder without edit privileges. Try to modify a txt stored on it  | Not possible, to include changes   |
| 71        | Short              | Share            | Shared a large file, 1Gb  | It´s shared   |
| 72        | Short              | Share            |  Having shared file, with privileges, we modified from user | Changes are reflected in all users   |
| 73        | Short              | Share            |  Having shared file, with privileges, we modified from other user but the owner | Changes are reflected   |
| 74        | Short              | Share            | Having a shared file, we modified it from two clients at the same time   | In one of them it is not possible to save changes   |
| 75        | Short              | Share            |  We select to share a folder with a link, after receiving the mail link, we access to OC and select to download the folder    |The folder gets downloaded |
| 76        | Short              | Share            | We select to share a file with a link, after receiving the mail link, we access to OC and select to download the folder  |  The file gets downloaded  |
| 77        | Short              | Share            |  The shared icon is displayed although we log out | The icon is displayed    |
| 78        | Short              | Share            |  The shared icon is displayed in all shared files | Not only the folder shows the icon but also all files stored on it   |
| 79        | Short              | Share            | We rename a shared folder  | It keeps being a shared folder  |
| 80        | Short              | Share            |  Having edit privileges, it is possible to modify a file |  File gets updated  |
| 81        | Short              | Share            | Shared a folder with a group  | Folder is visible for all members of the group   |
| 82        | Short              | Share            | Shared a folder without privileges  | It is not possible to upload nor create new folder or files   |
| 82.a        | Short              | Share            | Shared a link if "allow links" is not enabled  | It should not be possible|
| 83        | Short              | Settings            | Access to settings > admin  | We access to the settigns screen   |
| 84        | Short              | Settings            | Change password  | The password is changed   |
| 85        | Short              | Settings            | Reset password  |  A link is sent and the password is reset  |
| 86        | Short              | Settings            |  Recover password | It is possible to enter your mail in order to get your password recovered   |
| 87        | Short              | Settings            |Recover password, enter wrongly mail | Wrong mails are detected|
| 88        | Short              | Settings            | Create a user whose name includes special characters | Not possible |
| 89        | Short              | Settings            | Create a group whose name includes special characters| Group is created |
| 90        | Short              | Settings            | Users admin |It is possible to access to users admin and see all users properly |
| 91        | Short              | Settings            | Delete a user |  It is not possible to access any more|
| 92        | Short              | Storage limit            | Set the storage limit | Once we reach the maximum storage capacity, it is not possible to upload more files |
| 93        | Short              | Storage limit            | Modify the storage limit | Having reached the storage limit, we increase it. So it is possible to upload files again |
| 94        | Short              | Icons            | All icons are visible when they have to | Check icons  |
| 95        | Short              | Update            | Upgrading from older ownCloud version to newer one | All actions are possible to be done  |
| 96        | Short              | MAC Desktop client            | ClientSync folder is sync | All info stored on this folder is sync. |
| 97        | Short              | Window Desktop client            | ClientSync folder is sync | All info stored on this folder is sync. |

  



