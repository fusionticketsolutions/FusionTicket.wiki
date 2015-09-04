If you have an existing Fusionticket installation, you can upgrade it to the latest version by following this procedure.

> Always backup your database, in most updates it will not be backwards compatible! Tables and data will be automatically updated by the new version.

1. Set the site Offline if possible, using the admin backend configuration. This will prevent guests to order tickets during update.
2. Make a backup (that you checked and tested, just to be sure) of the latest data from the current database. After update, the updated database won't be reversible!
3. Download the latest archive of Fusion Ticket from our site
4. Rename the old Fusionticket folder to Fusionticket_old (or whatever you like)
5. Create a new folder and give it the name of the original folder, mostly /Fusionticket/
6. Unzip and copy the downloaded files to the new /Fusionticket/ folder.
7. Set the following folders to writable: (`chmod 0775` should be plenty)
  * ../includes/config/* <sub>//Only during update//</sub>
  * ../includes/temp/* <sub>//Must be created by you//</sub>
  * ../files/* <sub>//Will contain all Event images//</sub>
8. Copy the contents of the original ../files/ folder to the new ../files/ folder
9. Check and modify any altered template *.tpl file. Copy it to a new /custom/ template folder like before and compare it with the new default template file . The default notation or coding could be altered when we updated a plugin (like Smarty)!
10. Copy the original config file init_config.php to the new ../includes/config/ folder. Edit this file and remove following lines, if existing. They are now automatically detected.

```javascript
$_SHOP->root
$_SHOP->root_secure
```

As of Beta6, FusionTicket expects you to use a secure (SSL) site for handling the checkout pages. Enable this by adding a new line in the init_config.php file. 

```javascript
$_SHOP->secure_site=1
```

> In most countries, SSL is required when exchanging user detailed information. Contact your ISP for more information about using SSL. When not applied, people will see an unsecure-connection warning when in checkout modus.

And now, the actual upgrade can start:

* Browse to the homepage of Fusionticket or directly to the installation script ../inst/index.php. The wizard will detect the old database and configuration file and propose an Upgrade of the data.
* Follow the Upgrade wizard instructions, select Upgrade if asked.
* When installed remove the ../inst/ and ../includes/installation/ folder from your server for security reasons.
* Reset the ../includes/config folder to Read-only. 

Done! You should be ready to use the new version. Make an overview of the admin configuration settings and re-activate the site again when previously disabled. Enjoy!