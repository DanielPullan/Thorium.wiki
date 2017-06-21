Thorium is mostly quite simple.

You can change the logo by swapping out the image assets/logo.png

You can change specific information about your School or Organisation by editing settings/config.js

The calendar and calendar API key is in the bottom of index.php

The scripts for installing and managing thorium is in /scripts. Make sure you add in your database information in /install.py. CTRL+F "Set up the database connection stuff" to find it quickly.

The images are in /images. I recommend using Filezilla to access it (the remotedir is /var/www/html/thorium/images), however you can also use Samba (again, set the directory up to be that same folder, if you're having issues signing in and you're on a domain, use servernameORserverip\username, not just username).

Edit the banner by accessing the server, using servername/admin/manageNoticebar.php. The devices should refresh to pick it up eventually (could be hours), alternatively remote into the server and run the refresh script. If your organisation also uses Calcium, consider adding the edit banner link to your admin area.