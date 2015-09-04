FusionTicket doesn't use prefixes in his database table names, which means you will need a clean, empty database to install. It will not install if there are existing tables in the database. We advise to try and play with it before using live!

1. Create new database using your host control panel or a MySQL client like [phpMyAdmin](http://www.phpmyadmin.net|phpMyAdmin) and create an empty FusionTicket database.
2. Download the latest stable Beta archive Fusion Ticket (6.4 as opensource, or 7.x for donators).
3. Decompress it somewhere in the web root path of your web server. This produces a directory called Fusionticket, or unzip it on your computer and FTP it to your hostroot. You can rename the basedirectory if you like.
4. Set the following folders to writable:
  * ../includes/config/* <sub>//Only during install//</sub>
  * ../includes/temp/* <sub>//Must be created by you//</sub>
  * ../files/* <sub>//Will contain all Event images//</sub>
5. Browse to the home page of FusionTicket or directly to the installation script ../inst/index.php and follow the wizard. Select ‘Full Installation’ to prepare the new database. The database needs to be empty, without any tables.
6. For safety reasons it's best to remove the ../inst/ and ../includes/installation/ folders from your server after successful installation.
7. Reset the ../includes/config/ folder to Read-only.