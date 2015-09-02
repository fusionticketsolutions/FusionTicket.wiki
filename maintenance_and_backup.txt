====== Maintenance and backup ======

=====  Backup  =====

Before changing files, upgrading the site, playing with templates or php files, always begin with a backup! If something goes wrong, you can always restore your original site again.

You need these files for sure:

  - Make an export of the FusionTicket database as sql file using your host control panel or an MySQL client like [[http://www.phpmyadmin.net|phpMyAdmin]]
  - Check if this usually large file isn't corrupted during download by trying to restore it on an other eg. local lamp or wamp server.
  - Copy all FusionTicket files from your site. We are continuously changing the code, so your site won't probably have the same file versions as the downloadable files in the zip package on our site. You could also have modified some files without knowing anymore... Play special notice on these locations and files:
    * ../files/* <sub>//Contains all Event images//</sub>
    * ../includes/templates/* <sub>//Contains all *.tpl template files, where the web/custom/ directory should contain all your personally altered template files//</sub>
    * ../includes/config/init_config.php* <sub>//Database config file//</sub>

Done! Like mentioned before, if you would really be sure if all your files are good, you should restore the complete site on an other test-server. Maybe the large database download could be corrupted, or you missed some files... You're warned!

[[#backup|[top]]]

=====  Maintenance  =====

Before proceeding with a maintanance-clean, be sure to **make a full backup**! If something goes wrong or unwanted removed from the system, your ticketsite could become unstable or lost! Most of the deleting/clearing actions can't be undone anymore because of lost database connections.

So, after backing up your stuff, you can remove logging and old event data from your system. Most are mentioned here and will free a lot of space:

FusionTicket constantly generates files to speed up the site for a visitor. It generates assembled files and compresses them. Therefore it uses the server's default temp directory and its own temp directory located at [YourFusionTicketSite]/includes/temp. Normally, these locations should be cleaned automatically, but some files seem to stay there forever. You can safely delete all the files here. They will be auto-recreated if needed.
You can also cleanup these **cache-files** from the Utilities menu. Select the 'Garbage' tab and press the 'clear the cache' button. Meanwhile on the same page, you could also 'clear' the **logfiles**.

Remove **old events** and orders from the database using the FusionTicket admin backend. Do this:

  * Unpublish the old event(s).
  * If you want to keep the data for later (statistics) usage, you need to Export the event data to excel now before clearing the data. Click the history tab on the Event Management page for every event that you want to remove. Then click on the Archive button next to the event to export all data in xls-format. You could also export all data in XML-format using the Import/Export menu and select the event from the listing in the Export Data-Event.
  * Do previous procedure for all events you want to remove from your FusionTicket-system before proceeding next final clearing step.
  * Safely delete (DROP) the event(s) records from the database using the Utilities menu. Select 'Garbage' tab and click on the 'Empty' button. This will also remove all user information of visitors that didn't want to permanently register in the system.

The database keeps track of a lot of visitor actions. The **userstats** table contains all user actions and page visits, and the **email_log** holds a copy of all transmitted mail messages. Both can be deleted without any functional problems and will decrease the size of the database drastically. Use an MySQL client like [[http://www.phpmyadmin.net|phpMyAdmin]] to EMPTY the tables (don't DROP them!)

[[#backup|[top]]]

----

[[start|<< Back to Main Page]]