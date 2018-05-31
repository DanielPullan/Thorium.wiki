The banner reads from a MySQL (or MariaDB, it's basically the same thing) database.

You can set the login details for the database in /scripts/password.php

The table needs to be called noticebar, with three columns called id, icon and notice.

The icon bit is the font awesome part, so you could have an icon with your notice.

The whole page breaks if there's no database or connection, so if you don't want to use the noticebar, you can either setup a connection to a database and not use it, or remove that part of the index.php. Nothing else depends on the database currently.