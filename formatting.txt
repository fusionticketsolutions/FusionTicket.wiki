====== Email Formatting ======
//[Remarks are in italics.]//

<?xml version="1.0" encoding="UTF-8" ?>//  [Do not change.  Fusion does not accept non-unicode fonts]//\\ 
<template deflang="en">//  [Opens template and indicates sections marked 'en' (English) will be used]//\\ 
<nowiki><FROM email="Demo Theater <demo@phpmyticket.com>"/></nowiki>//  [Replace with your name and email address]//\\ 
<TO email="$user_firstname $user_lastname <$user_email>"/>\\ 
<BCC email="sales@demo-theater.co.uk"/>//  [Blind copy.  Delete or change to correct email address]//\\ 
<HEADER name="2" value="1"/>

<subject lang="en" value="Your tickets (order nr. $order_id)"/>// [Displays in email subject line.]//\\ 
<subject lang="de" value="Ihre Tickets (Bestell-Nr. $order_id)"/>// [Will display if template deflang="de"> is used.]//

===== Text =====
<text lang="en">

DEMO * Change this email in Admin - Templates - Email_With_Tickets* DEMO // [Delete this line]//

Dear $user_firstname $user_lastname!

You will find your tickets in the attachment.

Your Order-No. is: $order_id

Thank You very much!

$order_date

Any problems please email sales@demo-theater.co.uk// [Replace with your email address]//

</text>

===== HTML =====
<html lang="en">

<nowiki><b>DEMO * Change this email in Admin - Templates - email_order * DEMO</b></nowiki>

<nowiki><p>Dear $user_firstname $user_lastname!</p></nowiki>

<nowiki><p>You will find your tickets in the attachment.</nowiki><nowiki>

Your Order-No. is: <b>$order_id</b></p></nowiki>

<nowiki><p>Thank You very much and have fun!</p></nowiki>

<nowiki><p><i>$order_date</i></p></nowiki>

</html>

</template>// [End of template]//



[[Templates|<<Back to Admin>Templates]]
