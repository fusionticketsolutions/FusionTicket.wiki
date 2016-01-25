The server must have these programs/settings to run Fusion Ticket:
* PHP version => 5.4.1, tested with 5.4.23. We do NOT support: PHP < 5.3.1 or > 7.0.0
* MySQL version > 5.0 with MySQLi is Mandatory. Tested with version 5.5.37 
* Enable email support in PHP - Check email security settings.
* Adobe Acrobat Reader (to view/print PDF files)
* cURL should be enabled for some features (PayPal, Authorize.net) 
* OpenSSL should be enabled for some features ie. https:
* XML Parser should be enabled (required for Export/Import)
* iconv support for non-latin text in PDF templates

Some third party code is already included with the distribution:
* [Smarty](http://www.smarty.net), installed in ../includes/libs/smarty folder
* [Html2Pdf](http://html2pdf.fr/en/default), installed in ../includes/libs/html2pdf 
* [SwiftMail](http://swiftmailer.org), installed in ../includes/libs/swift
* [PHP Pear extension](http://pear.php.net), installed in ../includes/pear

> Fusion Ticket has been tested on CentOS, Fedora Core, Ubuntu, and Windows with Apache 2.0. Recommended Windows Apache Builds are [XAMPP](http://www.apachefriends.org/en/xampp-windows.html#641) and [MoWeS](http://www.chsoftware.net/en/mowes/mowesportable/mowes.htm).

If there are any problems with the above requirements, or the web host, contact team@fusionticket.com. We can provide hosting which is always up-to-date for security and compatibility. We test our latest updates with the same versions as we host the software on. All we ask is that you donate regularly to the project.

**We do not recommend the Beta Versions of Fusion Ticket for Production Use!**