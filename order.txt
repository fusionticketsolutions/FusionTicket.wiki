====== Order Handling ======
This section describes the different methods of accepting payment and delivering tickets using Fusion Ticket.

Choose **'Order handling**' from the Admin Menu and a list will display of each existing handling method.

{{Image:OH_List_ss.gif}}

The columns are: Payment method, shipping method, handling fee, sale mode. 

Actions include:
  * View - {{image:view.gif}} 
  * Edit - {{image:edit.gif}}
  * Delete - {{image:trashx.gif}}

===== Add a New Handling ======
Choose **'Add'** to create a new Handling.

{{image:OH_payship.jpg}}

  * [[Payment_and_Shipping|Click here for Payment and Shipment Types]]

  * **Selling Method:** Choose which interface(s) will use this handling.
    ***POS:** Handling will display as an option for ALL Box Office (pos) events.
    ***Webshop:**  Handling will display as an option for ALL On-line shop (www) events
  * **Alt Handling Method:** At a certain point, prior to an event, you may wish to discontinue a handling method and replace with a different method.  For example you may not want to send an Invoice 24 hours before the event so you switch to Cash. The time frame is set in the [[Configuration]] page.
  * **Only Alt Handling Method:** Used to manually change to the alternate handling.
  * **Minutes until Handling Expires:** The number of minutes after an order is placed, using this Handler, it will be canceled if not paid. To wait 10 days, as in the case of an invoice, the entry would be 14400 

Charge a fee for handling, if you wish.  It can be a fixed amount, a percent, or both.
  * **Fee fixed:**  Enter a set amount ie.  $1.00
  * **Fee percent:**  Enter an amount as a percent of the transaction ie. 2.5 will automatically calculate as 2.5% of transaction.

===== Templates =====
{{image:ohtemplate.jpg}}

<note>Email for Order is sent immediately after the customer chooses the payment handling and before the order is paid.  The email for order template should be customized if used with with PayPal, or any other automatic payment option because it will send an email before the tickets are paid for.</note>

  * [[Templates|Click here for Template Types]]


===== Labels =====
{{image:oh_other_template.jpg}}

  * **Payment Label:** Description for the checkout page.
  * **Shipment Label:** Description for the checkout page.
  * **HTML Template for Explanations:** Explanation for the transaction checkout confirm page. 
    * ie "Click on PayPal to pay for your purchase."



[[Admin|<<Back to Admin]]