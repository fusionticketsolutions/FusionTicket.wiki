====== Configuration Options ======

Before using FT and adding events, besides configuration, you also need to set the User Management, Templates, Order Handling and Venues. This page handles the general system settings for Fusion Ticket Beta 7.1. 

After login, go to Home / Configuration and check if all settings are according your taste. Next groups of items are available and will be explained on this page more deeply:

  * [[#merchant details|Merchant Details]]
  * [[#common|Common]]
  * [[#auto-cleanup|Auto-cleanup]]
  * [[#ordering|Ordering]]
  * [[#upload settings|Upload settings]]
  * [[#mail settings|Mail settings]]
  * [[#manguage|Language]]
  * [[#google ads|Google ads]]

=====  Merchant Details  =====

Add all your common ticket-site details here. This information will be used on the website, in email and in HTML2PDF templates.

At the end, select the price currency and optional logo. The logo will be uploaded into the ../files/ directory.

[[#configuration options|[top]]]
=====  Common  =====

Set some site- and country-specific settings in this part.

  * **Security:**
  * **Create SEO URL's:** Use Search Engine Optimized Url's to increase your ranking in the search result pages
  * **Theme name:** Select the desired template for the webshop
  * **Time format:** Select the desired time notation for the site and templates
  * **Date format:** Select the date notation for the site and templates
  * **Time zone:** Adjust time to local zone
  * **PDF papersize:** Select the paperformat for creation of the PDF's
  * **Orientation:** Select paper orientation
  * **System Online:** General on/off setting of the webshop and pos, can be used to lock the site while running a maintenance or update.
  * **Off-line message** When system is offline, this message will be showed on the homepage of the site. It's possible to use HTML coding in this field to add images and styles.
  * **Trace-On**
  * **Run as Demo**

[[#configuration options|[top]]]
=====  Auto-cleanup  =====

When users order tickets, the system locks the places in the database while they are continuing the wizard, preventing other users from ordering the same places again. If the order isn't completed with success (browser closed, time-out, not paid on time, ...), the tickets will be automatically released after some time and re-offered for sale. Set the cleaning param's here.

  * **Last time runned:** Displays the last time the cleanup procedure has runned
  * **Cleanup check interval:** How many times does the cleaning needs to be triggered before the actual cleaning takes place?
  * **Check for Unpaid POS orders?:** Remove overtime orders from POS that aren't yet flagged as 'paid'
  * **Global delete unpaid orders:** Automatically remove all overtime orders that aren't flagged as 'paid'
  * **Delete Unpaid POS orders:** Should the cleaning also remove overtime orders from POS that aren'n yet flagged as 'paid'
  * **Database Cart Timeout:** Set the available seconds before a reserved seat is returned to sale in the database. The Database Cart Timeout must be larger than the Shopping Cart Timeout to prevent re-selling of tickets to an other patron while still in the cart of the first! 
  * **Shopping Cart timeout:** Set the available seconds before a reserved seat is removed from the Shopping Cart in the patron's browser.

[[#configuration options|[top]]]
=====  Ordering  =====

In this section, you can set the configuration depending the order-policy of the ticketing site. Set all limits and requirements of the visitor here.

FusionTicket provides different modes of login for users ordering tickets. You can restrict ordering from guest without registration until registered and confirmed people only. Check the required 'User Checkout Level' that fits your need in the ordering configuration settings page.

[[#startup configuration|[top]]]

  * **User checkout level:** Login policy for ordering tickets. FT offers different modes of login for ordering tickets. Select the one that fits your need!
    * **Restrict Cart to Members:** Users need to register and activate their account by a link, send by mail, BEFORE they can order any tickets.
    * **Only activated users:** User needs to register and activate their account by a link, sent by email, DURING checkout. This can cause some time-out issues when the email isn't received on time.
    * **New members are allowed:** Users need to register and will receive an email to activate the account, but they can finish the first order in the meanwhile. They need to activate their account for future orders. **Caution:** If a New Member fails to activate, the same email can't be used for a new registration. An admin will need to correct this in the database!
    * **New members and guests:** Users can register, but don't need to do so. If they don't register, they also need to return their credentials for finishing the order (for sending a confirmation and tickets by email) but they won't be saved as 'regular' user in the system. They will need to do this for every new order. A check-box on the sign-in form allows a guest to be registered or not, saving the information in the database as member or not.
    * **Only guest users:** Users can't register. they will need to type all their credentials for every new order.
  * **Max tickets to reserve:** Maximum quantity of tickets a user can select for one event.
  * **Max Tickets to order:** Maximum quantity of tickets a user can add in his cart. This setting does not affect the Box Office (POS). The Box Office personnel may reserve as many as they like.
  * **Switch to Alt. payment:** Time for changing the order handling; few hours before the beginning of the event, some payment handlings aren't useful to apply or can cause issues at the entrance check. At this time the primary payment handling will expire and the Alt. Payment Handling takes over. Use this as general default setting, but specific Alt. Payment Handling can also be set in the Event configuration page. The amount of time, set in minutes (2880 = 48 hours), will only affects Order Handling when “Alt Handling Method” is selected. 
  * **Reservation time:** The amount of time, in minutes, to leave the "Reserve" button on the check out page. The Reserve button allows people to reserve tickets and pay for them in the future. Not to be confused with Reservation Time which is set in the Order Handling section.

[[#configuration options|[top]]]
=====  Upload settings  =====

Set media restrictions when they are used in the Event configuration page here.

  * **Permitted Uploads:** Add all permitted file-types to upload to the ../files/ path. Separate them with a semicolon ';'.
  * **File Mode:**
  * **Maximum Size:** Maximum file-size allowed to upload
  * **Maximum Width:** Maximum picture width allowed
  * **Maximum Height:** Maximum picture height allowed

[[#configuration options|[top]]]
=====  Mail settings  =====

Change the SMTP mailing settings here. When empty, FusionTicket will use the php mailer class to send registration and confirmation emails

  * **Host:** Add your host domain here (eg 'localhost' or 'www.fusionticket.org')
  * **SMTP User:** If you need smtp authentication for sending email, you can add the username here, and password in the next field
  * **SMTP Password:** Set email smtp authentication password here
  * **SMTP Port:** By default, smtp port will be 21, but you can alter it here if needed
  * **Mail Security:** If your hoster requires security during email communication, select the used protocol from the list
    * **None:** No secure mail transmission
    * **SSL:** Secure Socket Layer encryption used
    * **TSL:** Transport Layer Security encryption used

[[#configuration|[top]]]
=====  Language  =====

By default, FusionTicket will be installed in english version. You can change the language in this topic.

  * **Language:** Set the language code of the translation file to use. This file can be found (or added) in the ../includes/lang/ folder. Search for lang_xx.inc, with xx = languagecode.
  * **Language Names:**
  * **Event type:** Add all possible types of events that your site will sale tickets for. You can select the type from a listing when creating an Event.
  * **Event Group:** Split your events in categories by creating groups here. You can select the group from a list in the Event configuration pages.

[[#configuration options|[top]]]
=====  Google ads  =====

The template has two vertical bars with Google advertisements in it. When you have your own Google advertisement account, you need to set the configuration here. If you clear all these fields, the ads will be removed from the template.

  * **Google ads client is [pub-...]:** Add your publicity account number here
  * **Slot ID left ads:** Id for the left ad box
  * **Slot ID right ads:** Id for the right ad box

[[Admin|<< Back to Admin Menu]]

[[start|<< Back to Index]]

[[#configuration options|[top]]]