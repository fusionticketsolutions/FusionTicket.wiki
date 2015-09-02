|class="wikitable" align="center" border="0" cellpadding="5" cellspacing="1"
|-
!Chris's Method
!Niels's Method

|-
| 
A simple and clean .htaccess file.

The server need to allow URLrewriting  

Uses defines as configuration storage

Very flexible way to load classes

Doesn't use smarty.

Code is based on a general purpose structure 

Very Organized App Layout 

Allows easy use for multiple databases

Uses a helper system

Components and controllers take away processing from the view

Easier to implement Ajax in the future

Slightly larger Bootstrapper

Website locally based around web-root (easy /css/js access)

App and module related controllers, so different required methods can be defined in the above controller 

App and module related controllers, so different required methods can be defined in the above controller 

If user sets the htdocs to /web-root, it creates a much safer environment
    
|A very complex htaccess file

Can be used with or without URLrewrite enabled 

Uses the old $_shop object for configuration storage 

(Base) classes need to be loaded by hand with in the needed controller and model objects.

Uses Smarty for all the screen displays 

The code uses all existing sources that already exist inside fusion ticket. 

Similar to the old layout

Would require modification for multi db use

Uses smarty to do something similar 

A lot of existing code does processing in the html class.

Would require a very old method of AJAX calls 

More direct method less processing done

Defined in root fine but not as neat 

Not 100% on yours

Just include plug-ins etc. 

Still possible to view certain files if htdocs not changed 
|}

Notes:

Turning existing code into a component would require a few changes, first filename conventions (which are very bad atm) have to be used. the class would extend Component. the other components needed would have to be in the var components = array(); variable, if it used the database you would need to set the var $uses = array(); with the needed models.
Then queries can be called through $this->Model->query($q); other components can be called through $this->Component->function();

As for mod rewrite, you don't need it but you have to be in the web-root folder.

Smarty is implemented for all the modules. 


[[The_new_framework_Wiki|Back to Main Page]]
