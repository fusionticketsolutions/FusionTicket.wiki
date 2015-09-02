The Order page in Admin is used to View and or Process orders. 

======  View Orders  ======

Orders may be viewed by handling or by event.
{{image:order_list.jpg}}

Legend
{{image:order_legend.jpg}}

=====  Order status  =====
The exact meaning of the status depends on the handling.  Order status has three components: main, payment, and shipment. 

====  Main status:  ====
  * Ordered: Means that the order is ’live’: Not cancelled.
  * Cancelled: Not live.  The order does not contain tickets, but is still here for information purposes.  
    * Can be ’purged’ - removed from the db.  Cancellation is final and restore is not an option.
  * Reemitted or Re-Issued: Reemit (Re-issue) an order creates a new order with the same contents, but another number.  This recalculates the unique random code of each ticket.  
    * Original order can be ’purged’ but restoration is not an option. 

====  Payment status  ====
  * Not paid: Awaiting payment 
  * Paid: OK to ship

====  Shipment status:  ====
  * Not sent: Order was not shipped 
  * Sent: Order shipped.
\\

======  Process orders  ======

Click on an entry and that group displays.

{{image:Order_select.ss.gif}}

Actions are:
  * {{image:printer.gif}} - 'Print' a copy of the ticket.
  * {{image:view.gif}} - 'View' the details of the order.




=====  Status Change  =====

Some status changes occurs automatically: for example PayPal notification puts the order to a ’Paid’ status. 

In other cases you should change order status by hand: for example when you send tickets by post (mail) you can set the status to {{image:mail.gif}} - ’Sent’. 

Another example: when you process payments offline you will set the status of the order by hand to {{image:pig.gif}} - ’Paid’. 

Finally, when the patron wants to cancel the order you have to change the status to ‘Cancelled’, by hand.

Specific emails can be associated to each state: for example, you can instruct Fusion Ticket to send tickets by email only when the status is set to ‘Paid’. The [[Order|Handling]] section explains this.


{{image:Order_status_detail.ss.gif}}

You can easily change the state of an order using the status buttons.
  * {{image:printer.gif}} - Print the Order (Tickets, receipts, invoices, etc...)
  * {{image:ord.gif}} - Change Status to ‘Ordered’
  * {{image:mail.gif}} - Change Status to ‘Sent’
  * {{image:no_mail.gif}} - Change Status to ‘Not Sent’
  * {{image:pig.gif}} - Change Status to ‘Paid’
  * {{image:no_pig.gif}} - Change Status to ‘Not Paid’
  * {{image:remis.gif}} - Re-Issue order with new order # and cancel this order
  * {{image:trashx.gif}} - Delete this Order

{{image:Order_detail_ticket.ss.gif}}

You can change the ticket within an order:
  * {{image:remis.gif}} - Cancel this ticket and 'Re-issue’ with new barcode. 
  * {{image:trashx.gif}} - Cancel this ticket but not the entire order.

{{image:Order_detail_user.ss.gif}}

The last part of the page details the users contact information and status:
  * **Point of sale:** User is a Box Office location.
  * **Member:** User is a registered member.
  * **Guest:** User signed in for this 1 order.
This information can not be edited.

[[Admin|<<Back to Admin]]
