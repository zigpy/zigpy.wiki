## `sqlite3.DatabaseError: database disk image is malformed`

This error says that your `zigbee.db` SQLite database failed the startup integrity check.
zigpy started running `PRAGMA integrity_check` on startup in version 0.36.0 (2021-07-25) 
so if your database file is corrupted, you will need to either delete it and start over, or try to recover the file:

```console
$ mv zigbee.db broken.db
$ version=$(sqlite3 broken.db "PRAGMA user_version")
$ sqlite3 broken.db .recover | sqlite3 zigbee.db
$ sqlite3 zigbee.db "PRAGMA user_version=${version}"  # very important!
```

SQLite's `.recover` temporarily disables foreign key constraints so make sure that none are violated:

```console
$ sqlite3 zigbee.db "PRAGMA foreign_key_check"
```

If the above command produces any output, you will have to delete the offending rows from `zigbee.db` and fix the affected devices by deleting and and fully re-joining them.

*Note: while the recovered `zigbee.db` will be a valid SQLite database, there is a good chance that some important rows may have been lost. If a device doesn't work correctly, delete it and re-join it to the network to make sure all of the device information is saved properly. [SQLite is highly resistant to corruption](https://www.sqlite.org/howtocorrupt.html) so make sure to address the underlying issue that corrupted the database file in the first place.*