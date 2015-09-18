In FusionTicket, you can create your own email and document templates to modify them to your home-style. The Admin - Templates page contains all predefined stuff, divided in four categories:

* **[System email](#user-content-system-email):** Information emails that are used by the system on registering or resending a password.
* **[Event email](#user-content-event-email):** Event-specific emails, selected in Order Handling
* **[HTML2PDF](#user-content-html2pdf):** Event-specific PDF files with info or tickets to send as attachement with the emails
* **[Webshop tpl files](#user-content-tpl-files):** Frontend can be redesigned when altering the *.tpl files in the templates directory using the Smarty language.
* **[Import and Export Templates](#user-content-import-and-export-templates):** INSERT explanation

[[images/templates.jpg]]

The green check at front of a template indicates it has been successfully compiled and is ready for use. You can compile an individual template by editing it with the [[images/edit.gif]] icon and clicking on the "Save" button. Errors will be displayed in the header of the page.

Templates can be viewed by clicking on the [[images/view.gif]] icon. The data used in the view is sample data to improve the template's proposition. It does not represent an actual order in your system. 

## System email

These pre-defigned emails are used by the system for standard actions. They can't be renamed or removed and are stored in the database. You can dough edit them to translate or style the message as you like. Goto Admin - Templates - System email.

* **forgot_passwd:** Will be sent to users if they forget their password.
* **Signup_email:** Will be sent to new users to activate their registration.

More information about the format of this template can be found in [Formatting Email Templates](Formatting).

## Event email

Create your own specific mail messages that will be send by the system depending the status of the order; emails can be automatically send for confirmation of the reservation, confirmation of payment and for sending the tickets. These templates are stored in the database and can be used when selected in the Order handling. The ticket template can be selected in the Event page too.

* Reserved_Invoice_Attached
  * Confirms order
  * Attaches Invoice_pdf2
  * Marks tickets as 'Not Sent'
* Order_Confirmed
  * Confirms order
* Tickets_Attached
  * Confirms order
  * Attaches tickets
  * Marks order as 'Sent'

Are used in Order Handling:

[[images/email_list.gif]]

----

More information about the format of this template can be found in [Formatting Email Templates](Formatting).

## Html2PDF

Together with the email, you can also attach a PDF file with all the info or with the tickets that the user can print for entering the event without having to pass the desk. They are also stored in the database and can be used when selected in the Event page.

Fusion Ticket uses HTML2PDF engine to create the pdf templates. Pdf2 templates are used in the invoice/receipt fields.

[[images/pdf_oh_ss.gif]]

Fusion Ticket comes with three pdf templates ready to use; Invoice, Receipt, and Ticket. They are created using the Smarty lib for dynamic content and HTML2PDF lib to generate them. To learn how to customize your own pdf templates please visit the [HTML2PDF](http://html2pdf.fr/en/default) website for complete documentation.

## TPL Files

It actually doesn't fit in the same category as previous three items, but you can also change the look and feel of the webshop and POS (Point of Sale). These site templates arn't stored in the database but as files, stored in the ../includes/templates/web path. Fusion Ticket uses the [Smarty](http://www.smarty.net) template engine to render the pages. Check their website for more info about the usage.

When altering some tpl files, you should first copy the original file into the includes/templates/web/custom or pos/custom directory. If FusionTicket loads a file, it first checks these locations before loading the default template file.

## Import and Export Templates

If you do not have sample templates installed, then go to [Export/Import](Import/Export) for instructions on how to do this.

[<< Back to Order Handling](order)

[<< Back to Admin](Admin)
