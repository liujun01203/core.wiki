| Test#         | Short/Long    |  Action           |  Test            |  Expected Result               |
| ------------- |:-------------:| -----------------:|:-----------------|:-------------------------------|
| 1             | Short         | Login             | Case sensitive   | It is possible to login        | 
| 2             | Short         | Login             | Wrong credentials| An alert message is displayed  | 
| 3             | Short         | Login             |Change of passwords|We can log in with the new one |
| 4             | Short         | Upload            | Upload a file     | File gets uploaded to OC        |
| 5             | Short         | Upload            | Drag and drop     | File gets uploaded to OC        |
| 6             | Short         | Upload            | Upload more than 1 | Files get uploaded to OC       |
| 7             | Short         | Upload            | Uplaod a file that already exists | An alert message is displayed | 
|8              | Short         | Upload            | Upload a file that already exists, select suggest name |The file gets upload with a new name |
| 9             | Short         | Upload            | Upload a file that already exists, selec cancel | The file is not upload |
| 10            | Short         | Upload            | Upload a file taht already exists, select replace | The file available on the server is replaced with the new one |
| 11            | Short         | Upload            | File size        | After uploading a new file, its size is shown on MB |
| 12            | Short         | Uplaod            | Files whose names include special characters | Files get uploaded |
| 13           | Short          | Upload            | Upload files to a subfolder | Files get uploaded |
| 14           | Short          | Upload            | Progress bar is visible | When uploading files, progress bar is visible |
| 15           | Short          | Upload            | Upload finishes     | When an upload finishes, the loading icon disappears |
| 16           | Short          | Upload            | Create a folder     | It is automatically displayed |
| 17           | Short          | Upload            | Cancel upload       | The upload stops              |
| 18           | Short          | Upload            | Cancel the creation of a new file/folder | By clicking the outside the submenu, the file/folder is not created |
| 19           | Short          | Upload             | Upload a single document with a long name (100 characters) | File gets uploaded |
| 20           | Short          | Upload            | Create a folder with a long name (100 characters) | Folder is created |
| 21           | Short          | Upload            | Create a folder whose name is Shared | Not possible, an alert message is shown |
| 22           | Short          | Upload            | Having reached the maximum storage capacity, upload a file | An alert message is shown |
| 23           | Short          | Upload            | Upload a file whose size is larger than the maximum available size | An alert message is shown |
| 24           | Short           | Txt           | Create a txt       | The new txt file is shown on the file directory |
| 25           | Short           | Txt           | Edit a txt         | It is possible to edit a txt within ownCloud web |
| 26           | Short           | Txt           | Changes are saved  | After editting a file and saving the changes, we check that changes are correctly saved, special care with spaces and special characters | 
| 27         | Short             | Txt           | Add modifications to a file from different sources |  Single Document upload a single document in the web client, modify the same document on PC and sync with pc client, modify the same document on web and sync with pc client, modify the same document again |
 | 28        | 