## Mirror Database

Function that copies a database stored in app-specific storage to external location. It only supports `ctb`, not password protected sqlite3 type, databases.

### Importing of Mirror Database

To enable auto importing of a mirror database turn on the `Mirror Database` preference and select both `Database Mirror Folder` and `Database Mirror File`. The later is needed to specify the filename of the mirror database file that will be searched for in `Mirror Database Folder`.

Selecting `Database Mirror Folder` is necessary, because permissions for the file is not enough. If any other program modifies or preplaces the file, the app's permissions may be revoked. For example, if a user copies a file with the same name into the folder and overwrites the original, the app may lose access to it.

Changes (based on the last modified date) will be tracked **after** user sets `Mirror Database Folder` and `Mirror Database File` even if the mirror database file already differs from the database in app-specific storage. Setting up mirror database with a newer version of the database will not automatically trigger an import.

### Exporting Database on Close

There is an option to enable automatic exporting of the database when the user leaves the `MainView` - the view where the database content is displayed. In other words, the database export will be triggered when the user leaves the app, navigates back to the database selection activity or opens the preferences.

For this feature to work, *notification permission is required*. The app should request this permission if it doesn't already have it when the user enables the feature. While it does not seem to be necessary, it's advisable, to turn off battery optimization for the app.

Since Android aggressively manages power usage, it may terminate the app and its process at any time. To ensure data integrity, multiple checks are performed during the export process to prevent database corruption.

First, the database is exported to a temporary file. After the export is complete, the SHA-256 checksums of both the app-specific storage database and the exported temporary file are compared.

If the export process fails, a notification will be displayed to the user.

The export feature retains the last three database exports as backups. These backups are named the same as the mirror database, with a timestamp appended to the filename.

### Cases When Mirror Database Will Be Turned Off

If a different database is opened using `Multi file`, `Single file` buttons or from `Imported databases` list `Mirror Database` function will be disabled. No message to the user will be displayed.

There are some other circumstances that can trigger turning of the `Mirror Database`. I couldn't manage to trigger all of them however, they should be documented. If `Mirror Database` is turned off user will be notified using a toast message or a notification.

 - During database import, if the mirror database cannot be found (toast message).
 - During database export, if the mirror database cannot be found (notification).
 - During database export, if renaming any of the database files fails (notification).

### Warnings

If the mirror database type differs from the one currently set to open, the app will still overwrite the existing database. However, attempting to open it will likely cause a crash. If the `Open this database on startup` option is enabled, this may result in a boot loop.

Auto export process keeps backups of last three exports. To do so, it deletes older database files in the `Mirror Database Folder`. **Do not keep** any other database (or file ending with `.ctb`) in `Mirror Database Folder`. They will be deleted. Folders and other types of files will not be deleted.

### Other notes
Created by in response to issues [#13](https://github.com/FFDA/SourCherry/issues/13) and [#23](https://github.com/FFDA/SourCherry/issues/23). There may be additional information not mentioned in this wiki.