====== Startup Configuration ======

  * [[#login|Login]]
  * [[#configuration settings|Configuration]]
  * [[#admin managment|Admin Managment]]
  * [[#user managment|User Managment]]
  * [[#templates|Templates]]
    * System email
    * Custom email
    * Custom HTML2PDF
    * Site pages
  * [[#order handling|Order Handling]]

[[#startup configuration|[top]]]

====== Login ======

During the first installation, you've been asked to choose an admin username and password. Use these to login to your backend administration panel of FusionTicket. You can access it when browsing to ../admin/.
During upgrade, you need this password as security measurement to perform the update and to grant access to the existing database.

[[#startup configuration|[top]]]

====== Configuration settings ======

A lot of settings has been added in the latest versions. They are all bundled in the home menu - configuration tab. They are divided in few different groups. You can find more information about all settings of 7.1 in the [[configuration|Configuration page]] in this wiki.

[[#startup configuration|[top]]]

====== User Management (Admins) ======

FusionTicket uses three different types of admins for the system, all having their specific functionality in the ticket ordering process.

  * **Admin:**  The admin can access the ../admin/ pages for changing the global functionality of FusionTicket (config, users, reports, ...) and administer Events
  * **POS User:** The ticketshop admin can login into a special POS (Point Of Sales) page where he can easily order and print tickets for users who order tickets on a desk. By browsing to the ../pos/ page, it's possible to order tickets in one overviewed screen. It's also possible to manage the sold tickets after sales.
  * **Ticket Taker:** The last one can check the tickets of pre-selected events (selected by Admin) at the entrance of the event. They can validate the tickets using a third and special loginpage at ../control/.

[[#startup configuration|[top]]]

====== Templates ======

To faciliate changes to the look of FusionTicket, we added all kinds of template files that you can change, so you can implement your own house-style into the system. There are four types of files that you can change:

  * **System email:** These pre-defigned emails are used for standard actions like user registering or resending a forgotten login password. They are stored in the database and can be edited trough admin - templates - system email.
  * **(Event) email:** Create your own event-specific mailmessages that will be send by the system depending the status of the order; emails can be automatically send for confirmation of the reservation, confirmation of payment and for sending the tickets. These templates are stored in the database and can be used when selected in the Event page.
  * **HTML2PDF:** Together with the email, you can also attach a PDF file with all the info or with the tickets that the user can print for entering the event without having to pass the desk. They are also stored in the database and can be used when selected in the Event page.
  * **TPL files:** You can change the look and feel of the webshop by changing the page templates. These files are stored in ../includes/templates/web. FusionTicket uses [[http://www.smarty.net|Smarty]] template engine to render the pages. Check their website for more info about the use.

More detailled info about the email and HTML2PDF templates can be found in the [[templates|Templates]] wiki section.
 
[[#startup configuration|[top]]]

====== Order Handling ======

Finally, set all the checkout modes that a user of POS can use before sending the cart. Eg, at the ticket-desk, people can pay immediately their tickets and in the webshop they pay by invoice or paypal or creditcard... Create and configure the handling methods in the admin - [[order handling|Order Handling]] page.

[[#startup configuration|[top]]]

----

[[start|<< Back to Main Page]]